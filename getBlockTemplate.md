A protocol whereby a miner can request data from a node to build the next block. The request is of the form:

    {"id": 0, 
      "method": "getblocktemplate", 
      "params": [{
                  "capabilities": ["coinbasetxn", "workid", "coinbase/append"]
                 }
                ]
    }

The reply contains the following data:

     {
      "error": null,
      "result": {
      "coinbasetxn": {
                      "data": "01000000010000000000000000000000000000000000000000000000000000000000000000ffffffff
                               1302955d0f00456c6967697573005047dc66085ffffffff02fff1052a010000001976a9144ebeb1cd26d62276
                               35828d60d3e0ed7d0da248fb88ac01000000000000001976a9147c866aee1fa2f3b3d5effad576df3
                               dbf1f07475588ac00000000"
                     },
     "previousblockhash": "000000004d424dec1c660a68456b8271d09628a80cc62583e5904f5894a2483c",
     "transactions": [],
     "expires": 120,
     "target": "00000000ffffffffffffffffffffffffffffffffffffffffffffffffffffffff",
     "longpollid": "some gibberish",
     "height": 23957,
     "version": 2,
     "curtime": 1346886758,
     "mutable": ["coinbase/append"],
     "bits": "ffff001d"
                },
     "id": 0
     }
