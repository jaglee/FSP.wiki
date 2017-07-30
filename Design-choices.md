### Why applies CRC64
Instead of, say, xxhash. It is for sake of hardware-acceleration.

### Why chooses AES-GMAC
1.patent-free    
2.stardardized    
3.widely available hardware-implementations, based on widely available AES implementation    
4.reasonable software performance

### Why the FSP headers utilize 'header stack pointer', not type-length-value structure
To separate header and payload at the first time, so that it is easier to exploit parallel processing.
