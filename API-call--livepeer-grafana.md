// Export a summary of known data for displaying on Grafana dashboard
// Currently includes: top 200 coin data, gas fees and contract event costs on L1 and L2
// NOTE: will be deprecated in the future in favor of a prometheus endpoint
URL: https://nframe.nl/api/livepeer/grafana
RETURN VALUES:
{
   "timestamp":1646325893854,                         // new Date().getTime(); => time in milliseconds of API call
   "cmcTime":1646325705669,                           // new Date().getTime(); => time in milliseconds since last time coin data got updated
   "blockchainTime":1646325893854,                    // new Date().getTime(); => time in milliseconds since last time blockchain data got updated
   "l1GasFeeInGwei":73.886751968,
   "l2GasFeeInGwei":0.603588057,
   "ethPriceInDollar":2824.084189636326,
   "lptPriceInDollar":25.517054104906016,
   "redeemRewardCostL1":0.07785351002090601,          // Eth cost of calling reward on layer 1
   "redeemRewardCostL2":0.000635992889016159,         // Eth cost of calling reward on layer 2
   "claimTicketCostL1":0.09849421750367862,           // Eth cost of claiming a ticket on layer 1
   "claimTicketCostL2":0.000804608834267451,          // Eth cost of claiming a ticket on layer 2
   "withdrawFeeCostL1":0.05090154395853078,           // Eth cost of withdrawing fees on layer 1
   "withdrawFeeCostL2":0.00041581965911204093,        // Eth cost of withdrawing fees on layer 2
   "quotes":{                                         // List of top 200 coin data
      "BTC":{                                         // Sorted by symbol name
         "price":42519.18792870739,                   // Prices all in dollars
         "volume_24h":22856503457.577976,
         "volume_change_24h":-24.0426,
         "percent_change_1h":-0.64236709,
         "percent_change_24h":-4.12737291,
         "percent_change_7d":17.79032976,
         "percent_change_30d":9.16809115,
         "percent_change_60d":-10.63872277,
         "percent_change_90d":-23.35050007,
         "market_cap":806736749185.6315,
         "market_cap_dominance":43.0193,
         "fully_diluted_market_cap":892902946502.86,
         "last_updated":"2022-03-03T16:40:00.000Z"
      },
      ...
      and so on
      ...
}