Originally FSP is optimized towards IPv6 and 64-bit computing. In fact, the upper layer application is assumed to be addressed with IPv6-compatible address even in a pure IPv4 network.

When FSP is applied in an IPv6 networks, the lower layer addresses SHALL be IPv6. The rightmost 32 bits of each IPv6 address is designated as the ULTID which MUST keep unchanged across IPv6 address migration or translation. The leftmost 96 bits still holds the routing locator semantics. It can be argued that the routing scalability problem in the IPv6 network is effectively eliminated by such tuning of IPv6.

One FSP connection MAY associate with up to 4 lower layer addresses. Besides the IP addresses associated with an FSP connection MAY change after the FSP connection is established.

There are some interesting points to integrated FSP with IPv6.

Ubiquitous data encryption and/or authentication support.

### Advantages over Bump-in-the-API, Bump-in-the-Stack
+ Separation of identify and address locator
+ Security
+ FSP is optimized towards IPv6
##### Planning for Protocol Adoption and Subsequent Transitions [RFC8170](https://tools.ietf.org/html/rfc8170)

### More reasons to transit towards IPv6
It may be argued that by implements FSP over IPv6 it provides more reasons to transit towards IPv6:

+ Infrastructure-independent mobility support    
       To support mobility FSP does not assume any infrastructure prerequisite.
       However, it may take advantages of physical network mobility support or legacy IP mobility support for IPv4/IPv6 ([RFC3344]/[RFC6275]) to enhance reliability of FSP mobility support.

+ Elimination of routing scalability issue    
      FSP over IPv6 assumes that the leftmost 64-bit network prefix is effectively the locator that may be thoroughly optimized for routing efficiency. And thus it may be argued that the routing scalability problem does not exist at all for FSP over such tuned IPv6.

+ Network-level fault tolerance through inherent multihoming and multipath support

+ Resist against masquerade attacks

+ Ubiquitous encryption and/or authentication of data

+ Performance gains    
    Connection multiplication makes it easy to avoid head-of-line congestion, while mechanism of transmit transaction may save substantial acknowledgment overheads at the application layer.

+ Traffic class optimization    
    FSP support milk-type payload. IPv6 packet of a milk-type FSP payload should take a mark at the IPv6 traffic class field to let the underlying network layer to minimize delay.

### Integrated Proxy Mode of Host Name Resolution
In IPv6 network, if the global unicast IP address of the default gateway is configured, the initiator of the FSP connection MAY the IPv6 address of the default gateway as the destination IP address of the INIT_CONNECT packet.

If the global unicast IP address of the default gateway is not configured the default link-local gateway address, FE80::1, is applied instead.

The gateway that connects the IPv6 host should be able to resolve the IP address of the responder. If there are multiple IP addresses resolvable the gateway may arbitrarily select one.

If the gateway found that the responder is on the same link-local network with the initiator it must change the source and the destination IP addresses of the INIT_CONNECT packet to the link-local IP addresses of the initiator and the responder, respectively, and relay the packet onto the same link-local network.

If the gateway found that the responder is not on the same link-local network with the initiator it MUST select one public global unicast IP address resolved for the initiator and one public global unicast IP address resolved for the responder, and correspondingly update the 64-bit network prefix part of the source and the destination IP address field of the underlying IPv6 header of the packet, respectively, and relay the packet to the next gateway/router, or the responder itself. 

If the gateway is unable to resolve the IP address of the responder, it MUST NOT respond to the INIT_CONNECT packet.
The initiator decides whether to apply path selection according to the packet acknowledged. If the 64-bit prefix source address of the acknowledgment packet is already in the allowed address list field of the acknowledgment packet path selection is assumed done. Otherwise path selection is applied to determine the source and destination addresses of the CONNECT_REQUEST packet during end-to-end negotiation.

### Subtle tuning of the IPv6 architecture
To utilize IPv6 address space more efficiently FSP makes some slight tuning of address architecture when working over the IPv6 network. In an IPv6 packet that carries FSP payload each of the source and destination 128-bit IPv6 address is split into three parts: the 64-bit network prefix, the 32-bit aggregation host id and the 32-bit ULTID. 

+ Each physically network interface that has IPv6 address configured SHALL NOT have the network prefix configured longer than 96 bits, no matter that the IPv6 address is assigned by Stateless Address Autoconfiguration ([RFC4862]), stateful Dynamic Host Configuration Protocol for IPv6 ([RFC3315], [RFC3633]) or by some other means.

+ The ULA is the ultimate IPv6 end-point.

+ Every network node is effectively a router. Especially when FSP over UDP in the IPv4 network is exploited the two end point host nodes are treated as if they were routers connecting the IPv6 addressed ULAs across the IPv4 network.

+ Whenever an IPv6 interface is reconfigured, the leftmost 64 bits of any IPv6 address MAY change freely, the centermost 32 bits SHOULD be stable while the rightmost 32 bits MUST keep unmodified.
