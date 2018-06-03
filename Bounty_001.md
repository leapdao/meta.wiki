# Plasma Node

Create a node to operate a plasma chain that can be used for basic transfer transactions.

## Scope:
- Chain has only UTXO model.
- Tx has min 1, max 2 inputs.
- Tx has min 1, max 2 outputs.
- Only type of transaction is UTXO spending.
- Deposit Events in PlasmaBridge create UXTO on chain
- Withdrawals in PlasmaBridge invalidate UTXO on chain

## Resources:
- bridge contract: https://github.com/parsec-labs/plasma-contracts
- lib implementation: https://github.com/parsec-labs/parsec-lib

## Deliverables:
- Validator app deployed somewhere.
- Rest API for validator.
- Instruction to run the node.

## Gain for Circle:
- Foundation of Project Alice laid.
- Understanding for fraud proofs and exits.
