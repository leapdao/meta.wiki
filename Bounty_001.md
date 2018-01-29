# Minimal Viable Plasma Implementation

Create minimal working Sidechain that can be used for basic transfer transactions.

## Scope:
- Implementation that has basic functionality as in [Spec](https://ethresear.ch/t/minimal-viable-plasma/426).
- PoA validator that stores blocks and transactions in some DB.
- Sidechain has only UTXO model.
- Tx has min 1, max 2 inputs.
- Tx has min 1, max 2 outputs.
- Only type of transaction is UTXO spending.

## Deliverables:
- Plasma contracts with 4 function as proposed in spec.
- Validator app deployed somewhere.
- Rest API for validator.

## Gain for Circle:
- Foundation of sidechain laid.
- Understanding for fraud proofs and exits.
