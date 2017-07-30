The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 [[RFC2119](https://www.rfc-editor.org/rfc/rfc2119.txt)]. 

In this document, these words will appear with that interpretation   only when in ALL CAPS. Lower case uses of these words are not to be    interpreted as carrying significance described in RFC 2119.

Integers, no matter 16-bit, 32-bit or 64-bit, signed or unsigned MUST be conveyed in network byte order.
Well-known acronyms that may be applied in forming words are:
ID			Identification
RTT			Round-Trip Time
SN			Sequence Number

### ULTID
The Upper Layer Thread Identification. It is a 32-bit word that was allocated by one end point of an FSP connection and it unique in the local context of the end point.

### Session
A full FSP session consists of one connection that was originally established from scratch and all of its clones. However for this version of FSP session and connection are effectively interchangeable. A session is identified by an ULTID in the local context of the ULA endpoint.

### Transmit Transaction
An FSP packet is the data segment of the underlying IPv6 packet, or the payload of one UDP datagram without segmentation in the underlying IPv4 layer, while a transmit transaction of FSP is a sequence of FSP packets that were sent and marked by ULA as one continuous stream where all packets in the stream must be acknowledged before any further packet is allowed to be sent.

A PERSIST or MULTIPLY packet always starts a transmit transaction.

An ACK_CONNECT_REQ packet itself makes a singular particular transmit transaction.

### EoT
A transmit transaction is said to reach End of Transaction (EoT) if the 'End of Transaction' flag is set in a legitimate PURE_DATA, PERSIST or MULTIPLY packet. We said that the packet terminates the transmit transaction if the EoT flag is set.
An out-of-band KEEP_ALIVE or ACK_FLUSH packet whose sequence number equals that of the last received packet and whose EoT flag is set forcefully terminates the transmit transaction even if the EoT flag of the last received packet is unset.

An ACK_CONNECT_REQ packet itself marks end of the singular transmit transaction.

EOT/Termination of transmit transaction is unilateral. An FSP end node may not send further data if it has initiated EOT of its transmit direction unless the ACK_FLUSH packet in response of the EOT initiative is received. 

### Session Key
The session key is a bit string of at least 128 bits that means to resist against masquerade attack, either initially established during the negotiation phase or installed by the ULA after the FSP connection is set up.

Initially CRC64 is exploited to make a checksum that weekly protects the FSP packet against unintentional modification. The checksum is obfuscated with the initial session key. The initial session key is neither generated nor applied cryptographically.

After the FSP session is set up the ULA SHOULD establish a shared secret key to encrypt payload and/or authenticate the FSP packet. The installed key would be called the long-term session key. Here long-term means that the key could be used until the packet sequence space is exhausted. The packet sequence space is exhausted if the number of packets that use the same key reaches or exceeds 2,147,483,647(2^31-1).

### ICC
The Identity Check Code is a 64-bit value that depends on both the aforementioned session key and the FSP packet headers, optionally the payload as well, calculated with the same algorithm in the context of each FSP participant.

Only a packet with correct ICC can be accepted by any FSP participant unless even the initial session key had not been established.