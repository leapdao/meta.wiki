# Truebit Extension of MVP

## Scope:
- Transform the [Truebit solver/challenger model](https://github.com/TrueBitFoundation/Developer-Resources) into miner/challenger model.
- Ability to add new type of transaction (output is data + destination smart contract).
- Ability to challenge transactions that have wrong outcome on root-chain.
- Smart contract that can execute the Truebit validation game.
- Some hard coded smart contract should be executable on the plasma Sidechain.
- Ability for miners to mine transactions that call and execute contract.
- Ability for challengers to challenge result of miners.

## Deliverables:
- Written state machine describing challenge execution + incentive model for operation.
- Smart contracts that enable validation game for tx execution.
- Validator app deployed somewhere that can handle tx type and holds static contracts.
- Extended rest API for validator.

## Gain for Circle:
- First smart contracts executed.
- Understanding of scope of work.
