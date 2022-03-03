Returns summary of Orchestrator <br>
If no address is supplied, will return data of Orchestrator 0x847791cbf03be716a7fe9dc8c9affe17bd49ae5e <br>
Methods of calling: <br>
POST request with orchAddr in the body <br>
GET requests with the orchAddr in the URL itself, either as subpath or URL parameter: <br>
https://nframe.nl/api/livepeer/getOrchestrator/0x847791cbf03be716a7fe9dc8c9affe17bd49ae5e <br>
https://nframe.nl/api/livepeer/getOrchestrator?orch=0x525419ff5707190389bfb5c87c375d710f5fcb0e <br>
RETURN VALUES:<br>
  {
  "transcoders":[
    {
      "activationRound":"2467",
      "deactivationRound":"57896044618658097711785492504343953926634992332820282019728792003956564819967",
      "active":true,
      "lastRewardRound":{
        "id":"2485",
        "length":"5760",
        "startBlock":"14313600",
        "endBlock":"14319360",
        "mintableTokens":"5714.655339950859691781",
        "volumeETH":"0.14648528124",
        "volumeUSD":"419.0533398549157323411961695233678",
        "totalActiveStake":"12363094.122709568049483258",
        "totalSupply":"25015098.284392226205868973",
        "participationRate":"0.494225286751054843083837253535311",
        "movedStake":"9.202213341744528511",
        "newStake":"0"
      },
      "rewardCut":"40000",
      "feeShare":"50000",
      "pendingFeeShare":"0",
      "pendingRewardCut":"0",
      "totalStake":"323.33061337049560945",
      "totalVolumeETH":"0.06585224184",
      "totalVolumeUSD":"184.3909644638700750643427692469367",
      "serviceURI":"https://livepeertothemoon.nframe.nl:8935",
      "delegators":[
        {
          "id":"0x5870c09ffd529d71ea8a78ff839ae4477ba292ea",
          "bondedAmount":"250",
          "startRound":"2485"
        },
        {
          "id":"0x847791cbf03be716a7fe9dc8c9affe17bd49ae5e",
          "bondedAmount":"72.499263279862353672",
          "startRound":"2467"
        }
      ],
      "delegator":{
        "id":"0x847791cbf03be716a7fe9dc8c9affe17bd49ae5e",
        "bondedAmount":"72.499263279862353672",
        "startRound":"2467"
      }
    }
  ]
  }