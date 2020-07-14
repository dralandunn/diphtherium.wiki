Currently, only one node operates, but will be extended to create a small P2P network
The main functions are:
1. receive new transaction, check and place in `mempool`
2. respond to `getblocktemplate` request from miner
3. validate newly mined block and place on blockchain