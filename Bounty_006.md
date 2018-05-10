# API Spec V1 for Plasma Node

Design a minimal RESTful API that will allow to operate a node and support project Alice.

## Scope:
- Chain has only transfers.
- "Project Alice" can only list blocks, list transactions in block, and show transactions details
- "Project Alice" can only create, sign and submit new transfer transactions
- Node scope suggestion: getInfo, start, stop
- Block scope suggestion: getblockchaininfo, getbestblock, getblock, getchaintips
- Mempool scope suggestion: getmempoolinfo, getmempoolentry, getrawmempool
- and so on for other elements like: Transactions, Mining ...

## Resources:
- bcoin API: http://bcoin.io/api-docs/index.html#rpc-calls-mempool

## Deliverables:
- API docs deployed somewhere.

## Gain for Circle:
- Ability to implement CLI.
- Ability to Project Alice laid.
