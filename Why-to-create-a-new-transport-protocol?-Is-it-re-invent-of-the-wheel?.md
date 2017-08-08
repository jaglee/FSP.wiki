FSP means to solve issues caused by semantic overloading of Internet Protocol addresses as part of transport layer identifier.

Semantic overloading of Internet Protocol addresses as part of transport layer identifier in [TCP](https://www.rfc-editor.org/rfc/rfc793.txt) or [SCTP](https://www.rfc-editor.org/rfc/rfc4960.txt) has greatly complicated problems such as 
- mobility support
- multi-home
- multi-path transport
- transition towards IPv6

FSP is a connection-oriented transport layer protocol that provides mobility, multihoming and multipath support from the start. It is an architectural, maybe somewhat philosophical derivation from the Transport Control Protocol.

Firstly, IP address is a strict routing locator, although part of IPv6 address, the 'upper layer thread ID' part is an identifier of local significance. By comparison, IP address in TCP is an inherent component of the transport layer ID.

Secondly, there is no identification/identifier of global significance other than the domain name ([RFC1034](https://www.rfc-editor.org/rfc/rfc1034.txt), [RFC1035](https://www.rfc-editor.org/rfc/rfc1035.txt)) in the context of FSP.

And lastly, FSP introduces the concept of 'upper layer thread ID' that requires some fundamental changes of the de-facto standard TCP/IP Application Programming Interface, Berkley Socket.
