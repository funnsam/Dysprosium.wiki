This engine implements part of the UCI protocol with several additions.

# Unimplemented commands
- `register`
- `go searchmoves`
- `go ponder`
- `go mate`
- `stop` (currently the engine runs on the same thread with the UCI client)
- `ponderhit`

# Additional commands
## `d`
Displays the board, the FEN string, the hash value, and the current phase.

## `eval`
Does `d` and also show the **static** evaluation. For a more accurate eval, use `go` instead.

## `move`
Plays a move on the board

## `bench`
Benchmarks the engine, giving out the node count and the node per second.