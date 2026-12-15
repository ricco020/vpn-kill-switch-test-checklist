# VPN kill switch test checklist

A kill switch that is *enabled* is not a kill switch that *works*. The toggle reports what the app intends to do, not what the operating system does when the tunnel dies. This checklist proves it in about ten minutes, on any VPN (commercial client or self-hosted WireGuard).

Live page: https://ricco020.github.io/vpn-kill-switch-test-checklist/

## Before you start

- [ ] Note your real public IPv4 and IPv6 with the VPN **off** (use a checker that shows both stacks separately).
- [ ] Connect the VPN and confirm both addresses changed (or that IPv6 is absent on purpose).

## The four tests

1. **Kill the process, do not click disconnect.** Kill the VPN process (or pull the cable, or disable the adapter). Immediately re-check your IP and try to load a site. If either works and shows your real address, the switch did not cut.
2. **Repeat while something is transferring.** Start a large download or a video, then break the tunnel. Many kill switches block *new* connections but leave established ones running. An idle machine passes a test a busy one fails.
3. **Check IPv4 and IPv6 separately.** A rule set written for IPv4 can leave IPv6 untouched. A test that only shows IPv4 hides exactly the leak you look for.
4. **Sleep, wake, look fast.** Close the lid, reopen it. The network often returns before the tunnel does. That gap is real traffic on a real route.

## What a kill switch does not cover

- **DNS leaks**: a query sent to the wrong resolver while the tunnel is *up*. Different failure, different fix: [WireGuard DNS leaks, detect and eliminate](https://www.vpnsmith.com/en/blog/wireguard-dns-leak-prevention-2026).
- **WebRTC leaks**: a browser can expose an address with a healthy tunnel: [WebRTC leak test](https://www.vpnsmith.com/en/blog/webrtc-leak-test).
- **Anonymity**: it only promises that traffic stops instead of escaping.

## Application-level vs firewall-level

- *Application-level*: the client stops the traffic it manages. If the client crashes, enforcement dies with it.
- *Firewall-level*: OS rules drop everything except the VPN endpoint and survive a client crash. Linux version with iptables and systemd: [Linux kill switch with iptables and systemd](https://www.vpnsmith.com/en/blog/vpn-killswitch-linux-iptables-systemd).

## Record your result

| Test | Pass / fail | Notes |
|---|---|---|
| 1. Process killed | | |
| 2. Transfer in flight | | |
| 3. IPv6 | | |
| 4. Sleep and wake | | |

Full walkthrough with the reasoning behind each test: [VPN kill switch test 2026](https://www.vpnsmith.com/en/blog/vpn-kill-switch-test-2026).
