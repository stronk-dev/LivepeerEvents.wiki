Here is a dump of the redux state (withheld some coin info cuz its too much info), for easy debugging:
```
{
    "quotes": {
        "BTC": {
            "price": 43844.798246101534,
            "volume_24h": 28898094081.102356,
            "volume_change_24h": -11.0833,
            "percent_change_1h": -0.62739453,
            "percent_change_24h": -1.59149818,
            "percent_change_7d": 17.48387258,
            "percent_change_30d": 14.02910098,
            "percent_change_60d": -7.96914296,
            "percent_change_90d": -22.49972352,
            "market_cap": 831856658992.5123,
            "market_cap_dominance": 43.1123,
            "fully_diluted_market_cap": 920740763168.13,
            "last_updated": "2022-03-03T00:08:00.000Z"
        },
        "ETH": {
            "price": 2944.157260245471,
            "volume_24h": 16488302118.09533,
            "volume_change_24h": -11.1073,
            "percent_change_1h": -0.73500239,
            "percent_change_24h": -1.07750259,
            "percent_change_7d": 14.05281954,
            "percent_change_30d": 9.65476241,
            "percent_change_60d": -21.85483943,
            "percent_change_90d": -34.87843579,
            "market_cap": 352707423338.70807,
            "market_cap_dominance": 18.2874,
            "fully_diluted_market_cap": 352707423338.71,
            "last_updated": "2022-03-03T00:07:00.000Z"
        },
    },
    "events": [
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "transactionUrl": "https://arbiscan.io/tx/0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x9D5611bf0DAdddb4441A709141d9229d7F6b3e47",
                "1": "0x93a8F51C5CbE950F5a92d2F1BDE30Fc0E056E64a",
                "2": "150356269547413752496",
                "3": "26363535408952935",
                "4": "2482",
                "5": "2483",
                "delegate": "0x9D5611bf0DAdddb4441A709141d9229d7F6b3e47",
                "delegator": "0x93a8F51C5CbE950F5a92d2F1BDE30Fc0E056E64a",
                "rewards": "150356269547413752496",
                "fees": "26363535408952935",
                "startRound": "2482",
                "endRound": "2483"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "transactionUrl": "https://arbiscan.io/tx/0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "name": "Unbond",
            "data": {
                "0": "0x9D5611bf0DAdddb4441A709141d9229d7F6b3e47",
                "1": "0x93a8F51C5CbE950F5a92d2F1BDE30Fc0E056E64a",
                "2": "6",
                "3": "35107231130645250367",
                "4": "2490",
                "delegate": "0x9D5611bf0DAdddb4441A709141d9229d7F6b3e47",
                "delegator": "0x93a8F51C5CbE950F5a92d2F1BDE30Fc0E056E64a",
                "unbondingLockId": "6",
                "amount": "35107231130645250367",
                "withdrawRound": "2490"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "transactionUrl": "https://arbiscan.io/tx/0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x0000000000000000000000000000000000000000",
                "1": "0x3E124181762fe82A9D7d35D92393CFa148D3200B",
                "2": "0",
                "3": "0",
                "4": "1",
                "5": "2483",
                "delegate": "0x0000000000000000000000000000000000000000",
                "delegator": "0x3E124181762fe82A9D7d35D92393CFa148D3200B",
                "rewards": "0",
                "fees": "0",
                "startRound": "1",
                "endRound": "2483"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "transactionUrl": "https://arbiscan.io/tx/0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "name": "Rebond",
            "data": {
                "0": "0x9D5611bf0DAdddb4441A709141d9229d7F6b3e47",
                "1": "0x3E124181762fe82A9D7d35D92393CFa148D3200B",
                "2": "0",
                "3": "35107231130645250367",
                "delegate": "0x9D5611bf0DAdddb4441A709141d9229d7F6b3e47",
                "delegator": "0x3E124181762fe82A9D7d35D92393CFa148D3200B",
                "unbondingLockId": "0",
                "amount": "35107231130645250367"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "transactionUrl": "https://arbiscan.io/tx/0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "name": "TransferBond",
            "data": {
                "0": "0x93a8F51C5CbE950F5a92d2F1BDE30Fc0E056E64a",
                "1": "0x3E124181762fe82A9D7d35D92393CFa148D3200B",
                "2": "6",
                "3": "0",
                "4": "35107231130645250367",
                "oldDelegator": "0x93a8F51C5CbE950F5a92d2F1BDE30Fc0E056E64a",
                "newDelegator": "0x3E124181762fe82A9D7d35D92393CFa148D3200B",
                "oldUnbondingLockId": "6",
                "newUnbondingLockId": "0",
                "amount": "35107231130645250367"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "transactionUrl": "https://arbiscan.io/tx/0x7ad08768723601b9af80e51c2556b2bc86d40a73a9d1dfe69eee301735421916",
            "name": "WithdrawFees",
            "data": {
                "0": "0x93a8F51C5CbE950F5a92d2F1BDE30Fc0E056E64a",
                "1": "0x3E124181762fe82A9D7d35D92393CFa148D3200B",
                "2": "9716234214669",
                "delegator": "0x93a8F51C5CbE950F5a92d2F1BDE30Fc0E056E64a",
                "recipient": "0x3E124181762fe82A9D7d35D92393CFa148D3200B",
                "amount": "9716234214669"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xceca0bbad3e9b6afa6bbd4480e708dd695ad44476d69f310fe102732053e247d",
            "transactionUrl": "https://arbiscan.io/tx/0xceca0bbad3e9b6afa6bbd4480e708dd695ad44476d69f310fe102732053e247d",
            "name": "Unbond",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "2": "159",
                "3": "175733842712120453896",
                "4": "2490",
                "delegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "delegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "unbondingLockId": "159",
                "amount": "175733842712120453896",
                "withdrawRound": "2490"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xceca0bbad3e9b6afa6bbd4480e708dd695ad44476d69f310fe102732053e247d",
            "transactionUrl": "https://arbiscan.io/tx/0xceca0bbad3e9b6afa6bbd4480e708dd695ad44476d69f310fe102732053e247d",
            "name": "TransferBond",
            "data": {
                "0": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "1": "0xC155eFbEb10AD1dEbedcd4F05DC0e669e5ba7e25",
                "2": "159",
                "3": "0",
                "4": "175733842712120453896",
                "oldDelegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "newDelegator": "0xC155eFbEb10AD1dEbedcd4F05DC0e669e5ba7e25",
                "oldUnbondingLockId": "159",
                "newUnbondingLockId": "0",
                "amount": "175733842712120453896"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xceca0bbad3e9b6afa6bbd4480e708dd695ad44476d69f310fe102732053e247d",
            "transactionUrl": "https://arbiscan.io/tx/0xceca0bbad3e9b6afa6bbd4480e708dd695ad44476d69f310fe102732053e247d",
            "name": "WithdrawFees",
            "data": {
                "0": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "1": "0xC155eFbEb10AD1dEbedcd4F05DC0e669e5ba7e25",
                "2": "92238007110877",
                "delegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "recipient": "0xC155eFbEb10AD1dEbedcd4F05DC0e669e5ba7e25",
                "amount": "92238007110877"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xceca0bbad3e9b6afa6bbd4480e708dd695ad44476d69f310fe102732053e247d",
            "transactionUrl": "https://arbiscan.io/tx/0xceca0bbad3e9b6afa6bbd4480e708dd695ad44476d69f310fe102732053e247d",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x0000000000000000000000000000000000000000",
                "1": "0xC155eFbEb10AD1dEbedcd4F05DC0e669e5ba7e25",
                "2": "0",
                "3": "0",
                "4": "1",
                "5": "2483",
                "delegate": "0x0000000000000000000000000000000000000000",
                "delegator": "0xC155eFbEb10AD1dEbedcd4F05DC0e669e5ba7e25",
                "rewards": "0",
                "fees": "0",
                "startRound": "1",
                "endRound": "2483"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xceca0bbad3e9b6afa6bbd4480e708dd695ad44476d69f310fe102732053e247d",
            "transactionUrl": "https://arbiscan.io/tx/0xceca0bbad3e9b6afa6bbd4480e708dd695ad44476d69f310fe102732053e247d",
            "name": "Rebond",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0xC155eFbEb10AD1dEbedcd4F05DC0e669e5ba7e25",
                "2": "0",
                "3": "175733842712120453896",
                "delegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "delegator": "0xC155eFbEb10AD1dEbedcd4F05DC0e669e5ba7e25",
                "unbondingLockId": "0",
                "amount": "175733842712120453896"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x54d9a38f93196661720cdfb2a9860594c44cecaa7bb8265f52204b8d2cff0bc1",
            "transactionUrl": "https://arbiscan.io/tx/0x54d9a38f93196661720cdfb2a9860594c44cecaa7bb8265f52204b8d2cff0bc1",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x0000000000000000000000000000000000000000",
                "1": "0xD48D262e087ccfE160A3472813A8BE01f7e35F62",
                "2": "0",
                "3": "0",
                "4": "1",
                "5": "2483",
                "delegate": "0x0000000000000000000000000000000000000000",
                "delegator": "0xD48D262e087ccfE160A3472813A8BE01f7e35F62",
                "rewards": "0",
                "fees": "0",
                "startRound": "1",
                "endRound": "2483"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x54d9a38f93196661720cdfb2a9860594c44cecaa7bb8265f52204b8d2cff0bc1",
            "transactionUrl": "https://arbiscan.io/tx/0x54d9a38f93196661720cdfb2a9860594c44cecaa7bb8265f52204b8d2cff0bc1",
            "name": "Bond",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0x0000000000000000000000000000000000000000",
                "2": "0xD48D262e087ccfE160A3472813A8BE01f7e35F62",
                "3": "35000000000000000000",
                "4": "35000000000000000000",
                "newDelegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "oldDelegate": "0x0000000000000000000000000000000000000000",
                "delegator": "0xD48D262e087ccfE160A3472813A8BE01f7e35F62",
                "additionalAmount": "35000000000000000000",
                "bondedAmount": "35000000000000000000"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7956d0c81cc270e608650dd2e212df437afec7428ef0a2dfa935d2556cf6c92c",
            "transactionUrl": "https://arbiscan.io/tx/0x7956d0c81cc270e608650dd2e212df437afec7428ef0a2dfa935d2556cf6c92c",
            "name": "TransferBond",
            "data": {
                "0": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "1": "0x174c20fa67ac8825847Ac1083731E4EC537C8460",
                "2": "160",
                "3": "0",
                "4": "114453017599727183351",
                "oldDelegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "newDelegator": "0x174c20fa67ac8825847Ac1083731E4EC537C8460",
                "oldUnbondingLockId": "160",
                "newUnbondingLockId": "0",
                "amount": "114453017599727183351"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7956d0c81cc270e608650dd2e212df437afec7428ef0a2dfa935d2556cf6c92c",
            "transactionUrl": "https://arbiscan.io/tx/0x7956d0c81cc270e608650dd2e212df437afec7428ef0a2dfa935d2556cf6c92c",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x0000000000000000000000000000000000000000",
                "1": "0x174c20fa67ac8825847Ac1083731E4EC537C8460",
                "2": "0",
                "3": "0",
                "4": "1",
                "5": "2483",
                "delegate": "0x0000000000000000000000000000000000000000",
                "delegator": "0x174c20fa67ac8825847Ac1083731E4EC537C8460",
                "rewards": "0",
                "fees": "0",
                "startRound": "1",
                "endRound": "2483"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7956d0c81cc270e608650dd2e212df437afec7428ef0a2dfa935d2556cf6c92c",
            "transactionUrl": "https://arbiscan.io/tx/0x7956d0c81cc270e608650dd2e212df437afec7428ef0a2dfa935d2556cf6c92c",
            "name": "Unbond",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "2": "160",
                "3": "114453017599727183351",
                "4": "2490",
                "delegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "delegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "unbondingLockId": "160",
                "amount": "114453017599727183351",
                "withdrawRound": "2490"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7956d0c81cc270e608650dd2e212df437afec7428ef0a2dfa935d2556cf6c92c",
            "transactionUrl": "https://arbiscan.io/tx/0x7956d0c81cc270e608650dd2e212df437afec7428ef0a2dfa935d2556cf6c92c",
            "name": "Rebond",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0x174c20fa67ac8825847Ac1083731E4EC537C8460",
                "2": "0",
                "3": "114453017599727183351",
                "delegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "delegator": "0x174c20fa67ac8825847Ac1083731E4EC537C8460",
                "unbondingLockId": "0",
                "amount": "114453017599727183351"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7956d0c81cc270e608650dd2e212df437afec7428ef0a2dfa935d2556cf6c92c",
            "transactionUrl": "https://arbiscan.io/tx/0x7956d0c81cc270e608650dd2e212df437afec7428ef0a2dfa935d2556cf6c92c",
            "name": "WithdrawFees",
            "data": {
                "0": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "1": "0x174c20fa67ac8825847Ac1083731E4EC537C8460",
                "2": "60073336406345",
                "delegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "recipient": "0x174c20fa67ac8825847Ac1083731E4EC537C8460",
                "amount": "60073336406345"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x23b41d7f7fd388766484d7288ec164171a185e15d09a694270c091164ecdbafe",
            "transactionUrl": "https://arbiscan.io/tx/0x23b41d7f7fd388766484d7288ec164171a185e15d09a694270c091164ecdbafe",
            "name": "Unbond",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "2": "161",
                "3": "13175701400114191076727",
                "4": "2490",
                "delegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "delegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "unbondingLockId": "161",
                "amount": "13175701400114191076727",
                "withdrawRound": "2490"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x23b41d7f7fd388766484d7288ec164171a185e15d09a694270c091164ecdbafe",
            "transactionUrl": "https://arbiscan.io/tx/0x23b41d7f7fd388766484d7288ec164171a185e15d09a694270c091164ecdbafe",
            "name": "TransferBond",
            "data": {
                "0": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "1": "0x2cC53Ae643038a51C0F10964efEdb04285607771",
                "2": "161",
                "3": "0",
                "4": "13175701400114191076727",
                "oldDelegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "newDelegator": "0x2cC53Ae643038a51C0F10964efEdb04285607771",
                "oldUnbondingLockId": "161",
                "newUnbondingLockId": "0",
                "amount": "13175701400114191076727"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x23b41d7f7fd388766484d7288ec164171a185e15d09a694270c091164ecdbafe",
            "transactionUrl": "https://arbiscan.io/tx/0x23b41d7f7fd388766484d7288ec164171a185e15d09a694270c091164ecdbafe",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x0000000000000000000000000000000000000000",
                "1": "0x2cC53Ae643038a51C0F10964efEdb04285607771",
                "2": "0",
                "3": "0",
                "4": "1",
                "5": "2483",
                "delegate": "0x0000000000000000000000000000000000000000",
                "delegator": "0x2cC53Ae643038a51C0F10964efEdb04285607771",
                "rewards": "0",
                "fees": "0",
                "startRound": "1",
                "endRound": "2483"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x23b41d7f7fd388766484d7288ec164171a185e15d09a694270c091164ecdbafe",
            "transactionUrl": "https://arbiscan.io/tx/0x23b41d7f7fd388766484d7288ec164171a185e15d09a694270c091164ecdbafe",
            "name": "Rebond",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0x2cC53Ae643038a51C0F10964efEdb04285607771",
                "2": "0",
                "3": "13175701400114191076727",
                "delegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "delegator": "0x2cC53Ae643038a51C0F10964efEdb04285607771",
                "unbondingLockId": "0",
                "amount": "13175701400114191076727"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x23b41d7f7fd388766484d7288ec164171a185e15d09a694270c091164ecdbafe",
            "transactionUrl": "https://arbiscan.io/tx/0x23b41d7f7fd388766484d7288ec164171a185e15d09a694270c091164ecdbafe",
            "name": "WithdrawFees",
            "data": {
                "0": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "1": "0x2cC53Ae643038a51C0F10964efEdb04285607771",
                "2": "6915574260931571",
                "delegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "recipient": "0x2cC53Ae643038a51C0F10964efEdb04285607771",
                "amount": "6915574260931571"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x090e2239af5d61bdd36f75574c9dbbc30ec36cf7289263bf4d3bd1b181343a0a",
            "transactionUrl": "https://arbiscan.io/tx/0x090e2239af5d61bdd36f75574c9dbbc30ec36cf7289263bf4d3bd1b181343a0a",
            "name": "Reward",
            "data": {
                "0": "0xA6A9eB29e786B5233bD99C0bA28bE882fe954a0e",
                "1": "51658661145795393831",
                "transcoder": "0xA6A9eB29e786B5233bD99C0bA28bE882fe954a0e",
                "amount": "51658661145795393831"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x868a525fcf60396de6c3edddb1240f5cca6e85f7b897ad60d60ab1dcea0d97fd",
            "transactionUrl": "https://arbiscan.io/tx/0x868a525fcf60396de6c3edddb1240f5cca6e85f7b897ad60d60ab1dcea0d97fd",
            "name": "Reward",
            "data": {
                "0": "0x76A65814b6e0fa5a3598Ef6503FA1D990ec0E61A",
                "1": "1093742485329553386",
                "transcoder": "0x76A65814b6e0fa5a3598Ef6503FA1D990ec0E61A",
                "amount": "1093742485329553386"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x5cdce74055fe6e6142b9622a961df1f3452a1320dfa20be008112d27e6442211",
            "transactionUrl": "https://arbiscan.io/tx/0x5cdce74055fe6e6142b9622a961df1f3452a1320dfa20be008112d27e6442211",
            "name": "Reward",
            "data": {
                "0": "0x731808aD8B1C3D13E8972DB838adA5fC6Ae3C2C8",
                "1": "235725905231152868297",
                "transcoder": "0x731808aD8B1C3D13E8972DB838adA5fC6Ae3C2C8",
                "amount": "235725905231152868297"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x68528f7b8ebeca0cd09c3d0487556b6fb76abf00a588b850e43f9ba02f924307",
            "transactionUrl": "https://arbiscan.io/tx/0x68528f7b8ebeca0cd09c3d0487556b6fb76abf00a588b850e43f9ba02f924307",
            "name": "Reward",
            "data": {
                "0": "0xE0a4A877cd0a07Da7C08dFFeBC2546a4713147F2",
                "1": "295922953376755408943",
                "transcoder": "0xE0a4A877cd0a07Da7C08dFFeBC2546a4713147F2",
                "amount": "295922953376755408943"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x4f8e7d1f4ceb41602f260fcc61b94751d572244c8e5dd2c7b6fe24cfa5d17182",
            "transactionUrl": "https://arbiscan.io/tx/0x4f8e7d1f4ceb41602f260fcc61b94751d572244c8e5dd2c7b6fe24cfa5d17182",
            "name": "Reward",
            "data": {
                "0": "0x9C10672CEE058Fd658103d90872fE431bb6C0AFa",
                "1": "1157974379239175896961",
                "transcoder": "0x9C10672CEE058Fd658103d90872fE431bb6C0AFa",
                "amount": "1157974379239175896961"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xac05246826969d907b0a64c218a66404f687117a5f0e31aee0bdc25e0ff32a79",
            "transactionUrl": "https://arbiscan.io/tx/0xac05246826969d907b0a64c218a66404f687117a5f0e31aee0bdc25e0ff32a79",
            "name": "Reward",
            "data": {
                "0": "0x4FF088AC5422f994486663FF903b040692797168",
                "1": "361182152053189258191",
                "transcoder": "0x4FF088AC5422f994486663FF903b040692797168",
                "amount": "361182152053189258191"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xa754aa1330e6a433cd93ae5520ef1be6a3b8253a105bf3ae0163ee397d91b32e",
            "transactionUrl": "https://arbiscan.io/tx/0xa754aa1330e6a433cd93ae5520ef1be6a3b8253a105bf3ae0163ee397d91b32e",
            "name": "Reward",
            "data": {
                "0": "0x5ee7DA5c64150b68131692c227192fb28a240E52",
                "1": "18008988570365582",
                "transcoder": "0x5ee7DA5c64150b68131692c227192fb28a240E52",
                "amount": "18008988570365582"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x280ecd2759ebd7a995742a9e2ef0dbe538160cd60886cfa20ca22fc96d355e49",
            "transactionUrl": "https://arbiscan.io/tx/0x280ecd2759ebd7a995742a9e2ef0dbe538160cd60886cfa20ca22fc96d355e49",
            "name": "Reward",
            "data": {
                "0": "0x9D2B4E5c4b1fd81D06b883B0Aca661B771c39EA3",
                "1": "139821713149254304979",
                "transcoder": "0x9D2B4E5c4b1fd81D06b883B0Aca661B771c39EA3",
                "amount": "139821713149254304979"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x267274fa47cef534c23ae3ef45f619d75a001fe33f529cfbb286f70cd344603f",
            "transactionUrl": "https://arbiscan.io/tx/0x267274fa47cef534c23ae3ef45f619d75a001fe33f529cfbb286f70cd344603f",
            "name": "Reward",
            "data": {
                "0": "0xF63B84aaa39C4406Ebf2d1e3D6ACB1fB51f19dBd",
                "1": "61546388289226598",
                "transcoder": "0xF63B84aaa39C4406Ebf2d1e3D6ACB1fB51f19dBd",
                "amount": "61546388289226598"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xc66fc54aae804dc99f1ca22c1f4461585e6ee668d95fcbcda0eceb16828d86eb",
            "transactionUrl": "https://arbiscan.io/tx/0xc66fc54aae804dc99f1ca22c1f4461585e6ee668d95fcbcda0eceb16828d86eb",
            "name": "Reward",
            "data": {
                "0": "0xd0AA1b9d0cd06caFA6AF5C1aF272be88c38AA831",
                "1": "104578316345985673575",
                "transcoder": "0xd0AA1b9d0cd06caFA6AF5C1aF272be88c38AA831",
                "amount": "104578316345985673575"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x9f7966fcb0d07e65cb2520275c265d8d5dcececc5d2cf35145ddd374ca7ab387",
            "transactionUrl": "https://arbiscan.io/tx/0x9f7966fcb0d07e65cb2520275c265d8d5dcececc5d2cf35145ddd374ca7ab387",
            "name": "Reward",
            "data": {
                "0": "0x4712e01e944802613de3A0A6d23274E7e0243015",
                "1": "90537108727502745495",
                "transcoder": "0x4712e01e944802613de3A0A6d23274E7e0243015",
                "amount": "90537108727502745495"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xcb189a479e057821bf192b1c52e6830f4d37e2d86d22a06e1621fac16def7b83",
            "transactionUrl": "https://arbiscan.io/tx/0xcb189a479e057821bf192b1c52e6830f4d37e2d86d22a06e1621fac16def7b83",
            "name": "Reward",
            "data": {
                "0": "0x104a7CA059A35Fd4dEF5Ecb16600B2CaA1Fe1361",
                "1": "49768429952292349",
                "transcoder": "0x104a7CA059A35Fd4dEF5Ecb16600B2CaA1Fe1361",
                "amount": "49768429952292349"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x5e6c581c7cd48f0af18e1f720d3b01f73466e2138502c40373aebed9ee67ce4d",
            "transactionUrl": "https://arbiscan.io/tx/0x5e6c581c7cd48f0af18e1f720d3b01f73466e2138502c40373aebed9ee67ce4d",
            "name": "Reward",
            "data": {
                "0": "0xb5164D6B780786338C52F4787ABba0e4a371Af4d",
                "1": "16454298069890261364",
                "transcoder": "0xb5164D6B780786338C52F4787ABba0e4a371Af4d",
                "amount": "16454298069890261364"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7c173133bc8a4f0264bfd32353d26303f680df4278e45a12206af7505fbb8d5a",
            "transactionUrl": "https://arbiscan.io/tx/0x7c173133bc8a4f0264bfd32353d26303f680df4278e45a12206af7505fbb8d5a",
            "name": "Reward",
            "data": {
                "0": "0xB9EF631F4acfF1E24aEcec4B895bc190F1c26cf1",
                "1": "247496748905935861",
                "transcoder": "0xB9EF631F4acfF1E24aEcec4B895bc190F1c26cf1",
                "amount": "247496748905935861"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x704c3c1a4837f69be2bb42265a67be8c3d1b1351fc5a0b617a954c9ce9a18264",
            "transactionUrl": "https://arbiscan.io/tx/0x704c3c1a4837f69be2bb42265a67be8c3d1b1351fc5a0b617a954c9ce9a18264",
            "name": "Reward",
            "data": {
                "0": "0xF5A88945ce64b5648B895E05EB1edF693dDe8905",
                "1": "116138730205602686016",
                "transcoder": "0xF5A88945ce64b5648B895E05EB1edF693dDe8905",
                "amount": "116138730205602686016"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x6bb2fc388f918ac2a9f16b28db55a2335342e63c602eb7c07374e7ed49536f37",
            "transactionUrl": "https://arbiscan.io/tx/0x6bb2fc388f918ac2a9f16b28db55a2335342e63c602eb7c07374e7ed49536f37",
            "name": "Reward",
            "data": {
                "0": "0xd00354656922168815Fcd1e51CBddB9e359e3C7F",
                "1": "41034726093539557",
                "transcoder": "0xd00354656922168815Fcd1e51CBddB9e359e3C7F",
                "amount": "41034726093539557"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x79e47538e1c78e42abf5ed23c1dc112b0e630868e9c248b020916668a1bfeac9",
            "transactionUrl": "https://arbiscan.io/tx/0x79e47538e1c78e42abf5ed23c1dc112b0e630868e9c248b020916668a1bfeac9",
            "name": "Reward",
            "data": {
                "0": "0x10e0A91E652b05e9C7449ff457Cf2E96C3037fB7",
                "1": "631403462519598109",
                "transcoder": "0x10e0A91E652b05e9C7449ff457Cf2E96C3037fB7",
                "amount": "631403462519598109"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x82c69ffc37d12dd65dadd25ab44e19e4714bb2a011afc8a64666adcd44ea444c",
            "transactionUrl": "https://arbiscan.io/tx/0x82c69ffc37d12dd65dadd25ab44e19e4714bb2a011afc8a64666adcd44ea444c",
            "name": "Reward",
            "data": {
                "0": "0x25Fa0e2B1CD178e9bA706721313CC7caB315F520",
                "1": "231454553959114479",
                "transcoder": "0x25Fa0e2B1CD178e9bA706721313CC7caB315F520",
                "amount": "231454553959114479"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xfa32b938e88031a15d04cb925d6e28759830bd11a18495e929b424feec91cb17",
            "transactionUrl": "https://arbiscan.io/tx/0xfa32b938e88031a15d04cb925d6e28759830bd11a18495e929b424feec91cb17",
            "name": "Reward",
            "data": {
                "0": "0x08f10D03A0CF7a9eADdc7EacD4cf135a07A0feff",
                "1": "30002376368865372656",
                "transcoder": "0x08f10D03A0CF7a9eADdc7EacD4cf135a07A0feff",
                "amount": "30002376368865372656"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x377eea16e0901ae34bafc3ee454ef24fbe70adfab7d087519c1a7179c49018c1",
            "transactionUrl": "https://arbiscan.io/tx/0x377eea16e0901ae34bafc3ee454ef24fbe70adfab7d087519c1a7179c49018c1",
            "name": "Reward",
            "data": {
                "0": "0xda43d85B8d419a9C51BBF0089C9bd5169c23F2f9",
                "1": "578650032735278269442",
                "transcoder": "0xda43d85B8d419a9C51BBF0089C9bd5169c23F2f9",
                "amount": "578650032735278269442"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x9c41afa9377f37320c5b317db0d7150f1ebc0486045ee933f8bff343e51d2b61",
            "transactionUrl": "https://arbiscan.io/tx/0x9c41afa9377f37320c5b317db0d7150f1ebc0486045ee933f8bff343e51d2b61",
            "name": "Reward",
            "data": {
                "0": "0x4bcC9256418B29C482596443FA5C99ae114b3351",
                "1": "12684348052280739972",
                "transcoder": "0x4bcC9256418B29C482596443FA5C99ae114b3351",
                "amount": "12684348052280739972"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xa850d69be14da9e7d09d56388cbb89cdbb28154f72d5fbc9a934b47a9e736657",
            "transactionUrl": "https://arbiscan.io/tx/0xa850d69be14da9e7d09d56388cbb89cdbb28154f72d5fbc9a934b47a9e736657",
            "name": "Reward",
            "data": {
                "0": "0x10742714F33f3d804E3FA489618b5c3Ca12a6dF7",
                "1": "10064715766145852067",
                "transcoder": "0x10742714F33f3d804E3FA489618b5c3Ca12a6dF7",
                "amount": "10064715766145852067"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x710bb73ad96d641250bb4b9021afbfd9253de55613dc98e25db5110988c48950",
            "transactionUrl": "https://arbiscan.io/tx/0x710bb73ad96d641250bb4b9021afbfd9253de55613dc98e25db5110988c48950",
            "name": "Reward",
            "data": {
                "0": "0x22Ae24C2D1f489906266609d14c4C0387909A38a",
                "1": "92427898604411897",
                "transcoder": "0x22Ae24C2D1f489906266609d14c4C0387909A38a",
                "amount": "92427898604411897"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x19eeb88bf8800a95dc01f4760e40811052f313a4123f1d792063b3be58d22f2a",
            "transactionUrl": "https://arbiscan.io/tx/0x19eeb88bf8800a95dc01f4760e40811052f313a4123f1d792063b3be58d22f2a",
            "name": "Reward",
            "data": {
                "0": "0xf4e8Ef0763BCB2B1aF693F5970a00050a6aC7E1B",
                "1": "150949335497223187028",
                "transcoder": "0xf4e8Ef0763BCB2B1aF693F5970a00050a6aC7E1B",
                "amount": "150949335497223187028"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x27ebaae916b045a2126e0c5a67bf7dfa85f55584cbf3be54cd825a5990db4d47",
            "transactionUrl": "https://arbiscan.io/tx/0x27ebaae916b045a2126e0c5a67bf7dfa85f55584cbf3be54cd825a5990db4d47",
            "name": "Reward",
            "data": {
                "0": "0x4a43B1D7e6227C8b0512e413F406555647ff7bdB",
                "1": "25447082806949111079",
                "transcoder": "0x4a43B1D7e6227C8b0512e413F406555647ff7bdB",
                "amount": "25447082806949111079"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x9684212a2a8860793bbd28d14a1513698f5fed860f4eb85ca48b7170576b18e5",
            "transactionUrl": "https://arbiscan.io/tx/0x9684212a2a8860793bbd28d14a1513698f5fed860f4eb85ca48b7170576b18e5",
            "name": "Reward",
            "data": {
                "0": "0x9D61ae5875E89036FBf6059f3116d01a22ACe3C8",
                "1": "2536565185008329848",
                "transcoder": "0x9D61ae5875E89036FBf6059f3116d01a22ACe3C8",
                "amount": "2536565185008329848"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xd1ba9999f80ce9ccb5bb870b28ebea9f57d28f15290de34c4fcd88d0ba673236",
            "transactionUrl": "https://arbiscan.io/tx/0xd1ba9999f80ce9ccb5bb870b28ebea9f57d28f15290de34c4fcd88d0ba673236",
            "name": "Reward",
            "data": {
                "0": "0x77543034d85CA10942685289E374a67e21A0F531",
                "1": "14063999621111709",
                "transcoder": "0x77543034d85CA10942685289E374a67e21A0F531",
                "amount": "14063999621111709"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x81f92a7f2b334a326c5a849dfa10b8d89e23515ac1eb9c02514970f69d39f806",
            "transactionUrl": "https://arbiscan.io/tx/0x81f92a7f2b334a326c5a849dfa10b8d89e23515ac1eb9c02514970f69d39f806",
            "name": "Reward",
            "data": {
                "0": "0x3bBE84023C11c4874F493d70B370D26390e3c580",
                "1": "42854802613618441993",
                "transcoder": "0x3bBE84023C11c4874F493d70B370D26390e3c580",
                "amount": "42854802613618441993"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x94be0277eb36f28672c565ab38c33ff43e7a9b05fed211ccfb1ecdefe5e4b59e",
            "transactionUrl": "https://arbiscan.io/tx/0x94be0277eb36f28672c565ab38c33ff43e7a9b05fed211ccfb1ecdefe5e4b59e",
            "name": "Reward",
            "data": {
                "0": "0x2CD168F9d4aaC1F9E396a0DaF4ea554C89Bc1F77",
                "1": "3209579159580823",
                "transcoder": "0x2CD168F9d4aaC1F9E396a0DaF4ea554C89Bc1F77",
                "amount": "3209579159580823"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x602349ad6a215d93debcf105972c177325975820c5ee5a5c05d29f71c169265f",
            "transactionUrl": "https://arbiscan.io/tx/0x602349ad6a215d93debcf105972c177325975820c5ee5a5c05d29f71c169265f",
            "name": "Reward",
            "data": {
                "0": "0x9D5611bf0DAdddb4441A709141d9229d7F6b3e47",
                "1": "87120645682129402734",
                "transcoder": "0x9D5611bf0DAdddb4441A709141d9229d7F6b3e47",
                "amount": "87120645682129402734"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xe4588bf7d1e263328a10a5dd5d78f0e1b701ef45c3bcd066fa8995a99cf3c266",
            "transactionUrl": "https://arbiscan.io/tx/0xe4588bf7d1e263328a10a5dd5d78f0e1b701ef45c3bcd066fa8995a99cf3c266",
            "name": "Reward",
            "data": {
                "0": "0xa408138c3C75C927B8614a24A39De02fFd71405f",
                "1": "12838316638323295",
                "transcoder": "0xa408138c3C75C927B8614a24A39De02fFd71405f",
                "amount": "12838316638323295"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xf25d6b0733f5478880b93a86046195917964333dab1c8c74a5342283e9534df3",
            "transactionUrl": "https://arbiscan.io/tx/0xf25d6b0733f5478880b93a86046195917964333dab1c8c74a5342283e9534df3",
            "name": "Reward",
            "data": {
                "0": "0x02b6AAc33a397aaadee5227C70c69bB97F2CC529",
                "1": "2667861486294841315",
                "transcoder": "0x02b6AAc33a397aaadee5227C70c69bB97F2CC529",
                "amount": "2667861486294841315"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x85eb4d46dfaf3422daeedec3bf8c5728651fff0cba8dc8f1a85c212c643f0315",
            "transactionUrl": "https://arbiscan.io/tx/0x85eb4d46dfaf3422daeedec3bf8c5728651fff0cba8dc8f1a85c212c643f0315",
            "name": "Reward",
            "data": {
                "0": "0xbdcBE92BEfbf36D63eC547BBa5842997d77DC841",
                "1": "117886525634803550857",
                "transcoder": "0xbdcBE92BEfbf36D63eC547BBa5842997d77DC841",
                "amount": "117886525634803550857"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7382545b7efde851a2f2f6218a19800960b653a7cb154e146e52650e43320ac9",
            "transactionUrl": "https://arbiscan.io/tx/0x7382545b7efde851a2f2f6218a19800960b653a7cb154e146e52650e43320ac9",
            "name": "Reward",
            "data": {
                "0": "0x5d11abD838073Df76E32c495F97Fd3239EabB9Fb",
                "1": "1583588114613713770",
                "transcoder": "0x5d11abD838073Df76E32c495F97Fd3239EabB9Fb",
                "amount": "1583588114613713770"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x50f189dbb6c22387c007b75af6285a0beeb8f7637938698b5a989c1b786fc02a",
            "transactionUrl": "https://arbiscan.io/tx/0x50f189dbb6c22387c007b75af6285a0beeb8f7637938698b5a989c1b786fc02a",
            "name": "Reward",
            "data": {
                "0": "0xBe8770603dAf200b1Fa136aD354BA854928e602B",
                "1": "20014348451484496155",
                "transcoder": "0xBe8770603dAf200b1Fa136aD354BA854928e602B",
                "amount": "20014348451484496155"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x037e423d43451bb4883afdf22284c62585c4aca3edb8e42ca3a888974398e502",
            "transactionUrl": "https://arbiscan.io/tx/0x037e423d43451bb4883afdf22284c62585c4aca3edb8e42ca3a888974398e502",
            "name": "Reward",
            "data": {
                "0": "0x0d5A6601942BF92E7B259BFC6b56009e6A1c0Ad2",
                "1": "297299383964724632",
                "transcoder": "0x0d5A6601942BF92E7B259BFC6b56009e6A1c0Ad2",
                "amount": "297299383964724632"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xaeb4ad6db54defdac40c47cfa2549e6f8c03ce8588092d2d3d9e6b3a4b24ac8e",
            "transactionUrl": "https://arbiscan.io/tx/0xaeb4ad6db54defdac40c47cfa2549e6f8c03ce8588092d2d3d9e6b3a4b24ac8e",
            "name": "Reward",
            "data": {
                "0": "0x5bE44e23041E93CDF9bCd5A0968524e104e38ae1",
                "1": "230496810977214694",
                "transcoder": "0x5bE44e23041E93CDF9bCd5A0968524e104e38ae1",
                "amount": "230496810977214694"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xa9abd10333a713c793f3c1b24a2c434ec34212cec5d305a67d1b322abec8ffae",
            "transactionUrl": "https://arbiscan.io/tx/0xa9abd10333a713c793f3c1b24a2c434ec34212cec5d305a67d1b322abec8ffae",
            "name": "Reward",
            "data": {
                "0": "0x4f4758F7167B18e1F5B3c1a7575E3eb584894dbc",
                "1": "251464695182499915397",
                "transcoder": "0x4f4758F7167B18e1F5B3c1a7575E3eb584894dbc",
                "amount": "251464695182499915397"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xae6efdb6b044494bdebe1d3f4f1425cc69ac6d0a324dec8b0e30efeaa8585675",
            "transactionUrl": "https://arbiscan.io/tx/0xae6efdb6b044494bdebe1d3f4f1425cc69ac6d0a324dec8b0e30efeaa8585675",
            "name": "Reward",
            "data": {
                "0": "0x942f0C28fb85ea0B50BfB76A3ecfA99861fA9b4B",
                "1": "337426215318231856273",
                "transcoder": "0x942f0C28fb85ea0B50BfB76A3ecfA99861fA9b4B",
                "amount": "337426215318231856273"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x2061941d6779449511d0ab96018ba8b7d140aba570f550c1a5e4d4348aa27875",
            "transactionUrl": "https://arbiscan.io/tx/0x2061941d6779449511d0ab96018ba8b7d140aba570f550c1a5e4d4348aa27875",
            "name": "Reward",
            "data": {
                "0": "0xE9E284277648fcdb09B8EfC1832c73c09b5Ecf59",
                "1": "53775484067283977845",
                "transcoder": "0xE9E284277648fcdb09B8EfC1832c73c09b5Ecf59",
                "amount": "53775484067283977845"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x25fb76d57cf883236f7565a4aa5b359249fd8118e836b5d70afe5c677655bd0c",
            "transactionUrl": "https://arbiscan.io/tx/0x25fb76d57cf883236f7565a4aa5b359249fd8118e836b5d70afe5c677655bd0c",
            "name": "Reward",
            "data": {
                "0": "0x3E2B450c0c499D8301146367680E067CD009DB93",
                "1": "47363149666868365941",
                "transcoder": "0x3E2B450c0c499D8301146367680E067CD009DB93",
                "amount": "47363149666868365941"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x8d3effa68cff187fb4118a2aa4324739e300cc73762eaa9150e7137e4a6736fa",
            "transactionUrl": "https://arbiscan.io/tx/0x8d3effa68cff187fb4118a2aa4324739e300cc73762eaa9150e7137e4a6736fa",
            "name": "Reward",
            "data": {
                "0": "0x10b21af759129F32C6064ADfb85d3eA2a8C0209c",
                "1": "61429372619902343142",
                "transcoder": "0x10b21af759129F32C6064ADfb85d3eA2a8C0209c",
                "amount": "61429372619902343142"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x9b6e92603abd05d060061b11d6c7cbcc1479e287644373f98ada0b0891d685d4",
            "transactionUrl": "https://arbiscan.io/tx/0x9b6e92603abd05d060061b11d6c7cbcc1479e287644373f98ada0b0891d685d4",
            "name": "Reward",
            "data": {
                "0": "0x980998E39D29Dc5A92e7403fC9cD47e68b63Ad5f",
                "1": "15859876028344376940",
                "transcoder": "0x980998E39D29Dc5A92e7403fC9cD47e68b63Ad5f",
                "amount": "15859876028344376940"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xe255ca453b0221dfe8d60045f78419bdcaea458488fb8ba14328cde91bbc1141",
            "transactionUrl": "https://arbiscan.io/tx/0xe255ca453b0221dfe8d60045f78419bdcaea458488fb8ba14328cde91bbc1141",
            "name": "Reward",
            "data": {
                "0": "0xBAc7744ADA4AB1957CBaAFEF698B3c068bEB4fe0",
                "1": "487958647575774500",
                "transcoder": "0xBAc7744ADA4AB1957CBaAFEF698B3c068bEB4fe0",
                "amount": "487958647575774500"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x451e92481b95eadbc14b8a1a455e4f044f99e44a2cf006f7cc605fa3ed8b65e3",
            "transactionUrl": "https://arbiscan.io/tx/0x451e92481b95eadbc14b8a1a455e4f044f99e44a2cf006f7cc605fa3ed8b65e3",
            "name": "Reward",
            "data": {
                "0": "0x2e3a21ae7cDEb48F57fcaD1cE16b258d5502aC05",
                "1": "32302812302026743842",
                "transcoder": "0x2e3a21ae7cDEb48F57fcaD1cE16b258d5502aC05",
                "amount": "32302812302026743842"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xd7e48f4aab56bcd84db4cae934b0628ad52c27a964b3c5b12a454704b14a18c5",
            "transactionUrl": "https://arbiscan.io/tx/0xd7e48f4aab56bcd84db4cae934b0628ad52c27a964b3c5b12a454704b14a18c5",
            "name": "Reward",
            "data": {
                "0": "0x847791cBF03be716A7fe9Dc8c9Affe17Bd49Ae5e",
                "1": "33578012877319809",
                "transcoder": "0x847791cBF03be716A7fe9Dc8c9Affe17Bd49Ae5e",
                "amount": "33578012877319809"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x4abdd7731a58fdc12d4fe3e660dc5e092c2fe2d5c2b2f7c06882695ae38e723a",
            "transactionUrl": "https://arbiscan.io/tx/0x4abdd7731a58fdc12d4fe3e660dc5e092c2fe2d5c2b2f7c06882695ae38e723a",
            "name": "Reward",
            "data": {
                "0": "0x00803B76Dc924cEabF4380A6F9Edc2ddD3C90F38",
                "1": "162371640538509817",
                "transcoder": "0x00803B76Dc924cEabF4380A6F9Edc2ddD3C90F38",
                "amount": "162371640538509817"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x1c99f466dc5df972f73a0aeb3431efd9bca5ab572d61f5d62f8448f0e12b5b3a",
            "transactionUrl": "https://arbiscan.io/tx/0x1c99f466dc5df972f73a0aeb3431efd9bca5ab572d61f5d62f8448f0e12b5b3a",
            "name": "Reward",
            "data": {
                "0": "0x0fC80AFB7876f579F1fb1c4d1C37Cf1339038658",
                "1": "46461936324305000",
                "transcoder": "0x0fC80AFB7876f579F1fb1c4d1C37Cf1339038658",
                "amount": "46461936324305000"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x7843a377f2ea475c45ca8809ad92527d04daa91c9b7073473f1ac39aec183757",
            "transactionUrl": "https://arbiscan.io/tx/0x7843a377f2ea475c45ca8809ad92527d04daa91c9b7073473f1ac39aec183757",
            "name": "Reward",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "411600684259552582833",
                "transcoder": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "amount": "411600684259552582833"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x807fbb99a06dd8348d44e7a223519fb43b15ba716d49fc65abfd673d7f55d3f8",
            "transactionUrl": "https://arbiscan.io/tx/0x807fbb99a06dd8348d44e7a223519fb43b15ba716d49fc65abfd673d7f55d3f8",
            "name": "Reward",
            "data": {
                "0": "0x1a196B031ea1A74a53eCBE6148772648E02f9d51",
                "1": "20773901345492935",
                "transcoder": "0x1a196B031ea1A74a53eCBE6148772648E02f9d51",
                "amount": "20773901345492935"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x70c6e0dccd65d2aa6c0a46f4094f9ea83e96b84a073ad0f15f63e7d1ec132823",
            "transactionUrl": "https://arbiscan.io/tx/0x70c6e0dccd65d2aa6c0a46f4094f9ea83e96b84a073ad0f15f63e7d1ec132823",
            "name": "Reward",
            "data": {
                "0": "0x3b28a7D785356Dc67C7970666747e042305bfB79",
                "1": "30591889977629020687",
                "transcoder": "0x3b28a7D785356Dc67C7970666747e042305bfB79",
                "amount": "30591889977629020687"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x5b8845d33846653c7af715404da682113f1efb183356676ca0520320368bab8a",
            "transactionUrl": "https://arbiscan.io/tx/0x5b8845d33846653c7af715404da682113f1efb183356676ca0520320368bab8a",
            "name": "Reward",
            "data": {
                "0": "0x41239FB65360981316fcB4a8548320D305F9496D",
                "1": "31269168188811401",
                "transcoder": "0x41239FB65360981316fcB4a8548320D305F9496D",
                "amount": "31269168188811401"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xf4fdeba28c1776ea889332a67736307c370770140f79542fd0cbd86c559b0368",
            "transactionUrl": "https://arbiscan.io/tx/0xf4fdeba28c1776ea889332a67736307c370770140f79542fd0cbd86c559b0368",
            "name": "Reward",
            "data": {
                "0": "0x11b04d9A305abE978aEADdc67d9d09aAa4996090",
                "1": "41411096282021841325",
                "transcoder": "0x11b04d9A305abE978aEADdc67d9d09aAa4996090",
                "amount": "41411096282021841325"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x982b7f3600dbd7949bc163acfd76f6122bdc18b9599df478d54b33ab65392392",
            "transactionUrl": "https://arbiscan.io/tx/0x982b7f3600dbd7949bc163acfd76f6122bdc18b9599df478d54b33ab65392392",
            "name": "Reward",
            "data": {
                "0": "0x6C06d3246FbB77C4Ad75480E03d2a0A8eaF68121",
                "1": "130549489794672945",
                "transcoder": "0x6C06d3246FbB77C4Ad75480E03d2a0A8eaF68121",
                "amount": "130549489794672945"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x08ae5bdae5662aed871b27d24f8d098c90591cda8c5959be24818dfd57e5d6ef",
            "transactionUrl": "https://arbiscan.io/tx/0x08ae5bdae5662aed871b27d24f8d098c90591cda8c5959be24818dfd57e5d6ef",
            "name": "Reward",
            "data": {
                "0": "0xcf5654ABfAEfc001a84aeb18Fe4C13bFd0F8a77B",
                "1": "2104429271234714190",
                "transcoder": "0xcf5654ABfAEfc001a84aeb18Fe4C13bFd0F8a77B",
                "amount": "2104429271234714190"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xe9dba4776f01369d07885f9e41c91682c2c0da05fe6c0403191fef68cb0fd415",
            "transactionUrl": "https://arbiscan.io/tx/0xe9dba4776f01369d07885f9e41c91682c2c0da05fe6c0403191fef68cb0fd415",
            "name": "Reward",
            "data": {
                "0": "0xDAC817294c0c87ca4fA1895eF4b972EAde99f2fd",
                "1": "163705297640805266805",
                "transcoder": "0xDAC817294c0c87ca4fA1895eF4b972EAde99f2fd",
                "amount": "163705297640805266805"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x9a1abb83dc9bcdee784a86c7e36e034d1d4a898abccff229a40cef8978f47db2",
            "transactionUrl": "https://arbiscan.io/tx/0x9a1abb83dc9bcdee784a86c7e36e034d1d4a898abccff229a40cef8978f47db2",
            "name": "Reward",
            "data": {
                "0": "0x21d1130DC36958dB75fbB0e5a9E3e5F5680238FF",
                "1": "129658543684909588205",
                "transcoder": "0x21d1130DC36958dB75fbB0e5a9E3e5F5680238FF",
                "amount": "129658543684909588205"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xbb03e4c95ab7b039aab418aa165911179bebd1da1b2747ee7dbbb254771c1801",
            "transactionUrl": "https://arbiscan.io/tx/0xbb03e4c95ab7b039aab418aa165911179bebd1da1b2747ee7dbbb254771c1801",
            "name": "Reward",
            "data": {
                "0": "0xd18a02647d99dC9F79AfbE0f58f8353178e6141F",
                "1": "96616182775323728971",
                "transcoder": "0xd18a02647d99dC9F79AfbE0f58f8353178e6141F",
                "amount": "96616182775323728971"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x614da94204aefcf7ef622bcc902c3cfda6816b0f95c31fd80c38174050ec02f1",
            "transactionUrl": "https://arbiscan.io/tx/0x614da94204aefcf7ef622bcc902c3cfda6816b0f95c31fd80c38174050ec02f1",
            "name": "Reward",
            "data": {
                "0": "0xd84781e1a9b74D71EA76cDa8bb9F30893BFd00D1",
                "1": "194316199956795214754",
                "transcoder": "0xd84781e1a9b74D71EA76cDa8bb9F30893BFd00D1",
                "amount": "194316199956795214754"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xcc30e07cb40252c01e255cfa0f1c9f7ecdc221b480ecdd846abe3072f7afd63a",
            "transactionUrl": "https://arbiscan.io/tx/0xcc30e07cb40252c01e255cfa0f1c9f7ecdc221b480ecdd846abe3072f7afd63a",
            "name": "Reward",
            "data": {
                "0": "0xa20416801aC2eACf2372e825B4a90ef52490c2Bb",
                "1": "108053743294107763161",
                "transcoder": "0xa20416801aC2eACf2372e825B4a90ef52490c2Bb",
                "amount": "108053743294107763161"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "transactionUrl": "https://arbiscan.io/tx/0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "name": "Unbond",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "2": "162",
                "3": "33299456167077754286",
                "4": "2491",
                "delegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "delegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "unbondingLockId": "162",
                "amount": "33299456167077754286",
                "withdrawRound": "2491"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "transactionUrl": "https://arbiscan.io/tx/0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "2": "258922253380473511423",
                "3": "0",
                "4": "2484",
                "5": "2484",
                "delegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "delegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "rewards": "258922253380473511423",
                "fees": "0",
                "startRound": "2484",
                "endRound": "2484"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "transactionUrl": "https://arbiscan.io/tx/0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "name": "TransferBond",
            "data": {
                "0": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "1": "0x3A5Db3B7C8357b13aDF40C05A228d39530F479e5",
                "2": "162",
                "3": "0",
                "4": "33299456167077754286",
                "oldDelegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "newDelegator": "0x3A5Db3B7C8357b13aDF40C05A228d39530F479e5",
                "oldUnbondingLockId": "162",
                "newUnbondingLockId": "0",
                "amount": "33299456167077754286"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "transactionUrl": "https://arbiscan.io/tx/0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x0000000000000000000000000000000000000000",
                "1": "0x3A5Db3B7C8357b13aDF40C05A228d39530F479e5",
                "2": "0",
                "3": "0",
                "4": "1",
                "5": "2484",
                "delegate": "0x0000000000000000000000000000000000000000",
                "delegator": "0x3A5Db3B7C8357b13aDF40C05A228d39530F479e5",
                "rewards": "0",
                "fees": "0",
                "startRound": "1",
                "endRound": "2484"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "transactionUrl": "https://arbiscan.io/tx/0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "name": "Rebond",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0x3A5Db3B7C8357b13aDF40C05A228d39530F479e5",
                "2": "0",
                "3": "33299456167077754286",
                "delegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "delegator": "0x3A5Db3B7C8357b13aDF40C05A228d39530F479e5",
                "unbondingLockId": "0",
                "amount": "33299456167077754286"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "transactionUrl": "https://arbiscan.io/tx/0xdca600a524b5964476c82bc4f94b16a8185b7b8359c41c729bbc0a75b57dd0b4",
            "name": "WithdrawFees",
            "data": {
                "0": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "1": "0x3A5Db3B7C8357b13aDF40C05A228d39530F479e5",
                "2": "17470296356217",
                "delegator": "0xDFc452Da1fA53f5DCD1EBc63A3E5f6C5F9139F76",
                "recipient": "0x3A5Db3B7C8357b13aDF40C05A228d39530F479e5",
                "amount": "17470296356217"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x6781520b4fb9c63c511116b27022be436c1863ae2b049d777551235e2e569ff1",
            "transactionUrl": "https://arbiscan.io/tx/0x6781520b4fb9c63c511116b27022be436c1863ae2b049d777551235e2e569ff1",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0xb44B373Fc1dE6E4a869526F3c2317d90eD26Fb3A",
                "2": "140886816512772566",
                "3": "3766512164549",
                "4": "2482",
                "5": "2484",
                "delegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "delegator": "0xb44B373Fc1dE6E4a869526F3c2317d90eD26Fb3A",
                "rewards": "140886816512772566",
                "fees": "3766512164549",
                "startRound": "2482",
                "endRound": "2484"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x6781520b4fb9c63c511116b27022be436c1863ae2b049d777551235e2e569ff1",
            "transactionUrl": "https://arbiscan.io/tx/0x6781520b4fb9c63c511116b27022be436c1863ae2b049d777551235e2e569ff1",
            "name": "Unbond",
            "data": {
                "0": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "1": "0xb44B373Fc1dE6E4a869526F3c2317d90eD26Fb3A",
                "2": "1",
                "3": "106805817785123135939",
                "4": "2491",
                "delegate": "0x525419FF5707190389bfb5C87c375D710F5fCb0E",
                "delegator": "0xb44B373Fc1dE6E4a869526F3c2317d90eD26Fb3A",
                "unbondingLockId": "1",
                "amount": "106805817785123135939",
                "withdrawRound": "2491"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xac243a2e93ee0d397361dbb28b006ea0bd153ee332a630419ba4a807cfdf0c79",
            "transactionUrl": "https://arbiscan.io/tx/0xac243a2e93ee0d397361dbb28b006ea0bd153ee332a630419ba4a807cfdf0c79",
            "name": "Reward",
            "data": {
                "0": "0xf8fb0Aef25b850dC8d8aeeAd92Eb64a3010795a0",
                "1": "23681335397688708",
                "transcoder": "0xf8fb0Aef25b850dC8d8aeeAd92Eb64a3010795a0",
                "amount": "23681335397688708"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "transactionUrl": "https://arbiscan.io/tx/0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x10742714F33f3d804E3FA489618b5c3Ca12a6dF7",
                "1": "0x3DBEa5487Fe5C187Ad9479240151cB99F839d4Bb",
                "2": "803214100124955498",
                "3": "108451983470600",
                "4": "1",
                "5": "2484",
                "delegate": "0x10742714F33f3d804E3FA489618b5c3Ca12a6dF7",
                "delegator": "0x3DBEa5487Fe5C187Ad9479240151cB99F839d4Bb",
                "rewards": "803214100124955498",
                "fees": "108451983470600",
                "startRound": "1",
                "endRound": "2484"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "transactionUrl": "https://arbiscan.io/tx/0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "name": "Unbond",
            "data": {
                "0": "0x10742714F33f3d804E3FA489618b5c3Ca12a6dF7",
                "1": "0x3DBEa5487Fe5C187Ad9479240151cB99F839d4Bb",
                "2": "0",
                "3": "82697497904782570772",
                "4": "2491",
                "delegate": "0x10742714F33f3d804E3FA489618b5c3Ca12a6dF7",
                "delegator": "0x3DBEa5487Fe5C187Ad9479240151cB99F839d4Bb",
                "unbondingLockId": "0",
                "amount": "82697497904782570772",
                "withdrawRound": "2491"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "transactionUrl": "https://arbiscan.io/tx/0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "name": "Rebond",
            "data": {
                "0": "0x10742714F33f3d804E3FA489618b5c3Ca12a6dF7",
                "1": "0xca4efCB2858573156dcBb338B79384929c6e27aD",
                "2": "0",
                "3": "82697497904782570772",
                "delegate": "0x10742714F33f3d804E3FA489618b5c3Ca12a6dF7",
                "delegator": "0xca4efCB2858573156dcBb338B79384929c6e27aD",
                "unbondingLockId": "0",
                "amount": "82697497904782570772"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "transactionUrl": "https://arbiscan.io/tx/0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x0000000000000000000000000000000000000000",
                "1": "0xca4efCB2858573156dcBb338B79384929c6e27aD",
                "2": "0",
                "3": "0",
                "4": "1",
                "5": "2484",
                "delegate": "0x0000000000000000000000000000000000000000",
                "delegator": "0xca4efCB2858573156dcBb338B79384929c6e27aD",
                "rewards": "0",
                "fees": "0",
                "startRound": "1",
                "endRound": "2484"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "transactionUrl": "https://arbiscan.io/tx/0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "name": "TransferBond",
            "data": {
                "0": "0x3DBEa5487Fe5C187Ad9479240151cB99F839d4Bb",
                "1": "0xca4efCB2858573156dcBb338B79384929c6e27aD",
                "2": "0",
                "3": "0",
                "4": "82697497904782570772",
                "oldDelegator": "0x3DBEa5487Fe5C187Ad9479240151cB99F839d4Bb",
                "newDelegator": "0xca4efCB2858573156dcBb338B79384929c6e27aD",
                "oldUnbondingLockId": "0",
                "newUnbondingLockId": "0",
                "amount": "82697497904782570772"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "transactionUrl": "https://arbiscan.io/tx/0xb8c73043cd652c75fad70674af8b830ff34ce1c535f198f17b89560f488af49d",
            "name": "WithdrawFees",
            "data": {
                "0": "0x3DBEa5487Fe5C187Ad9479240151cB99F839d4Bb",
                "1": "0xca4efCB2858573156dcBb338B79384929c6e27aD",
                "2": "108451983470599",
                "delegator": "0x3DBEa5487Fe5C187Ad9479240151cB99F839d4Bb",
                "recipient": "0xca4efCB2858573156dcBb338B79384929c6e27aD",
                "amount": "108451983470599"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x8f883a551bd7ef76560bb620baf09f82aa861f4e296fc08808c0ead91a2bc5eb",
            "transactionUrl": "https://arbiscan.io/tx/0x8f883a551bd7ef76560bb620baf09f82aa861f4e296fc08808c0ead91a2bc5eb",
            "name": "EarningsClaimed",
            "data": {
                "0": "0xd0AA1b9d0cd06caFA6AF5C1aF272be88c38AA831",
                "1": "0x12336b564A71Cc4C1319bf35E87Ea45681E4D94a",
                "2": "84687049648477846592",
                "3": "0",
                "4": "2481",
                "5": "2484",
                "delegate": "0xd0AA1b9d0cd06caFA6AF5C1aF272be88c38AA831",
                "delegator": "0x12336b564A71Cc4C1319bf35E87Ea45681E4D94a",
                "rewards": "84687049648477846592",
                "fees": "0",
                "startRound": "2481",
                "endRound": "2484"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x8f883a551bd7ef76560bb620baf09f82aa861f4e296fc08808c0ead91a2bc5eb",
            "transactionUrl": "https://arbiscan.io/tx/0x8f883a551bd7ef76560bb620baf09f82aa861f4e296fc08808c0ead91a2bc5eb",
            "name": "Unbond",
            "data": {
                "0": "0xd0AA1b9d0cd06caFA6AF5C1aF272be88c38AA831",
                "1": "0x12336b564A71Cc4C1319bf35E87Ea45681E4D94a",
                "2": "1",
                "3": "25000000000000000000000",
                "4": "2491",
                "delegate": "0xd0AA1b9d0cd06caFA6AF5C1aF272be88c38AA831",
                "delegator": "0x12336b564A71Cc4C1319bf35E87Ea45681E4D94a",
                "unbondingLockId": "1",
                "amount": "25000000000000000000000",
                "withdrawRound": "2491"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x72910b3058e00efeb1217f28ede7c099a7f42b9d2b9cd351e56b45dea101d5b7",
            "transactionUrl": "https://arbiscan.io/tx/0x72910b3058e00efeb1217f28ede7c099a7f42b9d2b9cd351e56b45dea101d5b7",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x0000000000000000000000000000000000000000",
                "1": "0x86c5A8231712CC8aaa23409B5ad315f304C09531",
                "2": "0",
                "3": "0",
                "4": "1",
                "5": "2484",
                "delegate": "0x0000000000000000000000000000000000000000",
                "delegator": "0x86c5A8231712CC8aaa23409B5ad315f304C09531",
                "rewards": "0",
                "fees": "0",
                "startRound": "1",
                "endRound": "2484"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x72910b3058e00efeb1217f28ede7c099a7f42b9d2b9cd351e56b45dea101d5b7",
            "transactionUrl": "https://arbiscan.io/tx/0x72910b3058e00efeb1217f28ede7c099a7f42b9d2b9cd351e56b45dea101d5b7",
            "name": "TranscoderActivated",
            "data": {
                "0": "0x86c5A8231712CC8aaa23409B5ad315f304C09531",
                "1": "2485",
                "transcoder": "0x86c5A8231712CC8aaa23409B5ad315f304C09531",
                "activationRound": "2485"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x72910b3058e00efeb1217f28ede7c099a7f42b9d2b9cd351e56b45dea101d5b7",
            "transactionUrl": "https://arbiscan.io/tx/0x72910b3058e00efeb1217f28ede7c099a7f42b9d2b9cd351e56b45dea101d5b7",
            "name": "Bond",
            "data": {
                "0": "0x86c5A8231712CC8aaa23409B5ad315f304C09531",
                "1": "0x0000000000000000000000000000000000000000",
                "2": "0x86c5A8231712CC8aaa23409B5ad315f304C09531",
                "3": "13240613739074194350",
                "4": "13240613739074194350",
                "newDelegate": "0x86c5A8231712CC8aaa23409B5ad315f304C09531",
                "oldDelegate": "0x0000000000000000000000000000000000000000",
                "delegator": "0x86c5A8231712CC8aaa23409B5ad315f304C09531",
                "additionalAmount": "13240613739074194350",
                "bondedAmount": "13240613739074194350"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x354f7c0bc0305a5f3a43334476fc7786999cfccb79b219f716f4cabfaf44ee17",
            "transactionUrl": "https://arbiscan.io/tx/0x354f7c0bc0305a5f3a43334476fc7786999cfccb79b219f716f4cabfaf44ee17",
            "name": "TranscoderUpdate",
            "data": {
                "0": "0x86c5A8231712CC8aaa23409B5ad315f304C09531",
                "1": "950000",
                "2": "50000",
                "transcoder": "0x86c5A8231712CC8aaa23409B5ad315f304C09531",
                "rewardCut": "950000",
                "feeShare": "50000"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x8bec6edb47f5085c61abf28e0ff9a70280929fc7d9cc95b615df485881361d8d",
            "transactionUrl": "https://arbiscan.io/tx/0x8bec6edb47f5085c61abf28e0ff9a70280929fc7d9cc95b615df485881361d8d",
            "name": "EarningsClaimed",
            "data": {
                "0": "0x08f10D03A0CF7a9eADdc7EacD4cf135a07A0feff",
                "1": "0x5Ec2be1aDC70Bc338471277c2dCc183b0b2C91be",
                "2": "118964187072793932562",
                "3": "0",
                "4": "2481",
                "5": "2484",
                "delegate": "0x08f10D03A0CF7a9eADdc7EacD4cf135a07A0feff",
                "delegator": "0x5Ec2be1aDC70Bc338471277c2dCc183b0b2C91be",
                "rewards": "118964187072793932562",
                "fees": "0",
                "startRound": "2481",
                "endRound": "2484"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x8bec6edb47f5085c61abf28e0ff9a70280929fc7d9cc95b615df485881361d8d",
            "transactionUrl": "https://arbiscan.io/tx/0x8bec6edb47f5085c61abf28e0ff9a70280929fc7d9cc95b615df485881361d8d",
            "name": "Unbond",
            "data": {
                "0": "0x08f10D03A0CF7a9eADdc7EacD4cf135a07A0feff",
                "1": "0x5Ec2be1aDC70Bc338471277c2dCc183b0b2C91be",
                "2": "1",
                "3": "10000000000000000000000",
                "4": "2491",
                "delegate": "0x08f10D03A0CF7a9eADdc7EacD4cf135a07A0feff",
                "delegator": "0x5Ec2be1aDC70Bc338471277c2dCc183b0b2C91be",
                "unbondingLockId": "1",
                "amount": "10000000000000000000000",
                "withdrawRound": "2491"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x80b1d628bd772d554adcb0af0ecbf3cd9a4e9173f2a256959f802bfe006d01dc",
            "transactionUrl": "https://arbiscan.io/tx/0x80b1d628bd772d554adcb0af0ecbf3cd9a4e9173f2a256959f802bfe006d01dc",
            "name": "EarningsClaimed",
            "data": {
                "0": "0xbdcBE92BEfbf36D63eC547BBa5842997d77DC841",
                "1": "0xdc6336285262C1eb5669b403996369da30902ECD",
                "2": "109031352391699102578",
                "3": "1447143266748396",
                "4": "2481",
                "5": "2484",
                "delegate": "0xbdcBE92BEfbf36D63eC547BBa5842997d77DC841",
                "delegator": "0xdc6336285262C1eb5669b403996369da30902ECD",
                "rewards": "109031352391699102578",
                "fees": "1447143266748396",
                "startRound": "2481",
                "endRound": "2484"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x80b1d628bd772d554adcb0af0ecbf3cd9a4e9173f2a256959f802bfe006d01dc",
            "transactionUrl": "https://arbiscan.io/tx/0x80b1d628bd772d554adcb0af0ecbf3cd9a4e9173f2a256959f802bfe006d01dc",
            "name": "Unbond",
            "data": {
                "0": "0xbdcBE92BEfbf36D63eC547BBa5842997d77DC841",
                "1": "0xdc6336285262C1eb5669b403996369da30902ECD",
                "2": "1",
                "3": "20000000000000000000000",
                "4": "2491",
                "delegate": "0xbdcBE92BEfbf36D63eC547BBa5842997d77DC841",
                "delegator": "0xdc6336285262C1eb5669b403996369da30902ECD",
                "unbondingLockId": "1",
                "amount": "20000000000000000000000",
                "withdrawRound": "2491"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x848e8864ca87fdab5493d199f57e7cb8a04f40d8676e791374670d92986f545f",
            "transactionUrl": "https://arbiscan.io/tx/0x848e8864ca87fdab5493d199f57e7cb8a04f40d8676e791374670d92986f545f",
            "name": "EarningsClaimed",
            "data": {
                "0": "0xE9E284277648fcdb09B8EfC1832c73c09b5Ecf59",
                "1": "0xf289b6902ABaf9ECfB856d431085d82e268D6928",
                "2": "30424132157063135068",
                "3": "0",
                "4": "2478",
                "5": "2484",
                "delegate": "0xE9E284277648fcdb09B8EfC1832c73c09b5Ecf59",
                "delegator": "0xf289b6902ABaf9ECfB856d431085d82e268D6928",
                "rewards": "30424132157063135068",
                "fees": "0",
                "startRound": "2478",
                "endRound": "2484"
            }
        },
        {
            "address": "0x35Bcf3c30594191d53231E4FF333E8A770453e40",
            "transactionHash": "0x848e8864ca87fdab5493d199f57e7cb8a04f40d8676e791374670d92986f545f",
            "transactionUrl": "https://arbiscan.io/tx/0x848e8864ca87fdab5493d199f57e7cb8a04f40d8676e791374670d92986f545f",
            "name": "Unbond",
            "data": {
                "0": "0xE9E284277648fcdb09B8EfC1832c73c09b5Ecf59",
                "1": "0xf289b6902ABaf9ECfB856d431085d82e268D6928",
                "2": "2",
                "3": "30500000000000000000",
                "4": "2491",
                "delegate": "0xE9E284277648fcdb09B8EfC1832c73c09b5Ecf59",
                "delegator": "0xf289b6902ABaf9ECfB856d431085d82e268D6928",
                "unbondingLockId": "2",
                "amount": "30500000000000000000",
                "withdrawRound": "2491"
            }
        }
    ],
    "thisOrchestrator": {
        "activationRound": "2467",
        "deactivationRound": "57896044618658097711785492504343953926634992332820282019728792003956564819967",
        "active": true,
        "lastRewardRound": {
            "id": "2484",
            "length": "5760",
            "startBlock": "14307840",
            "endBlock": "14313600",
            "mintableTokens": "5700.85108273680982778",
            "volumeETH": "0.19133590136",
            "volumeUSD": "563.8241715440662715173930845397751",
            "totalActiveStake": "12416997.051001114939027573",
            "totalSupply": "25009367.087110526189543791",
            "participationRate": "0.4964938539928369265738321485676669",
            "movedStake": "0",
            "newStake": "0"
        },
        "rewardCut": "40000",
        "feeShare": "50000",
        "pricePerSegment": "0",
        "pendingPricePerSegment": "0",
        "pendingFeeShare": "0",
        "pendingRewardCut": "0",
        "totalStake": "73.181232279909293978",
        "totalVolumeETH": "0.06585224184",
        "totalVolumeUSD": "184.3909644638700750643427692469367",
        "serviceURI": "https://livepeertothemoon.nframe.nl:8935",
        "delegators": [
            {
                "id": "0x847791cbf03be716a7fe9dc8c9affe17bd49ae5e",
                "bondedAmount": "72.499263279862353672",
                "startRound": "2467"
            }
        ],
        "delegator": {
            "id": "0x847791cbf03be716a7fe9dc8c9affe17bd49ae5e",
            "bondedAmount": "72.499263279862353672",
            "startRound": "2467"
        }
    },
    "blockchains": {
        "timestamp": 1646266236818,
        "l1block": 14310707,
        "l2block": 7318217,
        "blockchainTime": 1646266236818,
        "l1GasFeeInGwei": 48.139619399,
        "l2GasFeeInGwei": 0.717492928,
        "redeemRewardCostL1": 0.05072409114567411,
        "redeemRewardCostL2": 0.000756012970825536,
        "claimTicketCostL1": 0.06417218266250116,
        "claimTicketCostL2": 0.0009564489252199039,
        "withdrawFeeCostL1": 0.033164009619023285,
        "withdrawFeeCostL2": 0.000494290205507264
    }
}
```