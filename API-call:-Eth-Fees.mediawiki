// Export a summary of blockchain data<br>
// Currently includes: gas fees and livepeer contract fees on L1 and L2<br>
// NOTE: will be deprecated in the future in favor of a prometheus endpoint<br>
URL: https://nframe.nl/api/livepeer/blockchains<br>
RETURN VALUES:
  {
   "timestamp":1646325893854,                         // new Date().getTime(); => time in milliseconds of API call
   "blockchainTime":1646325893854,                    // new Date().getTime(); => time in milliseconds since last time blockchain data got updated,
   "l1block":14315284,                                // L1 eth block number
   "l2block":7367713,                                 // L2 eth block number
   "l1GasFeeInGwei":73.886751968,
   "l2GasFeeInGwei":0.603588057,
   "redeemRewardCostL1":0.07785351002090601,          // Eth cost of calling reward on layer 1
   "redeemRewardCostL2":0.000635992889016159,         // Eth cost of calling reward on layer 2
   "claimTicketCostL1":0.09849421750367862,           // Eth cost of claiming a ticket on layer 1
   "claimTicketCostL2":0.000804608834267451,          // Eth cost of claiming a ticket on layer 2
   "withdrawFeeCostL1":0.05090154395853078,           // Eth cost of withdrawing fees on layer 1
   "withdrawFeeCostL2":0.00041581965911204093,        // Eth cost of withdrawing fees on layer 2
  }
