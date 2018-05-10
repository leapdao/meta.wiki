# Block Submission

Enable block submission in node.

## Scope:
- Have a memory pool of transaction.
- Read time since last block in bridge contract.
- Assemble all transactions into block, submit hash and store block.
- Allow block data to be read through node API.
- No block data sharing needed. assume 1 contract = 1 node.

## Resources:
- bridge contract: https://github.com/parsec-labs/plasma-contracts
- lib implementation: https://github.com/parsec-labs/parsec-lib

## Deliverables:
- Unit tests.
- Integration tests.

## Gain for Circle:
- Foundation of Project Alice laid.
- working node implementation.
