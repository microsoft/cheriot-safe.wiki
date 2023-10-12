When started, the HW revoker runs in the background to iterate through the specified memory range, and check & revoke capabilities based on the shadow memory content. 

For each memory address, it first loads the capability (2 memory words) and determines whether it needs to be revoked (i.e., tag==1 and corresponding shadow bit is set). If yes, the revoke proceeds to write back to the lower word location and clear its tag bit (the LSB 32-bit data stay intact).

Similar to the Flute revoker design, the TBRE detects pipeline collision cases, where a CPU write to the same address conflicts with the TBRE revocation operation, and preserve the CPU write to avoid corruption of the foreground program's data.

List of TBRE control/status registers:
|address|Field|Description|
|--|--|--|
|0x8f000000|start_addr|bit 31:0 == starting address for the revoker run. Hardware assumes address is 8 -byte aligned and thus ignore bit[2:0] of this field |
|0x8f000004|end_addr|bit 31:0 == (inclusive) ending address for the revoker run |
|0x8f000008|ctrl|bit31:24: Read-only TBRE_PRESENT field. 0x55 ==TBRE engine is present in the system, 0x0 == TBRE is not present <br> bit 15:8: Read-only TBRE run epoch, which increases by 1 either when a run is stared or a run is completed <br>bit 0 == kick. This bit is read/writeable. A transition from 0 to 1 starts a new run|
