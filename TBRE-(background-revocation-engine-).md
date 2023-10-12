When started, the HW revoker runs in the background to iterate through the specified memory range, and check & revoke capabilities based on the shadow memory content. 

For each memory address, it first loads the capability (2 memory words) and determines whether it needs to be revoked (i.e., tag==1 and corresponding shadow bit is set). If yes, the revoke proceeds to write back to the lower word location and clear its tag bit (the LSB 32-bit data stay intact).

Similar to the Flute revoker design, the TBRE detects pipeline collision cases, where a CPU write to the same address conflicts with the TBRE revocation operation, and preserve the CPU write to avoid corruption of the foreground program's data.

List of TBRE control/status registers:
|address|Register|Description|
|--|--|--|
|0x2004_8000|start_addr|bit 31:0 == starting address for the revoker run. Hardware assumes address is 8 -byte aligned and thus ignore bit[2:0] of this field |
|0x2004_8004|end_addr|bit 31:0 == (inclusive) ending address for the revoker run |
|0x2004_8008|ctrl|bit31:16: Read-only TBRE_PRESENT field. 0x5500 ==TBRE engine is present in the system, 0x0 == TBRE is not present <br> bit 0 == kick. This bit is read/writeable. Writing '1' to this bit starts a new run|
|0x2004_800c |Tbre_epoc | bit 31:0 = 32-bit incremental epoch (bit 0 is the engine busy status) |
|0x2004_8010 |Intr_status | bit 0: interrupt status (1'b1 == interrupt pending). Writing a '1' to Intr_enable clears the pending status |
|0x2004_8014 |Intr_enable | bit 0: interrupt enable|
