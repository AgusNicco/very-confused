# KASAN reports for 43 type confusions caused by the same root cause

The reproducers are in reproducers.zip. The password was sent to the maintainers.

| File | Bug | First report | Panic |
|---|---|---|---|
| [vrf-ipv4-route.txt](vrf-ipv4-route.txt) | VRF, IPv4 route on an IPv6 packet |  slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [vlan-vrf.txt](vlan-vrf.txt) | VRF, same through a VLAN 0 tag |  slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [vrf-ah-write.txt](vrf-ah-write.txt) | VRF, IPv6 route on an IPv4 packet, with an AH SA | slab-out-of-bounds in ipv6_clear_mutable_options, read of size 16, then **write of size 16** | no |
| [mpls-lo.txt](mpls-lo.txt) | Loopback, tc act_mpls push+pop on ingress |  slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [pedit-lo.txt](pedit-lo.txt) | Loopback, tc act_pedit writes the Ethernet type on egress |  slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [vpop-lo.txt](vpop-lo.txt) | Loopback, tc act_vlan push+pop with act_pedit |  slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [untag-lo.txt](untag-lo.txt) | skb_vlan_untag(), VLAN 0 tag with an edited inner type |  slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [xdp-lo.txt](xdp-lo.txt) | Loopback, generic XDP changes the Ethernet type (root) |  slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [hsr.txt](hsr.txt) | HSR |  slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [macsec.txt](macsec.txt) | MACsec, no keys |  slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [batman.txt](batman.txt) | batman-adv |  slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [rmnet.txt](rmnet.txt) | rmnet |  slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [mpls-gre.txt](mpls-gre.txt) | tc act_mpls push+pop into GRE |  slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [vlan-gretap.txt](vlan-gretap.txt) | tc act_vlan push+pop with act_pedit into gretap |  slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [ife-gretap.txt](ife-gretap.txt) | tc act_ife encode+decode with act_pedit into gretap |  slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [bridge-gretap.txt](bridge-gretap.txt) | Bridge that untags in software into gretap |  slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [ovs-gretap.txt](ovs-gretap.txt) | Open vSwitch, key_extract(), into gretap |  slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [nsh-gretap.txt](nsh-gretap.txt) | Open vSwitch, nsh_pop(), into gretap |  slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [batman-vrf.txt](batman-vrf.txt) | VRF that is a batman-adv port | slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [nft-lo.txt](nft-lo.txt) | Loopback, nftables egress rule writes the Ethernet type (root) | slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [ife-lo.txt](ife-lo.txt) | Loopback, tc act_ife encode+decode with act_pedit | slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [bpf-lo.txt](bpf-lo.txt) | Loopback, bpf_skb_vlan_pop() (root) | slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [mcast-mpls.txt](mcast-mpls.txt) | Multicast loopback, tc act_mpls on ingress | slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [ovs-lo.txt](ovs-lo.txt) | Open vSwitch, key_extract(), then looped back | slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [vxlan-bypass.txt](vxlan-bypass.txt) | VXLAN to a local address, tc act_mpls on egress | slab-out-of-bounds in ip6_rcv_core, read of size 8 | yes |
| [popmpls-gretap.txt](popmpls-gretap.txt) | Open vSwitch pop_mpls into gretap | slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [ovpn.txt](ovpn.txt) | tc act_mpls into ovpn | slab-out-of-bounds in ovpn_peer_get_by_dst, read of size 4 | no |
| [nbma-gretap.txt](nbma-gretap.txt) | tc act_mpls into gretap with no remote | slab-out-of-bounds in __ipv6_addr_type, read of size 4 | no |
| [sit.txt](sit.txt) | tc act_mpls into sit with no remote | slab-out-of-bounds in __ipv6_addr_type, read of size 4 | no |
| [ip6tnl.txt](ip6tnl.txt) | tc act_mpls into ip6tnl with no remote | slab-out-of-bounds in __ipv6_addr_type, read of size 4 | no |
| [lo-gretap.txt](lo-gretap.txt) | Loopback, act_pedit on egress, redirected to gretap on ingress | slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [macsec-gretap.txt](macsec-gretap.txt) | MACsec as a bridge port next to gretap | slab-out-of-bounds in tnl_update_pmtu, read of size 4 | yes, later in ip6_rcv_core() |
| [prp-gretap.txt](prp-gretap.txt) | PRP with a gretap port | slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [nft-reject.txt](nft-reject.txt) | nftables ingress reject on a looped packet | slab-out-of-bounds in icmp6_dev, read of size 8 | no |
| [xfrm-ah.txt](xfrm-ah.txt) | xfrm interface with an AH transport SA | out-of-bounds in ah_output, read of size 18446744073709551612 | no |
| [xfrm-esp.txt](xfrm-esp.txt) | xfrm interface with an ESP transport SA | No KASAN report: skb_under_panic BUG in skb_push(), called by esp_xmit() | yes |
| [xdp-gretap.txt](xdp-gretap.txt) | Generic XDP changes the type, then redirects to gretap (root). | slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [lwt-gre.txt](lwt-gre.txt) | BPF lwt_xmit pushes IPv6, then redirects to GRE (root). | slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [xdp-redirect-gretap.txt](xdp-redirect-gretap.txt) | Generic XDP only redirects a packet whose type had already changed (root) | slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [nft-rt.txt](nft-rt.txt) | Loopback with act_pedit, nftables ingress `rt ip6 nexthop` | slab-out-of-bounds in nft_rt_get_eval, read of size 4 | yes, later, in ip6_rcv_core |
| [flowtable-gretap.txt](flowtable-gretap.txt) | Flowtable removes two VLAN tags after the check, then sends to gretap | slab-out-of-bounds in tnl_update_pmtu, read of size 4 | no |
| [bridge-pppoe.txt](bridge-pppoe.txt) | Bridge netfilter, IPv6 under a PPPoE header, "rt ip6 nexthop" (root). Net `c7e9456f54e0` | slab-out-of-bounds in nft_rt_get_eval, read of size 4 | no |
| [ip6tnl-pmtu.txt](ip6tnl-pmtu.txt) | tc act_mpls into ip6tnl, IPv6 route on an IPv4 packet: leaks 16 bytes per packet | KMSAN: uninit-value in __rt6_find_exception_spinlock | no |

## Writes

Some of the reports show only the read, but the kernel writes as well:

- The 14 in tnl_update_pmtu() are for `rt6i_flags |= RTF_MODIFIED`. The same statement then writes the 4 bytes back.
- [xfrm-ah.txt](xfrm-ah.txt) is a memcpy() with a negative size.
