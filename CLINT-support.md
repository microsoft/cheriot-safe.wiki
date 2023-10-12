Cheriot-safe supports software interrupt and MTIME/MTIMECMP functions

List of  registers:
|address|Register|Description|
|--|--|--|
|0x1400_1000|Sw_intr| bit 0 is a r/w register bit that directly drives the software_irq on cheriot-ibex core. Write '1' to assert and '0' to deasser irq |
|0x1400_1010|MTIME_LO| |
|0x1400_1014|MTIME_HI| |
|0x1400_1018|MTIMECMP_LO| |
|0x1400_101C|MTIMECMP_HI| |