# Plasma Consensus Rules

Extend the node developed in Bounty 1 with Plasma consensus rules Enable block submission in node.

## Scope:
- Read time since last block in bridge contract.
- Assemble all transactions into block, submit hash and store block.
- Update validator list according to slot auction events

## Resources:
- bridge contract: https://github.com/parsec-labs/plasma-contracts
- lib implementation: https://github.com/parsec-labs/parsec-lib
- Tendermint consensus state machine: https://docs.google.com/drawings/d/1vkeKR6kQIlc1A7ru55qUItSwSXiEQUjHBT0YUZLyR6c

## Deliverables:
- Unit tests.
- Integration tests.

## Gain for Circle:
- working node implementation.
