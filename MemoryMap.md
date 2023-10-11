# CPU Memory

Below is the map of the CPU Memories

| Memory  | Address        |  Size |
|------------|-------------|-------|
| DBGMEM     | 0x0000_0000  |       |
| PLIC       | 0x1000_0000  |       |
| TBRE       | 0x1400_0000  | 4kB    |
| CLINT timer| 0x1400_1000  | 4kB    |
| IROM       | 0x2000_0000  | 32kB   | 
| IRAM       | 0x2004_0000  | 256kB  |
| DRAM       | 0x200F_0000  | 32kB   |
| GP RAM     | 0x8f02_0000  |  8kB   |


# Peripheral Memory map

Below is the Peripheral Memory map

| Peripheral  | Address     |  
|------------|-------------|  
| INTC       | 0x8f000600  |  
| TMR0       | 0x8f008000  |  
| TMR1       | 0x8f008080  |  
| DMA        | 0x8f009000  |  
| JTAG       | 0x8f00a000  |  
| UART0      | 0x8f00b000  |  
| SPI0_MGR   | 0x8f00c000  |  
| SPI0_SUB   | 0x8f00c020  |  
| I2C0_MGR   | 0x8f00d000  |  
| I2C0_SUB   | 0x8f00d020  |  
| GPIO0      | 0x8f00f000  |  
| GPIO1      | 0x8f00f800  |  
| SHARED_RAM | 0x8f020000  |  
| DMB        | 0x8f0f0000  |  
| DMB_MEM    | 0x90000000  |  

