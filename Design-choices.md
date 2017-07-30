#### Why applies CRC64
Instead of, say, xxhash. It is for sake of hardware-acceleration.

#### Why chooses AES-GMAC
1.patent-free    
2.stardardized    
3.widely available hardware-implementations, based on widely available AES implementation    
4.reasonable software performance

#### Why the FSP headers utilize 'header stack pointer', not type-length-value structure
To separate header and payload at the first time, so that it is easier to exploit parallel processing.

#### Why no implicit Revivable Disconnected Session Cache management
Or Disconnected Session Recycling Cache management?
Because of possible security complications.
Besides, connection multiplication make its usefulness doubtful.

#### Why no partial-order delivery, neither sub-stream
Because connection multiplication is good enough.
The same philosophical reason of why Object-oriented database management system didn't win over more traditional Relational DBMS.

#### Why Resource Reservation not integrated
It is suspected that resource reservation itself is too complex to be reasonably economical. It is arguably much more feasible to implement just two traffic class, the MINimal-Delay (MIND) traffic class and traditional TCP/IP best-effort traffic class.

If resource reservation is to be integrated, only in IPv6 networks does FSP support resource reservation integration. Except the assumption that resource reservation is unidirectional FSP does not exercise more limit on the protocol for reserving network resource. The upper layer application drives resource reservation process by calling API and obtains the IPv6 flow label allocated. ULA passes the flow label to the FSP node so that the IPv6-enabled node is bound with the flow label. The resource reservation may proceed simultaneously along with FSP end-to-end negotiation.

#### Why not selective acknowledgement bitmap?
Because practically packet loss is bursty, not perfect random.

#### Why the concept prototype consists of two sub-layers?
Separation of the minimal-state lower-level service (LLS) and the dynamic link library (DLL) is for sake of virtualization/cloud computing - design of FSP LLS host to FSP DLL virtual machine protocol.

