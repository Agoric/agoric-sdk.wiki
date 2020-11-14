```
// kernel objects introduced by benchmark round

// v9 = zcf, 6 objects
// v3 = zoe, 11 objects
// v4 = bootstrap, 6 objects (all payments)

ko104 (v9) exchangeOfferHandler-aliceAddOffer-br1
ko105 (v9) emptyCustomProperties#5
ko106 (v3) aliceBuyOrderInvitation-br1
ko107 (v4) aliceMoolaPayment-br1
ko108 (v3) aliceBuyOrderSeatAdmin-br1
ko109 (v3) aliceBuyOrderSeatNotifier-br1
ko110 (v3) aliceBuyOrderSeatHandle-br1
ko111 (v3) aliceBuyOrderSeat-br1
ko112 (v9) aliceBuyOrderSeatExitObj-br1
ko113 (v9) exchangeOfferHandler-aliceToBob-br1
ko114 (v9) emptyCustomProperties#6
ko115 (v3) aliceToBobInvitation-br1
ko116 (v3) aliceToBobInvitationPayment-br1
ko117 (v4) bobSimoleanPayment-br1
ko118 (v3) bobSellOrderSeatAdmin-br1
ko119 (v3) bobSellOrderSeatNotifier-br1
ko120 (v3) bobSellOrderSeatHandle-br1
ko121 (v3) bobSellOrderSeat-br1
ko122 (v9) bobSellOrderSeatExitObj-br1
ko123 (v4) zoeSimoleanPayment-bob-br1
ko124 (v4) zoeMoolaPayment-bob-br1
ko125 (v4) zoeMoolaPayment-alice-br1
ko126 (v4) zoeSimoleanPayment-alice-br1

// 11 promises were introduced and resolved, but not retired:

// runBenchmarkRound-1/rp -- held by controller
kp160: fulfilled to "round 1 (alice->bob) complete"

// zcfAddSeatObj.addSeat-aliceBuyOrder-br1/rp -- promises in data
kp170: fulfilled to { offerResultP: @kp171, exitObj: @ko112 }

// aliceBuyOrderOfferResult-br1/p -- held by @kp170
kp171: fulfilled to "Order Added"

// aliceSeat.getPayouts-br1/rp -- promises in data
kp172: fulfilled to { Asset: @kp190, Price: @kp191 }

// zcfAddSeatObj.addSeat-bobSellOrder-br1/rp -- promises in data
kp182: fulfilled to { offerResultP: @kp183, exitObj: @ko122 }

// bobSellOrderOfferResult-br1/p -- held by @kp182
kp183: fulfilled to "Order Added"

// bobSellOrderSeat.getPayouts-br1/rp -- promises in data
kp187: fulfilled to { Price: @kp188, Asset: @kp189 }

// zoeSimoleanPurse.withdraw-bob-br1/rp -- held by @kp187
kp188: fulfilled to @ko123

// zoeMoolaPurse.withdraw-bob-br1/rp -- held by @kp187
kp189: fulfilled to @ko124

// zoeMoolaPurse.withdraw-alice-br1/rp -- held by @kp192
kp190: fulfilled to @ko125

// zoeSimoleanPurse.withdraw-alice-br1/rp -- held by @kp192
kp191: fulfilled to @ko126

// An additional 29 promises where introduced, resolved, and retired.

----------------------------------------------------------------------

// other objects still extant

// bootstrap/rp -- held by controller
kp40: fulfilled to undefined

// zcfAdmin.done/rp -- still pending
kp55: unresolved (decider v5, subscriber v3)

// primer trade #1, parallels benchmark round
ko58-ko80 kp91 kp92 kp93 kp103 kp104 kp108 kp109 kp110 kp111 kp112

// primer trade #2, parallels benchmark round
ko81-ko103 kp130 kp131 kp132 kp142 kp143 kp147 kp148 kp149 kp150 kp151
```
