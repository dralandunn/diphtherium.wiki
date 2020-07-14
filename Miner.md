Main functions:
1. getblocktemplate from node
2. build candidate block
3. mine the block
4. broadcast the new block to network

**getblocktemplate**

The model replicates the full data structure, but currently only uses some of the data. Within Python the data is held in dictionary structure and converted to a `json` object for transmission

**Build Candidate Block**

A complex, multistage process.
1. From the unconfirmed transactions return in the `getblocktemplate` request select those to be included in the candidate block.
1. Calculate fees to be include with block reward in coinbase  transaction.
1. Build coinbase transaction.
1. Compute Merkle root for coinbase and other transactions.
1. Build the block header

**Mine the Block**


**Broadcast the New Block**
