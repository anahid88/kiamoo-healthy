ZedSecure 3.3.0 universal (arm64-v8a + armeabi-v7a) — ready-to-import configs
=============================================================================

1) ONE-TAP SUBSCRIPTION (main):
   ALL_ZEDSECURE.txt  -> 5,996 share links (vless/ss/trojan/vmess/hysteria2/http/socks/masque)
   All labels kept in the form  🇺🇸 0001| kiamoo
   Add as a subscription in ZedSecure:
     Servers > Subscriptions > + > From URL
     https://raw.githubusercontent.com/anahid88/kiamoo-healthy/main/zedsecure/ALL_ZEDSECURE.txt
   Or one-tap deep link (paste into browser / Android intent):
     zedsecure://sub/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fanahid88%2Fkiamoo-healthy%2Fmain%2Fzedsecure%2FALL_ZEDSECURE.txt&name=kiamoo

2) OpenVPN (678 profiles):
   ovpn/*.ovpn  -> import via  Servers > Import > OpenVPN .ovpn (multi-select the folder)
   Each file has inline username/password and its  🇺🇸 0001| kiamoo  label.

3) Tor bridges (157):
   tor_bridges.txt -> Settings > Tor > Bridges > Own bridges (paste all lines)
   tor_bridges_labeled.txt -> same, with kiamoo labels as comments.

4) OpenConnect (28 profiles):
   openconnect_zedlinks.txt -> zedsecure:// deep links (import one by one via share/intent).

5) NOT importable (no engine / no real config):
   _unconvertible/sstp.txt (203)
   _unconvertible/wireguard_amnezia.txt (548)

Note: Psiphon, Tor, IKEv2, TUIC, Hysteria2 are already built into ZedSecure's cores.
AmneziaWG is already 3.x (amneziawg-go/v3).
