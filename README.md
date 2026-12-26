# Notes

## Endianness

### Definition
 - order in which bytes are arranged in memory
 - ensures bytes are read in a specific order
 - right to left, left to right
 - internet makes it so that left to right and right to left can communicate, needs conversion

### Big-endian (BE)
 - stores most significant byte first (the big end)
 - lowest memory address is the largest
 - left to right
#### Example
 - most significant byte is stored at lowest memory address
 - 0x12345678 would be stored like this
 | Label | | | | |
 |-------|-|-|-|-|
 | Address | 00 | 01 | 02 | 03 |
 | Data | 12 | 34 | 56 | 78 |
### Little-endian (LE)
 - least significant bit first (the little end)
 - byte at lowest memory addr is smallest
 - right to left




