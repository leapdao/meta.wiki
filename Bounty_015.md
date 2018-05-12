# Create Gas Orable

Plasma Chains can be attacked under load on the main network by making it hard for users to challenge exits on time.

## Scope:
Create a gas oracle that allows to have dynamic challenge times for different security related challenge periods. 

- collect gas cost on each submission of block by validator
- create internal function that averages the gas cost over last 20 blocks.

## Deliverables:
- code
- tests

## Gain for Circle:
- More secure exits in plasma chain.