---
title: "SAEnguine: Wi-Fi Auth Bypass on MediaTek Routers"
draft: false
date: 2026-12-13
tags:
  - wifi
  - mediatek
  - wpa3
  - sae
  - security
  - openwrt
---

Anyone in radio range can join some MediaTek-based WPA3 networks without the password. That is the headline result from paravoid's [SAEnguine research](https://subjective.work/blog/saenguine/en.html) (2026-12-12). Tested hardware: GL.iNet Flint 2 (GL-MT6000), firmware 4.11.4, shipping the proprietary `mt_wifi` 7.6.7.1 kernel driver. The same driver family ships, in various builds, in routers from GL.iNet, ASUS, Xiaomi, TP-Link, Cudy, and others.

This post is an adapted summary, not a translation. Full credit for the research, code, and video goes to the original author. Links are at the bottom.

Why so much damage fits in one driver: most Linux routers split the work. The kernel driver moves frames. Userspace `hostapd` handles logins, the 4-way handshake, SAE, and key generation. `hostapd` is open source and has had twenty years of scrutiny.

`mt_wifi` does all of it in closed-source kernel code: frame parsing, WPA2/WPA3 handshakes, WPS, and its own random number generator. Newer Wi-Fi 7 builds checked by the author use `hostapd` for logins and should resist the worst bugs below. One byte-level trick reopens part of the old driver surface there anyway.

> Only run the PoCs against equipment you own or are authorised to test. Scripts `05` and `06` reboot the access point.

## TL;DR

```bash
# Linux only: monitor-mode adapter with frame injection required.
# macOS has no equivalent path in this PoC set.
git clone https://git.sr.ht/~paravoid/mtpoc
cd mtpoc

make                                                # builds ./inject
sudo iw dev wlan0 set type monitor                # monitor mode on wlan0
sudo ip link set wlan0 up                         # bring the interface up
sudo iw dev wlan0 set channel 6                   # tune to the AP channel; replace 6

sudo python3 run.py --scan-only                   # list networks heard; transmits nothing
sudo python3 run.py                               # pick a network, then a script; prompts guide you

# Zero-PMK handshake, dry run first: prints frames, sends nothing
sudo python3 02_zero_pmk_wps_path.py \
  --iface wlan0 --bssid aa:bb:cc:dd:ee:ff --ssid YourSSID --dry-run

# Same command without --dry-run completes the handshake with PMK = 32 zero bytes.
# --arp proves the session live; replace with an unused LAN IP and the AP's LAN IP
sudo python3 02_zero_pmk_wps_path.py \
  --iface wlan0 --bssid aa:bb:cc:dd:ee:ff --ssid YourSSID \
  --arp 192.168.8.214 192.168.8.1

# Passive SAE recovery: no interface, nothing transmitted
python3 -I sae_state_search.py --pcap login.pcap  # searches all 2^32 states, seconds on author hardware
```

| PoC file | Shows | Needs |
| --- | --- | --- |
| `01_wps_ie_assoc_bypass.py` | WPS element skips the RSN check | nothing |
| `02_zero_pmk_wps_path.py` | Handshake completes with PMK = 32 zero bytes; ping and DHCP follow | `--arp SENDER_IP TARGET_IP`; `--wpa2` or `--mixed-mode` where offered |
| `03_stale_sae_zero_pmk.py` | Earlier WPA3 login reused after the client left | MAC of a once-connected, now-disconnected client |
| `04_preauth_plaintext_data.py` | Unencrypted data accepted before the handshake, CVE-2025-20674 | WPA2-PSK network; `sender_ip target_ip` positional args |
| `05_owe_null_deref_crash.py` | NULL deref reboots the AP | `--form` `wpa2` or `wpa3`; `--confirm-crash` |
| `06_msg4_null_deref_crash.py` | Message 3 to the AP reboots the AP | WPA2-PSK network, `--confirm-crash` |
| `07_auth_frame_client_removal.py` | One Authentication frame removes a connected client | A connected victim client |
| `08_four_address_client_removal.py` | One 4-address frame removes a connected client | A connected victim client |
| `09_pmf_category_bit.py` | Unprotected action frame accepted for a PMF client | A connected WPA3 client |

## 1. A Six-Byte WPS Element Skips the RSN Check

Joining WPA2 or WPA3 takes three steps: authentication, association, then the 4-way handshake. On WPA2, authentication checks nothing. Association carries the RSN element: the security list the client wants. A normal driver compares that list with what the network allows and refuses misfits. On WPA2, the password proof only arrives in step 3.

WPS clients have no password yet, so drivers let them associate without an RSN check and run the WPS exchange instead. `hostapd` only does this when WPS is enabled. `mt_wifi` checks its own internal flag `bWpsEnable`. That flag is on for every named network that is not WEP/TKIP-only. The real WPS setting, `WscConfMode`, plays no part. WPS on or off does not matter.

Six extra bytes in the association request — `dd 04 00 50 f2 04` — mark the station as a WPS client. For such a station the driver skips `WPAValidateRSNIE`, the RSN validation function. Against a WPA3-only network with WPS off and PMF required, the author got:

| Association request | Result |
| --- | --- |
| RSN asking for WPA2 | refused, status 43 |
| Same, plus the WPS element | accepted, status 0 |
| No RSN element, only the WPS element | accepted, status 0 |
| No RSN element, no WPS element | refused, status 10 |

The station is associated with no key. Unencrypted ARP requests from it reached the router and a wired laptop, and both ARP tables learned the invented address. Traffic stays one-way: the send path still requires a finished handshake and drops everything to the station except handshake frames. The receive path applies that check only towards other Wi-Fi clients, not towards the wired LAN. PoC: `01_wps_ie_assoc_bypass.py`.

**Why it matters:** association is the gate that checks the requested security settings. Skipping the gate turns every later check into a check on attacker-controlled state.

## 2. Finishing the Handshake with a PMK of All Zeros

One-way injection is not network access. That needs a completed 4-way handshake, which needs a master key (PMK). Two more flaws supply one.

First, a refused request leaves marks. The driver keeps one station record per MAC address. A new request from the same address reuses the old record. The author sends, from one address:

1. An SAE association request without PMF, built to be refused. The router answers status 31, but writes "SAE" into the record before refusing and never erases it.
2. The same address again, now with the WPS element. Accepted, with the leftover "SAE" mark still on the record.

Second, the WPS branch also skips copying the two MAC addresses and the PMK into the handshake state. On WPA3 the PMK is only written after a real SAE exchange, which never happened. A leftover "SAE" mark makes the driver start a 4-way handshake anyway. An EAPOL-Start frame triggers it. Nothing checks that a PMK was ever set. The driver does ignore EAPOL-Start from WPS clients, but only when WPS is switched on, and only on the main network.

So the handshake runs with fixed, known inputs:

- PMK: 32 zero bytes
- AP MAC in handshake state: `00:00:00:00:00:00`
- Client MAC in handshake state: `00:00:00:00:00:00`

Three of the five session-key ingredients are now constants. The client's nonce is the attacker's own. Only the AP nonce is unknown. Normally the AP sends it in message 1. Here message 1, and message 3, are addressed to `00:00:00:00:00:00`, match no station, and are dropped. The AP logs a message 1 timeout for the zero address.

The nonce is still predictable. Nonces come from `GenRandom`, which follows the 802.11 example construction: PRF-SHA1 keyed with a value, over a MAC address and time. The key here is 32 zero bytes. The time is the kernel tick counter, starting from a fixed value at boot, ticking 250 times per second. No secret enters the computation. Knowing the MAC and the tick gives the nonce.

Attack sequence, implemented in `02_zero_pmk_wps_path.py`:

1. Listen for an ordinary message 1 to a real client. Try tick values until `GenRandom` reproduces its ANonce. That recovers the current tick.
2. Run the zero-PMK sequence immediately. Compute the 128 most likely ANonce values for the zero MAC address.
3. For each guess, send message 2 and message 4 with MICs from that guess, then an encrypted ARP request.
4. A wrong guess fails the MIC check. The right guess installs the key, and the ARP answer decrypts.

In the author's run the correct guess was among the first 40, sent 0.7 seconds in. The router answered encrypted pings and issued a DHCP lease (`192.168.8.198`, hostname `this-shouldnt-happen`), and logged `AP SETKEYS DONE(ra0) - AKMMap=WPA3PSK`. On a WPA2 network no other client is needed: the AP sends its own message 1 to any associating station, and `--clock-join` uses that. The session gets no broadcast traffic, because the group key arrives in message 3, which never arrives.

**Why it matters:** a handshake with a known PMK and a predictable nonce proves nothing. Every MIC and every encrypted frame under it is reproducible by anyone in range who repeats the tick recovery.

## 3. Reusing a Disconnected Client's WPA3 Login

WPA3 checks the password during SAE authentication. The result is a fresh PMK per login. A returning client may skip SAE and name a kept PMK by PMKID in its association request. So a valid WPA3 association either follows SAE or carries a PMKID.

`mt_wifi` only checks that a station record says "this MAC passed SAE". It does not check that SAE just happened. It does not ask for a PMKID. The record survives disconnect and does not expire with time; in emulation it was still valid three hours after login.

So: wait for a WPA3 client to leave, or make it leave (see section 7). Then send open authentication and an SAE association request from its MAC address, with no PMKID. The PMK is never copied into this station's handshake state, so the handshake again runs with 32 zero bytes.

This time the MAC addresses are real, so messages 1 and 3 transmit normally and nothing needs guessing. The router then treats the attacker as the departed client, DHCP lease and per-device rules included. Needs: the MAC of a client that logged in since boot and is currently disconnected. A reconnecting real client turns it into a race. PoC: `03_stale_sae_zero_pmk.py`.

**Why it matters:** identity here is a MAC address plus a stale boolean. Both are public or durable. Authentication that never expires is not authentication.

## 4. Plaintext Data Before the Handshake (CVE-2025-20674)

On WPA2 every station can authenticate and associate: the password is only checked in the handshake. By design. The router must still refuse data frames until the handshake finishes. `mt_wifi` accepts them. Between association and handshake timeout, a few seconds, unencrypted data from the station passes to the network stack. The author confirmed it on a WPA2 guest network with three plaintext ARP requests sent 0.3 seconds after associating. One-way, tested against the router itself. PoC: `04_preauth_plaintext_data.py`.

This is CVE-2025-20674, presented by Wei-Che Kao (DEVCORE) at Hexacon in October
2025. MediaTek's 7.6.7.3 source carries a fix, as does 8.3.1.2. None of the
7.6.x vendor firmware the author examined contains it. Among Wi-Fi 7 builds, GL.iNet's have the fix; Xiaomi's BE5000 does not.

**Why it matters:** the pre-handshake window is reachable by anyone in range, no password needed. Any service reachable from an associated-but-unauthenticated station is reachable in that window.

## 5. The 32-Bit LFSR Behind WPA3 (`RandomByte`)

The Linux kernel has a strong random generator. `mt_wifi` never calls it. Its own generator, `RandomByte`, is a 32-bit LFSR (linear-feedback shift register):

```
state: 32 bits; if state == 0, state = jiffies      (only seeding, once)
for each of 8 output bits:
    lsb = state & 1; state >>= 1
    if lsb: state = (state ^ 0x4000002b) | 0x80000000
    output = (output << 1) | lsb
```

`jiffies` is uptime plus a fixed offset. After that one seeding, every "random" byte is the next output of a deterministic 32-bit state machine. 67 call sites use it, including protected-management-frame keys, WPS secrets, and WPA3. A second copy with its own state serves OWE and SAE-PK.

SAE turns the password into a curve point (P-256 by default). Each side picks two secrets, `rand` and `mask`, and sends the other side `(rand + mask) mod r` plus a point made from `mask` and the password element. A passive listener cannot test password guesses against a recording, and learning the password later does not decrypt old sessions. That is the design promise of WPA3.

The router breaks it by construction: it does not use the kernel random generator at all, and its own 32-bit LFSR produces the SAE secrets. It takes `rand` as the next 32 `RandomByte()` bytes and `mask` as the following 32, then sends their sum in the clear. So from one captured login: enumerate all 2^32 states, generate 64 bytes for each, add the halves, compare with the captured scalar. The author measured about 440 million states per second, roughly 10 seconds for the full space; the match in the recorded run came after 2.4 seconds.

With `rand` and `mask` known, inverting the AP's sent element yields the password element, and the shared secret and PMK follow by arithmetic. The tool verifies itself by recomputing the client's SAE confirm value from the capture. Nothing is transmitted at any point, and the router hands its commit scalar to anyone who merely starts an SAE exchange. PoCs: `sae_state_search.py` (group 19, `--pcap login.pcap`), then `sae_pmk_from_capture.py` for the PMK step.

Prior work: the generator itself is old public knowledge. `pixiewps` has recovered its state from WPS since 2017, and CVE-2023-32831 covers the WPS PIN case. MediaTek's apparent fix for that CVE keeps the generator. TP-Link (Archer AX80, AX55 Pro v2) replaced part of one WPS message with the kernel generator and left the rest. No public report had tied WPA3 to this generator before.

**Why it matters:** SAE's offline safety rests on `rand` and `mask` being unguessable. A 32-bit state makes that a 10-second search over a passive capture. Recorded WPA3 sessions on affected firmware are not protected by the password at all.

## 6. `GenRandom` also Derives the Group Key

The same secret-free `GenRandom` from section 2 produces the group master key, parent of the broadcast/group key, and the group nonce. The two calls run back to back. Unless a tick boundary falls between them, both get identical input, so group master key equals group nonce. The author confirmed identical 32 bytes in router memory. A network's group key is therefore a function of its MAC address and the tick at its start. The author did not attempt group-key recovery in this work; there is no separate PoC, and `02_zero_pmk_wps_path.py` depends on the nonce half.

Prior work: Vanhoef and Piessens recovered group keys this way in 2016 on an ASUS router with a MediaTek driver ("Predicting, Decrypting, and Abusing WPA2/802.11 Group Keys", USENIX Security). Vanhoef's `broadkey` tool followed in
2017. A decade later the function is unchanged in every version the author read.

**Why it matters:** broadcast traffic protection collapses to "know the MAC and guess the boot tick". Group keys also stop being a separation boundary between clients.

## 7. Kicking Clients Off: SA Query Bypassed Twice

Protected management frames (802.11w, PMF) stop forged deauthentication. They also require the opposite direction: an unprotected frame that looks like a new login from a connected client must not drop that client. The router must ask first, via the protected SA Query exchange, and remove the client only if nobody answers. `mt_wifi` removes clients without asking, two ways.

### 7a. One Authentication Frame

One unprotected Authentication frame with a connected client's MAC as sender deletes the client's station record:

| Frame | Sent to | Tested |
| --- | --- | --- |
| Algorithm 1 (shared key) | The client's own network | On hardware: WPA3/PMF client lost its record within 0.2 s |
| Algorithm 0 (open) | Another network on the same router, e.g. 2.4 GHz for a 5 GHz client | On hardware: non-PMF client lost its record after 0.7 s |

The driver has an SA Query step only for open and SAE authentication to the client's own network, and for open authentication only on a WPA3 network. The deletes happen before it or instead of it. Afterwards the router answers the victim with "not authenticated" errors and the victim logs in again. That forced rejoin supplies the message 1 the zero-PMK attack needs, and supplies the departed client the stale-SAE attack needs. PoC: `07_auth_frame_client_removal.py` (`--alg 0|1 --victim <MAC>`).

Prior work: CVE-2024-20137 likely covers the algorithm-1 form; its public PoC also sends one Authentication frame. An earlier 2022 exploit by Chatzoglou (filed under CVE-2021-41788) floods the other band with SAE Authentication frames carrying a client's address. MediaTek 7.6.7.3 partly blocks that form. The fix is absent from the author's firmware and from MediaTek's newer 8.3.1.2 source. The other-network form is unfixed in every version read.

### 7b. One 4-Address Frame

Ordinary data frames carry three addresses. 4-address frames (used by repeaters/WDS) add a fourth: "I forward this for the device at address 4". Send such a frame naming another client as address 4, and the driver concludes that client now sits behind the sender — and deletes the victim's record.

The sender needs only open authentication by the code. GL.iNet added its own check in 4.11.x: with `wds=1` (their default) the sender must have finished a handshake. The zero-PMK session satisfies that check. With `wds=0` no check applies.

In the author's run, three encrypted 4-address frames from the zero-key session named a connected phone. After the first frame, the router started sending its frames to the attacker in the 4-address format. After the second frame, the router deleted the phone's record without telling it. Frames addressed to the phone then came to the attacker instead.

The only redirected frames observed were the router's own ARP requests for the phone. The author did not test the phone's real traffic. The ASUS, Xiaomi, and TP-Link binaries read contain the delete with no such check. PoCs: `08_four_address_client_removal.py`, and `02_zero_pmk_wps_path.py --four-address <VICTIM>`.

**Why it matters:** deauthentication resistance is worthless if a single unauthenticated frame, or a frame from a stolen zero-key session, deletes the record anyway. Forced rejoins are also the trigger supply for sections 2 and 3.

## 8. Rebooting the Router with Two or Three Frames

The driver runs in the kernel. A NULL dereference there panics the kernel (`panic_on_oops`) and reboots the router: roughly 75 seconds with every client on every band offline. Both bugs need no password, and both can be resent as soon as the router returns.

**OWE NULL deref.** OWE ("Enhanced Open") exchanges Diffie-Hellman keys inside association frames. It need not be enabled on the AP. List OWE among the wanted AKMs but include no DH element, and the driver builds its DH response from a never-allocated structure.

On WPA2: open authentication, then one association request listing PSK and OWE. On WPA3-only: open authentication, a refused SAE+OWE request that leaves the "OWE" mark on the record (section 2's root cause again), then a WPS-element request that is accepted.

Crash signature: `build_owe_dh_ie+0x3c/0x118 [mt_wifi]`, register `x20` zero. PoC: `05_owe_null_deref_crash.py --form wpa2|wpa3 --confirm-crash`. OWE does not have to be configured for this to fire.

**Message 3 NULL deref.** Message 3 of the 4-way handshake normally travels AP to client; the client answers with message 4. The driver runs both roles and hands a forged message 3 to the client-role code without checking the interface's role. That code looks up "the AP I am connected to". On an AP there is none: `WPABuildPairMsg4+0x350/0x928`, via `PeerPairMsg3Action+0x150/0x3d8`.

Three frames on a WPA2 network: open authentication, a normal WPA2 association (the AP's message 1 supplies its ANonce), then one unencrypted frame shaped like message 3. The frame carries an all-zero MIC, a replay counter above the current one, and the AP's own nonce copied from message 1.

The zero MIC passes because, for some key-descriptor versions, the driver does not compute a MIC at all. The nonce must match because the client-role code compares it first. On WPA3-only networks the author did not run the zero-key-plus-crash combination. PoC: `06_msg4_null_deref_crash.py`.

**Why it matters:** unauthenticated, repeatable reboot is a denial of service against every client and band at once, and a smokescreen: forced rejoins after each reboot feed the attacks in sections 2, 3, and 7.

## 9. The PMF Category 0x85 Trick

Action frames are management requests that start with a category byte. With PMF, most request categories are "robust": once a client holds keys, the router must ignore them unless protected. The driver reads the category byte twice, differently each time:

1. Robustness check uses the byte as-is. Unknown values count as not robust, so no protection is required.
2. Handler dispatch clears the byte's top bit.

Category `0x85` is therefore unknown to check 1 and category 5 (radio measurement) to check 2. Sent unprotected with a connected client's address on a WPA3-only network, a neighbour report request with category `0x85` got a protected neighbour report response from the router within about 3 ms. The control frame at `0x05` was dropped with `NOT_ROBUST_UNICAST_FRAME` in the kernel log. `0x88` similarly reached the SA Query handler — which rechecks and drops it, unlike the neighbour report handler. PoC: `09_pmf_category_bit.py` (`--victim <MAC>`).

Per the 802.11 standard, the top bit marks a returned, not-understood frame. Such a frame should never reach a request handler. The general check is bypassed for every category; what a forged frame then achieves depends on the handler it lands in.

This also matters for Wi-Fi 7 builds where `hostapd` handles logins. There the driver decides which action frames to pass up, comparing the raw byte. A top-bit frame stays in the driver's own old handler instead of going to `hostapd`. The author read this in binaries and ran nothing on hardware. If correct, it reopens the fast-roaming request, the GAS query-length overflow, and part of the neighbour report item from section 10, plus the fast-roaming relay item from the non-memory-safety list in the original article.

**Why it matters:** PMF is the control that is supposed to make forged management frames harmless. A one-bit read difference disables it for every category at once, including on newer `hostapd`-based builds.

## 10. Untested-on-Hardware Memory-Safety Bugs (Summary)

Everything in this section was found by fuzzing the 4.9.1 driver in emulation or by reading binaries, then confirming the same instructions exist in 4.11.4. Nothing below was run on hardware. Effects such as "reboot" are inferred from code. "Anyone" means an unauthenticated device in range. Fixes noted as "in 7.6.7.3" exist in MediaTek source but in none of the 7.6.x vendor firmware examined, except where noted. Compact list:

| Bug | Trigger / who | Effect | Status / prior work |
| --- | --- | --- | --- |
| Fast-roaming request ≥ 1,057 bytes copied into fixed packet buffer | Anyone; FT need not be on | `skb_put` bounds check panics; reboot | Unfixed in all versions read; possibly CVE-2026-68624 |
| GAS query-length integer overflow (16-bit) | Anyone; GAS always on | ~64 KB heap overflow, or write to `0x10` | ASUS/Cudy guards do not close it; possibly CVE-2025-20710 |
| WNM notification of 26–27 bytes | Anyone | Out-of-bounds read; reboot | Fixed in 7.6.7.3 |
| Too-short BTM query | Anyone, if a leftover byte is 6 | ~64 KB heap overflow | Emulation only, with that byte pre-set |
| Handler picked from unchecked HT Control byte | Anyone | Call via out-of-bounds table entry; reboot | CVE-2025-20711; fixed in 8.3.1.2, not 7.6.7.3 |
| Overlong HT Operation element copied | Anyone after open auth | Up to 73 bytes into next heap object | Fixed in 7.6.7.3 |
| First fragment larger than reassembly buffer | Associated station | Heap overflow: >~7.8 KB fragment, or size underflow to ~64 KB | ASUS and GL.iNet 8.3.1.4 add bounds; possibly CVE-2025-20720 |
| Neighbour report request with SSID ≥ 34 bytes (limit 32) | Associated station without PMF; with §9, anyone spoofing a client | Reboot | ASUS bound in one branch; possibly CVE-2025-20719 / CVE-2026-68598 |
| Beacon channel-switch sub-element copied unchecked | Anyone | 1–2 bytes into next heap object | Fixed in 8.3.1.2 only |
| RSN element counts exceed element size | Anyone after open auth | Out-of-bounds read | Fixed in 7.6.7.3; possibly CVE-2025-20663 |
| OWE DH element of 132–255 bytes | Anyone after open auth | Up to 124 bytes overwritten in-object | Fixed in 7.6.7.3 |
| WNM notification with all-zero address 3 | Anyone; needs a third network on both bands (inferred) | NULL deref; reboot | Emulation on a fabricated profile |
| Four fast-roaming sub-elements copied unchecked | Anyone after open auth | In-object overflow reaching a pointer; with FT on, unbounded OOB write via it | Fixed in 7.6.7.3 |
| FT MIC computed in buffer ~270 bytes too small | Anyone after open auth, FT on | Heap overflow | CVE-2025-20686; fixed in 7.6.7.3, missing from 8.3.1.2 |
| A-MSDU sub-frame length < 8 | Associated station, non-default RX setting | ~63 KB heap overflow | Code only |
| Broadcast TWT set-up loop ignores reply-buffer end (2,304 bytes) | Associated Wi-Fi 6 client, broadcast TWT on (off by default) | Buffer overflow | Code only |
| Frame elements collected with no total-length check | Not specified in original | Heap overflow | CVE-2025-20685; fixed in the author's firmware and Cudy's, and in 7.6.7.3 |

The original article also lists, at the same evidence level, non-memory-safety items worth knowing about:

- an SAE login table that 544 pairs (each an SAE commit plus one deauthentication) can fill until reboot;
- EAPOL-Key requests acted on without a MIC check;
- broadcasts crossing guest-network client isolation;
- a forged radar report blocking a 5 GHz channel for 30 minutes;
- a default WPS PIN derived from the MAC address, with a 4-digit PIN of `0000`.

Treat the whole section as a code-reading map, not as confirmed-on-hardware exploits.

**Why it matters:** even where a bug is "only" an inferred reboot, the fixes repeatedly exist in MediaTek's newer source and never reach shipping firmware. Untested does not mean absent.

## What Does Not Save You

- **WPS off.** The WPS-element path keys off `bWpsEnable`, not the WPS setting. §1 and §2 work with WPS disabled.
- **WPA3-only.** §2, §3, §5, and §9 all operate on WPA3-only networks. §5 needs no interaction at all beyond a passive capture.
- **PMF required.** §7 deletes records without SA Query. §9 bypasses the robustness check with one bit.
- **A strong, changed password.** Zero-PMK paths never use the password. The LFSR search recovers session PMKs from a capture without guessing the password.
- **Waiting for an update.** Some fixes sit in MediaTek 7.6.7.3 or 8.3.1.2 source and never shipped in vendor 7.6.x firmware. Two fixes are missing from MediaTek's newer 8.3.1.2 source: the §7a partial block (Chatzoglou's SAE flood, CVE-2021-41788) and the FT MIC buffer overflow (CVE-2025-20686, §10).
- Other fixes are vendor-only: GL.iNet's `wds=1` handshake check (§7b) and the fragment bounds added by ASUS and GL.iNet 8.3.1.4 (§10). The elements-total check for CVE-2025-20685 (§10) also differs from MediaTek's source in the author's firmware and Cudy's, and is fixed in 7.6.7.3.
- "Updated" firmware can therefore still contain any given bug. Install updates when offered, but verify per CVE and per build, and do not wait for one.

## Defend: Switch to OpenWrt

There is no configuration toggle in the affected firmware that closes these paths, because the flaws are in the driver itself. The author's recommendation, and the practical one: switch to the open-source driver as soon as possible, for example by installing OpenWrt — or buy a router that supports it. The irony the author notes: the test router, GL-MT6000, is itself an excellent OpenWrt target.

Until you can migrate: install every firmware update offered. Segment untrusted and IoT clients onto a network you treat as hostile. Assume any recorded WPA3 session on affected `mt_wifi` firmware is recoverable by a passive listener.

Vendor firmware lags MediaTek's own fixes by years, and some MediaTek fixes never ship at all. That lag, not any single bug, is the durable lesson of SAEnguine.

## Sources

- Original research: [SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers](https://subjective.work/blog/saenguine/en.html) — paravoid, 2026-12-12
- PoC repository: [mtpoc](https://git.sr.ht/~paravoid/mtpoc) (`01_wps_ie_assoc_bypass.py` … `09_pmf_category_bit.py`, `sae_state_search.py`, `sae_pmk_from_capture.py`)
- Video: [Joining a WPA3 Wifi network without the password](https://youtu.be/z9N2BEph734)
- Prior work cited by the author: CVE-2025-20674 (Wei-Che Kao / DEVCORE, Hexacon 2025); CVE-2025-20685, CVE-2025-20686, CVE-2025-20711; CVE-2024-20137; CVE-2021-41788 (Chatzoglou, SAE authentication flood); CVE-2023-32831 (`pixiewps` WPS state recovery since 2017); Vanhoef & Piessens, "Predicting, Decrypting, and Abusing WPA2/802.11 Group Keys" (USENIX Security 2016) and the `broadkey` tool (2017)
