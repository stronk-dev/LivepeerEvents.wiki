Returns a list of events which have occurred on the livepeer TicketBroker contract <br>
Note that this only contains data which was catched while the backend was running <br>
So there might be some events missing <br>
URL: https://nframe.nl/api/livepeer/quotes<br>
RETURN VALUES:<br>
  [
  {
    "address":"0xa8bB618B1520E284046F3dFc448851A1Ff26e41B",
    "transactionHash":"0x30f7d76ac1fad19daa189412382f086e83556ff7c001ee0948e3b5332fe7cc9e",
    "transactionUrl":"https://arbiscan.io/tx/0x30f7d76ac1fad19daa189412382f086e83556ff7c001ee0948e3b5332fe7cc9e",
    "name":"WinningTicketRedeemed",
    "data":{
      "0":"0xc3c7c4C8f7061B7d6A72766Eee5359fE4F36e61E",
      "1":"0x10b21af759129F32C6064ADfb85d3eA2a8C0209c",
      "2":"137758642320000000",
      "3":"1681086388298490533839793507754249589838291964166049920452754000000000000",
      "4":"1",
      "5":"47659374509751798136847009996506638459300226853041846824327359919520067133193",
      "6":"0x00000000000000000000000000000000000000000000000000000000000009b495b5a886fde50dd4939c73a4afa7734209d9d98ef57ae5a511df79652f03db39",
      "sender":"0xc3c7c4C8f7061B7d6A72766Eee5359fE4F36e61E",
      "recipient":"0x10b21af759129F32C6064ADfb85d3eA2a8C0209c",
      "faceValue":"137758642320000000",
      "winProb":"1681086388298490533839793507754249589838291964166049920452754000000000000",
      "senderNonce":"1",
      "recipientRand":"47659374509751798136847009996506638459300226853041846824327359919520067133193",
      "auxData":"0x00000000000000000000000000000000000000000000000000000000000009b495b5a886fde50dd4939c73a4afa7734209d9d98ef57ae5a511df79652f03db39"
    },
    "blockNumber":7319828,
    "blockTime":1646267336
  },
  {
    "address":"0xa8bB618B1520E284046F3dFc448851A1Ff26e41B",
    "transactionHash":"0x3dc7a3d4ab884d6a5f348102a92155168f7bb3640431360690618c0e11cd669a",
    "transactionUrl":"https://arbiscan.io/tx/0x3dc7a3d4ab884d6a5f348102a92155168f7bb3640431360690618c0e11cd669a",
    "name":"WinningTicketTransfer",
    "data":{
      "0":"0xc3c7c4C8f7061B7d6A72766Eee5359fE4F36e61E",
      "1":"0x3b28a7D785356Dc67C7970666747e042305bfB79",
      "2":"25000000000000000",
      "sender":"0xc3c7c4C8f7061B7d6A72766Eee5359fE4F36e61E",
      "recipient":"0x3b28a7D785356Dc67C7970666747e042305bfB79",
      "amount":"25000000000000000"
    },
    "blockNumber":7321330,
    "blockTime":1646267991
  },
  and so on
  ]