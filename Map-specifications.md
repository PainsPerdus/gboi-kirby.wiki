## Chunk
- 8x8 tiles
- 1 tile = 4 bits
   - indicate the type of tiles
   - also used for spawners
- 3 bit flags (door at top, door at bottom, must be a corner)
  - note: chunks with only a door at the bottom are _not_ allowed
- 5 bit of clutter level

Total: 33 bytes

Note: in their compact format, chunks must be **sorted** by clutter level in ascending order.

## Small/Big common room

- four doors = 2 bytes (4 bits / door)
  - 1 bit : door open / not open
  - 3 bits : key needed to open the door (one-hot encoded)
  - note: 1111 = no door
- 16×16 or 24×24 tiles
  - 1 tile = 4 bits

