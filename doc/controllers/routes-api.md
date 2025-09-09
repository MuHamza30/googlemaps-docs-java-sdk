# Routes API

```java
RoutesAPIController routesAPIController = client.getRoutesAPIController();
```

## Class Name

`RoutesAPIController`

## Methods

* [Getaroute](../../doc/controllers/routes-api.md#getaroute)
* [Getaroutematrix](../../doc/controllers/routes-api.md#getaroutematrix)


# Getaroute

A route is a navigable path between a start location, or origin, and an end location, or destination. You can choose to get a route for different modes of transportation, such as walking, biking, or different types of vehicles. You can also request route details such as distance, estimated time to navigate the route, expected tolls, and step-by-step instructions to navigate the route.

You can use a route to help you determine the most efficient routes for dispatch scheduling, such as:

- How best to assign a set of workers to pick up a series of packages

- The best warehouse from which to ship packages to their final destination

The Routes API provides several options to customize the types of routes and information provided in a route response. These guide topics can help you get started:

| Topic | Description |
| --- | --- |
| [<b>Get a route</b>](https://developers.google.com/maps/documentation/routes/compute_route_directions) | Learn how to create a route matrix and what information you want in the response. |
| [<b>Available route vehicle types</b>](https://developers.google.com/maps/documentation/routes/vehicles) | How to select what type of vehicle the route is for. |
| [<b>Waypoint types and options</b>](https://developers.google.com/maps/documentation/routes/waypoint-types) | How to specify the location for waypoints, and options for specifying waypoints in between the origin and destination and how to handle those waypoints. |
| [<b>Available traffic options</b>](https://developers.google.com/maps/documentation/routes/traffic-opt) | What traffic options you have, and how to select which to use when calculating a route and estimating travel duration. |
| [<b>Available route options</b>](https://developers.google.com/maps/documentation/routes/route-opt) | How to customize your route, including optimizing your route waypoints and preferences for route features to avoid, such as tolls or ferries. |
| [<b>Review the route response</b>](https://developers.google.com/maps/documentation/routes/understand-route-response) | Review how a route is returned from the Routes API, so you know how to handle the response in your application. |

```java
CompletableFuture<M200OK40> getarouteAsync(
    final String xGoogFieldMask,
    final String xGoogApiKey,
    final Getarouterequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGoogFieldMask` | `String` | Header, Required | - |
| `xGoogApiKey` | `String` | Header, Required | - |
| `body` | [`Getarouterequest`](../../doc/models/getarouterequest.md) | Body, Required | - |

## Response Type

[`M200OK40`](../../doc/models/m200-ok40.md)

## Example Usage

```java
String xGoogFieldMask = "*";
String xGoogApiKey = "{{GMP API Key}}";
Getarouterequest body = new Getarouterequest.Builder(
    new Rendervideorequest.Builder(
        "address 1"
    )
    .build(),
    new Rendervideorequest.Builder(
        "address 2"
    )
    .build()
)
.build();

routesAPIController.getarouteAsync(xGoogFieldMask, xGoogApiKey, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "routes": [
    {
      "legs": [
        {
          "distanceMeters": 361714,
          "duration": "14017s",
          "staticDuration": "14017s",
          "polyline": {
            "encodedPolyline": "y`nlFtgeuMTW@EBI?s@AYAGD_@J_AJw@BKDIP}@`@gANe@Li@ZmAl@iCj@}BXkAbAaEvA}FHYPu@EKNm@Ni@Ps@r@yCLa@VmALc@Rs@ZsABMH[^{A^cBFSH_@f@qBT}@FUF[?YAyA?I@s@?wD?]DO@]Cm@E[oBgIeAaESy@Qu@yAcG_@{A_@yAOy@o@}Ba@_BKe@]uAI[m@aCm@aCU_AMk@_AqDkAyEEQg@oBI]Ie@AIQk@WcAsBqIMi@U_A_@}Ac@aB}@sDMk@mAaFeAeEQu@c@eBy@iDe@gBYi@kAmFU{@[oACIeAgE}@qDq@kCWaA[uAkAuEIYAICEAGAGEQEMIy@[qAe@iBg@sBMc@Mk@q@qCu@aDGYKc@WeAQs@_@wAGYqCaLa@_B{AiGw@aDCOk@yB_@}AYgAIa@Kc@Mm@E]Iw@Cy@Cq@?QAmA?[?s@Ay@As@?wCCgB?YCoDAiDAiB?uA?a@@s@?M@}@?u@?a@AkBAe@Ao@?q@Ag@AqAC{BEmF?UD_DNsJB_AToHNeFFsDDgBFuEJqFDeC@yAAqACw@SaBG_@G[w@cC_BaEsCkHm@eB[eAUiAKq@IkAI{ACuCHaCj@_GbA{Kp@yHb@cFL_BJ_F?iCAk@E{ACo@KkB{@}Ho@{EKOe@uCQ{@e@sBy@mCe@qAkAiCeAoBqBuCUYoAsAKMe@c@m@k@w@u@_@a@QOc@c@{AyAw@u@IYsAcAsAs@?A}@m@wA_AaAo@sA}@eCaBiBkAKKQKgHsE}CsBwBgBi@g@aAeAIKuAmBy@sAUa@{@gBUk@a@eAK[Y}@EMa@uAg@mBoAsEe@aB_AoC[u@g@kAa@u@[g@[i@_@m@]e@_@i@m@s@u@y@u@u@gA}@SO}AcAUM}@c@g@U}@_@cAc@qB{@QK_B}@UMm@c@]Ya@[AAYUy@y@UUQQg@i@Y]WYmBuBkEwEgAaAkA_Ac@]i@_@e@YQICAgBy@sC}@i@OwAYyC]wCI}CDsFReBFgABeCAmBKi@EwCa@_ASuA_@SGi@Qi@Si@SkCsA_EkCa@YwCsBw@i@y@i@e@Yu@a@m@[gCcAmBi@YG_C_@qBQa@CmAEg@AkBIS?eBI{@EoDa@cASUEqA]MCcA[}@[k@S}@a@g@UOI{@c@}@i@CCo@a@s@e@m@c@g@_@a@Ym@e@a@Y{@o@s@e@?AqAy@uBqAuAw@yBeAeAg@QIkEgBg@Sq@[KEaCoAqBoAu@i@qC}B{@w@cCcCOOi@k@_@_@qCmCUSuBcBcDwBKG_D_B{D}AgA]iCu@_EcAICgJcCEAcCu@sAc@{@[kBs@wCmAuAq@aB{@g@Y{@g@iAu@s@g@gBsAcA}@i@g@aB}AiBkB}@cAi@o@k@s@u@aAo@y@a@k@MOi@w@i@y@i@w@e@q@w@oACCeAkBc@{@u@}A_@_AKSmAcDSm@m@wBU{@]wAc@qBu@aEg@sCa@uBSmAWuA[eB_@oBWuAMm@Ie@WgA}@sDi@qBgDsJoAuCyB}EeAkBgAgB{BaDoBeC{BwBaCkB{AcAs@a@q@_@}As@cCgAUIi@SICeAa@i@S[KeA_@u@UmDeAkAYEAk@O{HcBe@Kw@QaKuBsJqB{D{@qJsB{IwBmHqBuBm@sFeBsAc@wN_Fw]iM}Ak@i@S]MKEgCaAaCaAy@[mBw@sCiA]OaBq@uD_BcDuAeAe@aBs@UKwAo@{As@cBu@AAwAo@u@_@}@c@wAo@eCoAiL{FyIsEWMgAm@aAg@a@U{T}Lu@_@mHmDwDcBc@QeAc@q@Y_A]y@[mAg@c@OoBu@gCcAeHoCmBu@oHsCkBs@yDyA_DoA}@_@y@]a@QwB_AkAi@q@[c@Sg@UcAg@iFoCmAo@oGsDsIqF{AeAq@e@e@[k@a@c@[k@a@[U{@m@w@i@YUa@Yg@_@a@[m@c@m@e@a@[i@c@i@c@e@_@g@a@g@a@[W{@q@YUSQ_@[GGy@s@i@c@g@c@}@w@m@k@c@_@USi@g@e@_@k@i@m@k@_A}@WWu@s@s@s@gBeBqBuBUUeEyE{@gAa@i@_BuBwEaHiAeBw@kAACk@{@cCuDiAcBmAkBaGaJiBmCAAMSo@}@sBuCoBkCa@g@aC{C_@e@_BmBqA}AcBoBsAyAq@w@cAeA{DaEuBwBmEoEaFcFcBeB_AaAy@}@cBiB{BeCW[eAoAy@aAe@k@UW_@g@o@y@_@e@KMMOw@aA_AqAuAkBc@m@e@m@S[]e@oAgBe@s@e@s@i@w@a@m@eBqCa@m@i@}@a@o@a@q@AAq@gAi@_A{FmJeDoF]i@_AyAsDsFcGgIm@u@cAsAg@m@OSQSYa@cAoA_@c@g@o@w@cAcEiFoBeCwAmBY]wCaEi@w@]g@S[KM[e@e@q@}AcCg@w@KQg@}@eBoC}@_Bo@iAoC_Fy@uA]q@Wc@s@qA{@{AuAaC_BqC}@{AkCeEcFmHmBiCw@cAq@y@u@_AgAuAyCiDQSuB_Cu@w@qAqAQQwEmEiFmE}HaGyI_GoIeFaE{BqC{Ag@WcKaFe@UoHcDs@[{@]cFsB_Bm@WIk@U_Bk@cA]yAi@gEyAeA_@uBu@{Bu@yAe@eBk@cCw@s@WeAa@MCaBm@mAc@gA_@eA_@kSkHcDwA_CqAwBqAk@_@gBqA{@u@_Aw@{@w@s@s@_@a@eAgA_AcAm@q@a@c@}DkEsA{AoAwAkAqAqAuAq@u@iAoAoBwB}BiCeCmC{@_AsAyAiAoA}AcBg@m@i@k@u@y@o@s@e@i@yGoHsB{BoByBk@m@q@u@iAoAECq@s@iBgBg@g@aB}AkAeAgB_BoCcCmAeAo@k@[Ww@q@yAqAcByAaAy@_BuAcGiFs@o@OMcCuBeCyB{EeEgA_Ay@s@uKmJw@s@gA_AsBgB}AuA_BuAaCsBmD}CsBgBMMqCaCwCgCuLkKw@s@iAcA}AqAgAaAsAkAyBmBmC}BaCuBcA}@cCuBi@c@eB}AGEyCgC{@y@gBcBs@y@cBoBo@w@uByCS[i@{@uAcCo@mAi@gAQ_@KW[u@EMsAeDaB}Ec@{AU{@}@aDkB_HiAyD_AeDgA}DcAsDa@}AGUo@}Bq@eC}@qC]}@o@yAyAwCS]sAsBGGw@cAe@i@uAsAa@]y@q@a@[_@WwB}Ao@m@u@w@u@u@g@m@OQeAsASWOS}@qAo@aAyAwByAwBkAeBiEoGcBeCk@y@uAwBwAcCu@wA_AqBi@wAo@gBYy@e@yAk@{BEQU_AWgA]mAUaAYkAo@gCYiAaAcEWeAMc@[sAi@{Bi@yB_@yAS{@k@}BWaAYoAm@eCgBmHgBgHeAmEgBoH]wAi@uBUaAi@uBOq@cAaEg@uBaA_E_@yAc@eBw@uCOi@i@_Bm@cBACi@uAw@cBMWeAsBy@uAo@eAs@cAgAyAw@_AkAsA[]cB_BoBcBmBqAeBy@o@UeA[gAUUEmBQwHo@i@EeAIw@Gc@EyCU_AI_AIgAIUSc@IEAUOOMa@m@Qi@Mw@@y@?Eb@_Fl@{GC]t@kHt@eHXeCHw@RsBr@iHRsBX{CNcBLyANyALqAFi@`@{D`@}DbCiUP_BZ}CLgCDqCGaC?IIuAEk@]iCCKKk@[uAIY_@qAACm@yAg@eAa@u@_AuAEGq@w@WY{@u@qAeAiBwAgAy@{@s@wAgAs@i@eBuAiA{@kA_A_@YcDgC{@q@kA}@eA{@}BiBIGyAsAGIg@i@k@s@MQGIYc@w@mAmAcCACi@oA[_A[}@_@yASy@[iBWaBIu@COCUQ_CEu@Es@SaDOcCIsAKgBYmEGcAIqAIuAMqBCc@E_AIwBEaBCwAG}ECiKAkBA{AA}DCoECuIAcDCmB?_BAs@?aBA{BAaBCiFCcH?uC@kB?qD?a@?Q?UCiFCoA?sAAmBA{BCoBG_CEo@IkAE_@UyAEWk@uBOe@e@kAeAgB{@gAcAcAOM_Aq@e@[mEiCgAo@o@a@[QSMqCcBAA_CaBkCqBiPmJ_PgJePiJaFoCaGcDaIiEkEuCiFkDiBiA_Am@UQMM{@eAgA_By@wAyA_CYg@]k@q@eAU_@o@cA}@oAi@u@[a@_AkA[_@]_@kE{EuJuKuC_DqBqBkAeAMKo@k@iA_AuAeA]WgD}BaBy@y@YcA[eB[cAKa@C_@AeB?mEBo@@cB@qCB_DBwCBqB@k@@oA@Y?iBBsA@q@BkBDK?iDHq@B}O`@W@eFLs@Bs@@kADuFNY@{@@W?uAEi@Eo@GOCkAUc@M]KiAc@MIo@[c@YwCqBe@[u@i@w@k@m@a@_CaBm@c@m@a@c@[gAw@s@g@i@_@y@k@uCqBoBuAo@e@UOe@]iAw@iAy@oA{@mA{@oCmB{AgAeCeBg@_@{@k@?Au@i@oBsAWO}AeAgBgAq@_@wC}A]QoB_AcCkA_Ac@_Ae@uE{BwCuAyBeAqCuAs@]IEeBcAa@Ww@g@y@k@cBqA]YyAoAs@s@QOc@c@a@a@aAiASUa@e@{AoBOSgCyDcCgE{@sAgB}B_AcAi@i@SO{AmASO{DuCyAiAoAcAwCgC_G}FwAsAm@k@_@CaB_BeAeAqAmAgAgAiAiAy@{@sAsAeBgBc@c@gCiCaLgLmDoD}A}Ao@m@qAmAaAaAwByBgD_DUSiByAg@a@{@o@uCqBmDuBWMoCwA_Ae@]Mo@[yEsBeDyA}E{B_B_A_BkA]YcBcBCAoBeCyA_CoAgCeAgCk@{AgAmCMYo@aBy@sBkAyC_BeEa@gAsC_IuAeEk@gBY_AQo@o@yBq@iCmAiF_@eBESu@iD[qAGW}@sCQk@_A{B?Ag@eAy@}AKSeBqCcDeFS]c@u@s@qAc@w@]s@iDgHk@oAaAwB_@}@kDaIYm@}@uBmBuEkBuEIS_A}BmA}Cc@gAIQu@gBUi@Se@g@kAc@_A]u@i@eAa@y@Q]Yk@o@mAg@aAkAwB_AaBw@sAgAmBaAiBUa@}@eBgBsDCIiAcCs@aBc@gAKUsAeDy@uBgAmCKYwAkDcCiG}A{D{AsDiBsEgAmCg@oAqAcDqBcFwBqFiAoC{ByFi@oAKWe@cAy@aBoAcCa@s@Ua@cCsDU[eB{B{C}DeCwCqA{As@y@y@_A{@aAc@e@aBiBcAgAaBeBu@y@yCaDqAwAkDuDaAcA_BgBc@c@iAqAg@k@kCsC{@}@eDoDKM}D_EyC{CwD}Dw@y@iBmBaBgBUYuC_D}A_BsByBy@{@qCuCo@s@mAqAm@m@kDgDcAaAkCwBaBuA{BkBgAaAyE}DkCwBuAkAu@k@k@e@oD{CaC_CaCuCc@m@gA_B_@m@_@o@u@iAQWU[_@k@i@w@eAyAm@}@e@s@i@w@eFqHg@s@i@y@}@qAyAwBwGwJmGkJi@w@e@q@Ya@_KmOeD{EsAmBeBsBcCaCsC_Ci@Yg@YeAo@yBmAcBaA}@e@qAs@yCcBiBcAyEqDsAsAkAuAm@y@q@cAsB}D}AwDi@cBi@iBw@eCqAoEsAmEyDoMk@eBeAcDeA_DgCyGgBiEq@}Ak@qAaC}EqBoDeAgB_DmFuCqEwCkEuAyBu@mA{@qAiEwGi@w@{A_CeA_BsCoEcIcM_CoD_AwAuAuBkAkBiC}DcA{AgAcBmB{CgC{D[e@yCyEeAyBk@oAs@gBUo@M_@m@qBk@yBSaAs@cEYsB]wCImAMqBE_AGyCAqE@mA@}C@cEB{CBeC?_CJwSBgF?}CDkD@_E@gF?qG@qH?cC?_C?sA?{BAm@EcAKqBG_AW_Di@qEQ{@YcBc@oBu@oCa@wAg@aB_AiDYgAwAqE}AgGe@}Ag@eBiAgE_AgDw@sC_BwFg@aB{BaIo@}By@uC[iA}@mCkAoD_@eAu@mB[_Ac@cAUm@wAmDi@kAaAuBm@sAo@wAa@{@e@mAa@u@[q@Yk@[o@sAeC{CaGkDsH{@mBq@{Ak@uAuAgDcCgGg@qAs@iBk@}Au@oB}@eCm@}Ae@oAoAqDi@yAUs@q@qB_@iAu@{BSi@k@gBgCcIo@yBM_@Qm@K[g@eBm@uBcAiD[kAa@wAkAcEw@oCW}@W_Aa@wA{DgNq@aCqBgHqCuJuCgKyByHuEiPc@yAOg@cBkFSm@mFyNKWeAiCiCgFoAyByBiDe@o@cByBiAsAoB{BqB{B}AeBuA_BsB}B}AoBi@s@mB}CKSs@sAi@gA}@wBw@uBkBcFsBsFsCyH}CqIq@iBe@kA]_AaAkCqAqDY}@{@iCcAsDoAyF}@aFaE}U]oBEY{A_HkAkEc@{AcA_Dw@wBa@cAu@iBc@_AM[sAqCm@kAe@}@w@qAg@{@kAiByAwBm@w@{BqCgAoAsAuA[]gF{Es@w@kB_CmAuBmAcCaAqBaBgD{@iBoCwFoBaEqBcEISuAoCwAcCSYaAqAy@_Ak@m@cCuBuGoEyAqAq@w@q@{@o@eA[k@}@oBo@mBK[cB{Gs@uC_AyDeBiH_@}Ak@aCa@yAm@uBu@_CEMy@yBSg@o@{AcAyBWi@cAkBwBiDqAgBo@y@i@o@oC{CIKi@k@kAqAeEoEa@c@kAqAcAgAeBmBeAgAeAiAcAiAm@q@uAyAaAeAw@y@aAgAs@u@w@{@}@cAw@w@i@m@uA{AgAkAcAgA_AcA{AaBq@u@{A_BiBqBqAsAqByBaDkD_GoGi@k@qBuBsDaEaJwJOS}AuBuA_Cy@eBQ_@oAmDGSK[mF{PmBgGyAuEaIcW{@aCi@uA]w@_AwBWg@y@}Ai@eA_A}Aw@oA]i@}AwBqBeCc@e@wA{Am@m@oCcCsB}As@g@kAw@oAu@eAm@{GmDQKsH{DeAk@sAq@eGcDw@e@cBiAkCoBqDcDgBkBa@e@kB{BsAeBqCoDeOuRaC}C}Q_Vw@cAwCeEk@{@oDsFu@kAYe@cBkC_EoGwCsE}DkGkG{JmByCmB{CsCmEcCcDeCuCyCyCkC}B}CiCwAkAQMiA_AyE{DmEsDoAcAiHcGkCgCcCqC{BaDmBcD{@eBi@iA_ByDK[m@eB?Ao@wB_@yAWcA]_Bc@}B[uBQoASgBQcBOwBU_FEwAEmECoAEsGA_AY{^EaFA]M}B[iCc@cCe@qBEKa@sAi@{Ai@{AkH{Sm]ibAm@cB}@iCs@_COk@I]]_BCSUcBI_AQkE?}H?s@DyK@mG@qD@}I@qB@mB@wD?iFAuCEeBEaBOeCY{C?E]kCQiAKk@[gBQy@Ka@_@_BAGo@aC[aAk@cB[w@[y@a@_Ae@eAKSq@qAa@s@_@m@uB{C[c@_BwBMQw@eAuBsCa@i@U]W]cBaCw@qAYc@gBkCs@gAyA{By@oAIMU]gBsCMQoA{BO[MW_@y@]{@a@mA]eAQm@_@}ACOk@}CEQ_@aCo@{De@uCW{AW}A_@aCYeBi@gDwBwMm@qDgC{Oy@aFs@eEQgAk@kCOu@w@}CGSq@_Cs@yBGQkB}Eo@_B{IeT}@yBg@mAqAoDOa@aA}CUw@c@cBk@_Cc@uBUeAs@kEi@cEWyBIy@a@}Dg@uEiEaa@s@}G}@mIWeCmAiLYgCg@yESsBg@yEi@{Eg@_Fq@kGq@wEm@cDEUYmAk@sBoAuDKY_AwBSg@Yk@sAeCiAkByCwEEIiBuC}AcC}AcCaA}AsD{FiAiBsAwBc@q@i@y@qAuB}BoD}@wAs@gA{@sAuAyBmCeE_A{Au@kAa@o@a@q@eA_BuAyBq@gA_BiCkAwB]q@m@oAs@_BCEi@sACGw@uBYy@u@}BSq@_AmDk@cC]eB[aBa@iCM}@a@_DI{@]gEO}BSyDIqBg@kLk@wMI_COcDUmFMcCG{AM{BOwBUaCYaCQ{AWgBEUw@mE_AcEQs@}@aD_@iAs@wBUo@}CsHWm@iGoNuDsIeMoYeDsHsA_DoCkG_BqDcB}D}@qBmBmEa@aAk@oAcB{DoA}CqAmD[{@q@iBw@aCu@}Bs@yBs@wBm@gBiAoDy@eCe@yAm@yBa@{AkAcFq@cDY}AeBaKk@kD}@eFs@kEa@}BSsAWeB?AQcBM}AGoAGcBAsA?}ADsCLiCBYL_BTgBb@sCDUp@wCZiAj@_C`BmG`CkJfDyMl@{Bv@}CNg@`@eBXwAVyAPqA^sDLeCFqB@k@?iBAwAAg@KgCUuCEa@q@}Ga@sDYyCc@aE}@oIw@{Hg@_F]aDc@eEYuC[yC[cDq@iGWiCSgCKcBAIOoDI_DCaAA}B?{BBoCB_AHmC@WB_ARaDL_BPuBRmBb@gDh@gDPaAVoA|@gEbA}EXaB`@cCNiAZqCHu@VcD^aHNyF@eFCkDMcFIeBKcBe@}FC[s@}FCK_BaKa@eCwAwIu@qEm@oD{@sFyA{I[mB_CqN{@uFYqB[aCi@sGU}EKiDCqAA{FLiGNkEV}DLyA^uDHm@j@}DRoAVuAzAoHXwApAqGl@sCl@}C`@oBVqAHg@ZgB\\qBNkA^uCd@mF\\oGDmADaCFmC?QBcCD}CDmFDcDHiI@gAVyUHoG@_A?SNwG@a@XiHLwBHcBRoCRsC`@mETcCv@uHd@yEf@gF~@eJRsBVcC`@cELsAl@cGf@gFdAiKRuBD_@Z{DBk@JoBDsAJ}E?]?kC@o@A[CyBE{AGcBKuBc@sFKaAKqAi@wD}@aFKc@{@eEi@_CUmAq@{Cg@eCWYo@sCw@_Dq@yCi@}BQ}@u@kD[yAmAyF}C_OMm@mB{KsAcHKg@_@aBYmAYiAi@sBgAcEWaAU}@EQ[_BO{@SoAUkBYoCIeAM}BOiEEmAAkD?aHA{C?gGAeG?iI?aC?kI?oC?{@?eAA{K?oBA{@GsCCy@IqBMmBKuAOgBGw@WcCCMq@yFKu@{@eHScBOmAE]E[i@oEc@qDQsA_@{CyA{LgE_^oB_Qw@yGu@kG_Eo\\}AuM]qCcAgIu@qG_AmH[mBa@_CiAkF_AuD]iA_AwCcAsCc@gAqBoE}A{CuB}DQ[aB}C_@s@e@_AwAeDQc@o@eBY}@eCcHiBaFgByD]q@Wc@OY}@yAGKq@_As@_AqBaCQQYYsBmBeAaAmBeBgDwCiAgA{@aAWYU[u@cAU]U][g@m@_A]m@KSUc@_AoBGOuBiF}D_Ky@wB]{@[w@_@cAaAaCe@iAIQi@oAWg@q@wAS_@S_@o@iAg@y@g@{@kAgBQWYa@s@_AwAgBqAaBGI{AkBiDkE}@iAwBoCwBmCmA_Bw@cAKMg@s@{@oAkAiBS[uC}EUc@eAmBiBqDsAoC}@qBgCgG}AeEo@iBwBwGo@{Bs@eCYeAa@}Ag@uBe@qBc@qBYqAUmACKm@aDk@}Cw@qEs@qDOs@aAuEa@gBi@yBw@{Cw@_DYkAYsA[wAu@iDi@yB_@cBsBsJo@{CuAmGm@sCo@{C[wA_I}^kBuIgBkIgBkIkGuYYoAUkA[sAgAeFo@yCKe@mAsFg@_CcA{Ek@eCAGyBwJu@mD_@cBOs@UgAk@mCo@yCBY?OsAgHKq@e@gCQeAO_A[uBk@{De@eDc@cDIm@WmBKs@OsAK}@g@iEOaBIw@E[k@{Fe@{FC]UuCm@mIIsAa@iHMuCAOEwAAoA?YBqC@]PgDZgDNqAToAn@{Cx@uCbAoCnAmCHQtBgD`AwAf@y@Xa@rD{Ff@{@`AmBz@kBRc@l@_Bj@_BlAkEFUt@iDTqAJq@@IJgABo@JgCA_B?]IyAKoAMu@SkAoAkFYuACQUoAEYE]SmBA[GoACy@?uB@uABwCBiB@oCBsBBgDFmE?[L}GJ}EJkG@y@BmCBoDBwBJiJFgDDoBB{@DqBDcCBaAFkCPiGRqJJcFHeEHkEDoBNeJDwCD{BDsBBy@DiBNwCHyAJ_BZsDh@iEBYx@aFnAcGVgAvDePdAoEtB_J`AeEbBeHhA_F`@cBh@yBnAoFjAcFj@cC~@}D`@iBj@}B|@yD@GfAwEv@cDb@kBR_ApAqFfAwEjAcFFUtAaG`AaEt@cDfAsEj@aCt@cDr@yCt@cDXmAf@uBn@mCdAoETaA@C\\uAz@qDj@aCZsALi@b@kBj@cC~@_EVkAVsAb@aCjAmGp@oDbAqFHg@T}APkAPqABS\\gDJmAJcBJeBDw@@kBJkF?kHMwGCw@ScFEw@OsBOoBWmCKaAOuAScBOsAYgCm@oFWwBUuBYgC]qCu@}GW}Bc@{DIs@Y}Bo@sF[qCW{BUqBUoBe@_Ea@oDUwB[mCW}BOsAOmASmBUuBWsBW{BUyBWwBcDmYAWO{A]uDK_BSoDM[q@_IKcAe@cEYcCAI[yBa@oCYeB_@kCw@qHAKWwCUqCS}B{AcQ}AqQKmAS}BUmC[sDIcAQsB]yD[yD_@gEYeD_@qEc@{EKqAMuAUiCm@kHa@oEIiAa@yEO_BI_ACSIu@OyAMeAOcAOiAIs@YqBYkBESOeAMs@]mBOw@_@qBQ{@]gB_@aBQ{@c@sBQu@]}A}@cE_@aBy@{Dg@_Ca@uBeAgFc@uBkA_GYqA_@gBYqAa@qB[{AYoAYyA{@_Ey@wD_FqUsA_Gc@sBc@wBWkAk@qC]}AKk@_ByHm@sCYyAs@eDQu@Q}@EQQu@YsAQw@UgAWiAYoAUgASaAUgAUcAMq@EUWgAWmAUiAKg@Oq@]yA]yAWiA[qA[oA]sASy@U}@Qo@EQU}@YeAU}@WcAU{@CMW}@WeAU{@YiA[gA]sA?AQw@Ou@_@yAu@wCmAuE_AoDqFaToA}EcBwG_@uAWcAqAcFq@gC_AqDi@wBk@uBgAkEiDuMoAaFe@cBy@}Cg@iBuAqEQi@}@qCYw@i@{Ao@gB{@_Ce@sA]aAaJgWcAuCaBsEsAuD_AoCc@kAaFmN_BsEuEwMaC}G[{@c@qAgDiJoDcKu@uBm@cBg@yAc@mA_BqE}AkEg@uAk@}A}B{Fq@_Be@eAi@iAgA}BiA{B]q@Sc@gAqBwAsCo@oAa@s@Yk@k@gAuAoC}EmJaBaDa@w@m@kA}EmJaSa`@c@{@eC{EyPm\\mBwDgAsBuCwFwC{Fg@aAsDiHYk@e@}@{Xsi@yJoRqK{SaB_Du@wAOYi@gAw@yAq@sAw@{AcEaIk@iA[m@}A}Cc@y@u@yAaBaDu@uAq@sAm@kAiAyBe@}@_E{Hs@uAmD}GyBgEe@_A{L}Ug@aAaOoYoIiPkEuIcC_F}B}EqCeGcGiMqJmSaAsBeBuDGKePo]a@y@aFsK{Pq^k@oAeBqD]s@oOi\\gGsMmBaE}FeMoOg\\eMcXmL{V{GwNe@aAaHcOaCeFo@wA}EeK{@kBs@}AkIkQeA{B_AoB_@w@gA_C}@qBgDgI}DmKgB{EUk@e@sAyMa^gGePyEiM[{@kDeJkEkL{BeGQe@cCuG}CmIoCmHi@sAg@uAcAoCe@mAwFiOq@gBu@qBYu@g@uAwFiOeAsC_BgEq@gBwB{FuAuD_CmGc@iAe@oAe@oAq@gBu@qBwC_ImCgHa@gA{Mc^}@}B}@sBgDmHsAkCy@{AWe@u@uAeAgBeAeBmAmBo@aAqIuL{GoJeQiViHcKiFkHs@aA{l@az@wDmFs@gAcCuDaE}GsAgCiBoDk@mAgCuFaBaEm@_Bg@oA_AkCa@qAgAeDcAeDe@gBYaAi@oB_@{Ae@kBk@iCyAcHSiAiAwG]yB]_CUkBYyBo@eGYqCKaAYsCg@cF_@uDWqCW_Ca@gE{@mIa@cESsBa@aESmBSuBI}@[{CYsCOyAQcBa@_E[_D{@{Ig@cFw@wHi@oFSuBoByRGq@aBkPc@oE_BsO_@_E]iDAMeAkKg@iFuBuSg@cFe@{EyCkZMoAa@}DgBsQEc@c@gEIo@Is@kAiJcAkG[kBkBmJe@yBy@kDU_AwB_IcB{FQk@uDkMyH{Ws@aCgBcGYaAu@{BQm@g@uA[{@uAwDoA_Da@_A]w@[s@c@_AyBwEg@cAS_@cEuH_A}AgAgBqAoBQWyBaDm@y@mBgCcAoA_@c@kFaG_BaBsBsBcI{HaBaBcC_CgO}NeAeAoBmBsCqCiAiA_@[mAmAaC}BEEg@e@}@y@uImIYYwHqH}FyFA?sAqAaC_CcF}EsDqD_A}@aVsUqCmC{IsIkAiAkAkAyDuDcC_CiDeDwPmPq@q@cAaAmKeKmBmBkDqDeAkAe@g@eAkAiDaEu@{@{JmMm@u@oDuEyBuCY]cCaD_C}CmF_HeAuAaC_DoBgC}@kAY]cByByBsC}ByCoCoD}@iAyAmBe@o@gAuAiEwFqAaBcC_DkA}AsAeBm@y@y@eAg@q@aBsBcEoFOSeAuA_AkAsBoCsBmCc@i@[c@kCgDyAqBq@}@{@mA{@oASY[a@{@mAEIcAyA]g@aEgGwEcHmAgB}FsIoAmBeBgCQWaB_CYe@y@kAi@w@}G_K_AuAiCyDMQoAkBs@eAiCwDgDaFMQeBcC_ByByC}Dc@m@}EqGwFsH{DiFEGeDmEu@eAyFuHaAsAaEmF{DgFu@cAeAwAcCcDqE_G}C{DeD}DcGeHeAkAaBiBu@y@oCyCmAqA[_@e@g@gAmAmBuBuC_DeCoC{GqHw@{@e@g@mE}EuB_Cm@o@eAmAqAyA{@cAq@y@}@kAa@g@s@}@_@i@_@g@{CoEm@}@_A}AsA{BqBoDyC{FSc@gA_C_@y@w@gBWm@eMqZ}CuHmBuE_@}@aA_CqC_HwBcFeEiJMWuEkJc@y@uDcH_BqC}CgFoAqBgBwC_EuG_FcIiEcHiAkBwA}BcEcHKO_BuCi@aAi@cAo@mAgA}BO[ACw@cByAgDKWs@cBy@wBcAkCwCuIM_@iDgL_@oA{AiFsBcHa@uAOe@Uu@e@_B[gAa@qAAAk@kBq@qB]cAGUQe@_AeC]}@_@cAYq@KYc@eAqAyCoCyFa@y@{DmHIO_EuGMQk@{@]g@o@aAY_@s@aAiA}AeAsA_AkAe@i@e@m@m@q@sAyAa@e@kCoC_E_EIIa@a@Y[iBgBuAwA}E_Fw@y@cAcAq@q@eBeBg@g@c@c@q@s@gBgBcAcAi@k@kAiAe@g@eAeA}C_DoDmD_BaBeMiMaAcA{B}BQQeAeASSqBsBq@o@gGkGkBkBkAkAwAyAcCeCqFsF}MaN[[oCoCiCiCi@k@c@c@sEuE{AyAcAgAwAyA}@aA{AaBs@w@kAuA]a@s@y@eAoAgAuAi@q@e@k@e@m@kA}Ao@{@wAmBiCuDcBgCkG{JoE{Hy@yA_EwH_AmBEKuBmEiAcC}BcF{BcFkFoLiBcEuNq[sBsEi@kAyAcD}@qBoGoNw@eB_AsB{BuEw@{A{@eBeCsEsBuDQY_BoCyC_FsBaD_EaG_AsA}@qAa@m@a@k@}BiDgA}A_AuAaBaCgBgC}CqEgBkCcBcC{AyBcBeCcDyEuAsBgEgGeG}IgA_BIMw@kAkAiBs@eA{@qAy@kAi@{@o@}@a@m@g@s@i@w@y@mAw@iAaAuAo@aAk@y@o@aAo@_Am@{@{@oA{@oA{@qAiAcBoAkBgBgCUKsC_EyAqBiA{AU]yC}D{@iAaDcEa@i@o@w@mA}AoA{A}E}FoA{Ac@g@_DoDqC}CeDqDkDqDo@q@MKq@s@mCoCgEgEyAwAoBoBiAgAs@s@k@k@k@k@{@{@kBiBY[SQq@q@iAgAqAoAg@i@mAkAaAaAeAeA_A_AcAaAs@s@gCeCuBwBeBcB}@{@yA{AiCeC{A}Ak@k@GEW[iAiAaB}A}@}@MMe@e@g@g@gAiAq@o@g@e@qAsAqAoA{@{@u@s@s@u@}@{@s@q@s@s@y@y@i@i@_@_@uDsDeCeC}@}@oCqCcCgCq@s@QSiBoBaAeAw@y@s@w@cAgA}BgCmGkHg@m@sA}A}AkBa@e@cAoAiAuAgC_DOSq@y@u@aAg@m@aBuBi@m@kBgCo@}@cCcDiA}A{@iA_EqFaAqAs@aAyCaEsBoCgBaCeB_CwFuHiA}AaAqAkA_BsFqHaAqAy@kAoAcBu@cAeDmEaAqA}AwBmDyEgNcR_@g@}CgEgDoEgM}Py@gAeAwAkBgCwBuCe@o@o@{@w@eAsO}ScCcDyCaEuBsCcF{GaB{BeAwAgCiDyKcOy@iAsAgBuAkBsIkLoL{OKO}F}HoNoRgAyAm@{@g@s@qEgGiBcCeAwA}GgJoLcPoBqC{AyB{AcCiC_EcC_EmEqH}AoCwAiCcAiB{@}AaAmBy@_B_EcIkAcCaCgFuCiGc@}@g@iAaFoK{AcDqCcGwA}C}ImRoBeE_AqBa@}@cAwBcE{IaAwB_C_FoCcGaD}Gi@iAyAcDuA{CeBqDo@uAa@}@i@iAq@sAg@iAo@qA}@oBy@kB[s@gCoFWi@o@wAmAgCoBiEsAsCiB{DqBkEk@gAqDiHy@wAgCmEGKcBqCy@uAwA}B_A}A{@wAqEqHq@gA{@uAcAaBeAeB}BuD?AaA_Bc@q@iHsLoAoBgBwCiCgEYe@a@q@kAiBoBeDcXqc@iI_NuA{BuKmQeJiOeDoFoBcDyAaCg@{@y@sAm@_AoEmHcR{ZWc@CC_e@kv@eCaEwDiG_JeOkCwEAAeAoB_BcDm@kA_@{@gSwb@g@eAi@kAe@aAKWcBmDeCmFyE_KcM_Xo@wAqCaGcBoDsCcGkDsGuDgGyDuFQWcAsAsAcB{DoEkCoCy@w@aA_AiC{BuEqDkFmDoF_D}C_B}As@o@YaCaA}FsBoF}A_Be@eCq@aAYoF{AoDcA{JqC{NaEiBg@}FaBkGeBcEiAg@OqA_@k@OiBi@}@WgBg@SI_HwBgDiA_FcBaA]}@YgA_@gC{@o@UcQ_Gi@ScFcBkBo@gS}GyUaIcA_@wN}E_A[sBq@eH_CeJcDgC{@oFeB}CcAkTiHsIuCuVgIqIoCoC_AkEwAwBu@gC}@qCeAkKyD}CkAoDsAePeG_GwBCA[KiH_C}GmBiA]oCs@iEgA_FsAyDgAyDmAiA_@eC}@{EaBwAg@eMmEuE_BcKmDef@uPcBk@gIsCeDkAqFkB}DuAaBk@YKyEaByCeAeEyAkC}@_HaC}DuAeC}@y@YwAe@q@UqAe@cFgBu@Us@WyAi@a@OcCy@gDiAs@WaA[mBo@uBq@}Ag@gBk@s@SA?qAa@aA[kCw@yH_CyAc@_@Mw@UkCy@yBq@kDeAyIkC_Cs@eDcAkCy@oBk@qC{@cCu@eEoA}Ae@sDiA}DmA}Bq@s@UeEoAqFcBmEsAiDcAeA]wDiAeGkB}C_AgEqAwLsDoIgCqBm@uDkAgA[yDkAwEwAyAc@qC{@sDiA_D_AiBk@yAc@mAa@eBg@cCu@gBk@_@KqA]iKuCu@SwBk@cBe@gEiAkEgAgEiA}Cw@cAYqA]_@Ks@Qe@Mi@MmA]s@Sw@UqAa@}@YkC{@}@[{F{BIEuAk@w@]kD{AeCgAa@Se@UmAk@qCwAaAg@eB_Ay@c@wBkAmBgACAaAk@}@k@y@e@aBeAsBoAAAiCcBcEqCOK}KgI_JwGwB_BeGoEcJwGkKcH_@U_C}AkD{BcK{GuCmBsA{@cIkFs@c@e@[gAo@{@i@}A{@mBeAkG_DeDaBmAm@gG{CuGcDaCmAuDiBgFgCsIiEyBgA}NkHeAi@c@UmDeBeEuByBgAmHqD{Aw@mOyHuAq@wBgAqEaCsGiDiB_AyC_BgGcDkBaAoBcA[QoAm@cB}@}A{@}@e@wBiAoAs@e@W_@WkAu@e@]QO}GcF_D_CqByAOKuBuA}AcAi@_@{GiEgBiA_CyAcBgAuA}@oCeBuCmBwFcEsDyCe@a@k@g@oAkAcBaBMM}@}@qD{D{AcBcAoAyAaByDoEsA_BmDcEkGkHy@_AiBuBsA}AkDaE_EwEy@_A{@aAaBoBg@k@}AgB{AgBsBaCmGmHqEkFgCyCmT}V[]_EyEw@}@eCuCiFeGcDuDCEmC_DkC}CeKsLsA{AY_@qA{AkAyAeCaDeDwEYe@yA{By@qAe@y@u@mAu@uA{@}AYk@mCoFk@mAOYc@cAsByEmA_DKYw@uBQe@wBqGe@_Be@}A_@oA[kAeBmGi@kB_AgDq@_CeAuDe@cBOo@W{@{E{P{AkFgGqSY{@Uq@gAeDu@wBw@wBo@_BgC}FaAsBm@mA[k@m@kAcBaDw@uAgAoBq@iAoAuB{AiCq@kAYe@c@s@}@yAwAcC{@wAeAeBo@gAo@gAcAeB[k@e@y@GKeAmBk@gAk@iA{A}Ck@oAwAeD]w@c@eA_@_AYu@cBqEGOc@qAc@uAk@eBy@mCe@}Ac@_Bc@aBi@wBi@_CYoAq@_D[yAYqAa@sBs@iDG_@i@}CYyAQeAe@}C]cCIu@_@wC]cDIaAu@iJ_@kFMaB[iFQoCKuAI}AO}BS}CQcCyAsRYsDs@gJ_@}DAMUwBW}By@uG[uB?AUyAuAeI]iBWoA]aBCQYmAWiA_@{As@wC}@kDo@yBk@mB[aAk@eB}B}Ge@kAa@eA_@aAQc@c@eA}AqD{@iBaAsBg@eAu@wAiAyBiAuBq@qA_AeB{AsCoAeCe@{@eHaNmBoDw@wAwBsDm@cAk@}@iBsCqEkGoAcBsAaBkByBoBwBoFqFiAeAeC}B}CuC{@w@u@q@k@i@yFkFcFuEe@c@_Ay@o@m@eAaAoBiBwCoC_EsDu@q@s@q@wAqAkBeBgBaBcB}AeAaAkG{F_HmGoDeDwCmCiAcAqAkAKIwAmAiCsBGGs@i@_BqAkBuAq@g@u@i@WQw@i@gAu@{E_D{BsAsAw@mC}Au@c@s@c@yGuDi@[iGmDsDuBoDqB_B}@WMiEyBsLeGOGuBgAqAu@iBgAg@[QK_Ak@c@YqFeDwBoAeC{Aq@_@CAsH{Di@WaCoAy@c@qBeAyBiAoAo@y@a@wIqEuBeAkCsAgCqAaNeHgCqAwBgAmCwAsCwA_By@wEaCuFsCaCoA{IsEaHoDeG}C_RqJUKaEsBuAs@eB{@OI}Aw@}C}A{H}DgB}@oAs@gAk@w@a@sBiAyBkA_CqAcHwDmBcAqBcA{@e@}C_BeB}@uAs@kAm@cB{@yBiAuAu@aAe@gAi@iDgBaAg@iAm@mE{BqAq@_Ac@yC}AiB_As@_@eAi@aAg@eAi@WMkAi@wB_AQIqBy@_CcAi@Wg@Qa@S}@c@aAi@QKyAcAu@i@oB_Ba@a@iAkAg@k@aAkAe@o@W]OSaA{A[g@c@y@a@s@Ug@uBuEeAaC{@kBe@gAs@{Ag@gA_@{@Ui@e@cAa@_A_@{@q@yAg@gA_@y@y@iB]w@y@kBQa@sAkCu@qAo@cAo@}@W]_@g@QQkAsA]]]]m@k@q@k@m@e@u@i@_@WuCeBkAs@mAs@MIcAm@o@_@_CuAkBiAsBoA}@g@i@]sBoAOKsCmBiAw@sB}AwAiAk@e@a@]wAoAuBkBIKaFsEiB_BmJwIuBoByCoCkCcCeB_BaCyBwAqAoEaEwAoA{AqAyDqCcLgH{JgGkEmCwCgBmPcKyJcGiNsIkBkAcGuDuHaFgG_EwAaAyFuDqBqAuA}@m@_@}@i@uEkCsC{AK[wDyBg@YwAo@kAi@aBw@_Bs@kAk@eAaAg@k@{@_AsAuAMKIQ_BqAg@]sDcCGE]c@CISo@AOAk@BSJy@BQvAkGtAgF@YxAaE`AkChBgFl@aB~@{C^uAr@yCDQnAeFzAkG|AkHTgAP_ApAeGlA_GdAgFvAcHvK}h@p@iDJg@Jc@Lk@x@}DLm@|@cEp@eDTiAXsA`@qB^gBTeA~@qEh@kCR_ATmAd@}BLk@h@kCj@mCf@cCb@uBZ}AZyAZyAj@qCt@mDDYXqA\\aB\\aBj@oC\\eBd@yB`@oBVeA@IVaAH[ZgA`@kAf@qADKpAkCr@mAl@_ABAv@gApAcBn@y@jA{AfAwAjDuEr@iAJOHQ^{@Na@Xy@Lc@^gBFYVwBBUJgBBo@@uB?e@CgACi@QsBI_AIg@SyAKe@q@gD_@uAg@eBMa@aAoC_@_As@}AeBgD{AcCQWqAeBu@aAi@k@e@e@cCeCq@s@q@q@c@c@QQOOSS}@_Am@m@wAyAcAcAqCsC{B{B_AaAqCuCOQ{@cAgAwAU[Wa@_A{AMSu@sAc@}@_AuB[y@Um@M]M_@e@uA_@sA]sAKa@Ke@[uAWqAWsAWsAOq@ESEY_@eBS_A]uA_@oASo@_@gA[{@GQ[s@[s@Qa@OY[m@We@]m@Ye@{AwBEGMQeAoAe@g@[[mAkAsAsAqAoAi@i@qBqBQSa@c@OUi@y@g@u@m@iA[s@yAoD_@{@s@oBm@yAy@mBe@iA}@uA_@w@u@_BQc@{AwD{CwH_@y@_@w@e@y@}@kAcAcAq@e@WOqAo@UI}@Y[GoB[iBIc@@q@B}AVk@P{@\\cBt@k@XuDjB_A`@c@LmAZiBXkB?]AkCSSEwBYOCoCo@m@M_Ba@i@M_Bc@mBg@eFoA{Cw@cCm@KCYIqA[w@Sa@K_ASuA_@aAWyA]wDaAgBc@sA]k@QeBs@aAi@m@g@IIc@g@KO_@y@Su@O}@IoA?qCBiC@}@?AJcBF_BFwA?{@D}@NmCNcBDq@BU@e@CQFmABo@JiCBc@FaB@O@OBm@DaABo@Dm@Bc@L]@KDaAPaCEIFmAJeBBi@Be@@aABq@BqAAwAEWBWH}AHe@JgAx@yFtAyJRyATmEjAyXF}A@WFo@VqCh@{FDs@Da@z@cKrC}Yb@mFBk@VwFTuFFqANkCTgBXqAb@qAb@{@pAmBh@}@n@eAv@kA`BkCpAgBp@o@nCiELQRO@?b@In@BHBZNTXL\\@LBH?`@@~@Pj@DLTV\\HZAHELKHIP[@AFa@?MAKIg@MWIGC]U_@CQ?Q\\Db@Dh@F\\FtALj@Fz@Jl@FTBNDpANhALJ?`@Xj@b@^XjBrAx@h@p@f@pBxAn@f@t@f@JTx@h@h@b@pA}DPg@Tc@`BuEp@oBpB~APUl@aBFM"
          },
          "startLocation": {
            "latLng": {
              "latitude": 38.9071651,
              "longitude": -77.036915
            }
          },
          "endLocation": {
            "latLng": {
              "latitude": 40.7126819,
              "longitude": -74.006577
            }
          },
          "steps": [
            {
              "distanceMeters": 61,
              "staticDuration": "13s",
              "polyline": {
                "encodedPolyline": "y`nlFtgeuMTW@EBI?s@AYAG"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 38.9071651,
                  "longitude": -77.036915
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 38.9070545,
                  "longitude": -77.0362754
                }
              },
              "navigationInstruction": {
                "maneuver": "DEPART",
                "instructions": "Head southeast on Scott Cir NW toward Rhode Island Ave NW"
              },
              "localizedValues": {
                "distance": {
                  "text": "200 ft"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 219,
              "staticDuration": "43s",
              "polyline": {
                "encodedPolyline": "a`nlFvceuMD_@J_AJw@BKDIP}@`@gANe@Li@ZmA"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 38.9070545,
                  "longitude": -77.0362754
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 38.906303099999995,
                  "longitude": -77.03395069999999
                }
              },
              "navigationInstruction": {
                "maneuver": "ROUNDABOUT_RIGHT",
                "instructions": "Exit the traffic circle onto Massachusetts Ave NW"
              },
              "localizedValues": {
                "distance": {
                  "text": "0.1 mi"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 944,
              "staticDuration": "233s",
              "polyline": {
                "encodedPolyline": "k{mlFduduMl@iCj@}BXkAbAaEvA}FHYPu@EKNm@Ni@Ps@r@yCLa@VmALc@Rs@ZsABMH[^{A^cBFSH_@f@qBT}@FUF[?Y"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 38.906303099999995,
                  "longitude": -77.03395069999999
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 38.9029476,
                  "longitude": -77.0239733
                }
              },
              "navigationInstruction": {
                "maneuver": "TURN_LEFT",
                "instructions": "Keep left to stay on Massachusetts Ave NW"
              },
              "localizedValues": {
                "distance": {
                  "text": "0.6 mi"
                },
                "staticDuration": {
                  "text": "4 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 158,
              "staticDuration": "35s",
              "polyline": {
                "encodedPolyline": "mfmlFxvbuMAyA?I@s@?wD?]"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 38.9029476,
                  "longitude": -77.0239733
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 38.902949199999995,
                  "longitude": -77.0221445
                }
              },
              "navigationInstruction": {
                "maneuver": "NAME_CHANGE",
                "instructions": "Continue onto Mt Vernon Pl NW"
              },
              "localizedValues": {
                "distance": {
                  "text": "0.1 mi"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 7694,
              "staticDuration": "904s",
              "polyline": {
                "encodedPolyline": "mfmlFjkbuMDO@]Cm@E[oBgIeAaESy@Qu@yAcG_@{A_@yAOy@o@}Ba@_BKe@]uAI[m@aCm@aCU_AMk@_AqDkAyEEQg@oBI]Ie@AIQk@WcAsBqIMi@U_A_@}Ac@aB}@sDMk@mAaFeAeEQu@c@eBy@iDe@gBYi@kAmFU{@[oACIeAgE}@qDq@kCWaA[uAkAuEIYAICEAGAGEQEMIy@[qAe@iBg@sBMc@Mk@q@qCu@aDGYKc@WeAQs@_@wAGYqCaLa@_B{AiGw@aDCOk@yB_@}AYgAIa@Kc@Mm@E]Iw@Cy@Cq@?QAmA?[?s@Ay@As@?wCCgB?YCoDAiDAiB?uA?a@@s@?M@}@?u@?a@AkBAe@Ao@?q@Ag@AqAC{BEmF?UD_DNsJB_AToHNeFFsDDgBFuEJqFDeC@yAAqACw@SaBG_@G[w@cC_BaEsCkHm@eB[eAUiAKq@IkAI{ACuCHaCj@_GbA{Kp@yHb@cFL_BJ_F?iCAk@E{ACo@KkB{@}Ho@{E"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 38.902949199999995,
                  "longitude": -77.0221445
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 38.918650899999996,
                  "longitude": -76.93814689999999
                }
              },
              "navigationInstruction": {
                "maneuver": "STRAIGHT",
                "instructions": "Continue straight onto New York Ave NW\nEntering Maryland"
              },
              "localizedValues": {
                "distance": {
                  "text": "4.8 mi"
                },
                "staticDuration": {
                  "text": "15 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 853,
              "staticDuration": "36s",
              "polyline": {
                "encodedPolyline": "qhplFl~qtMKOe@uCQ{@e@sBy@mCe@qAkAiCeAoBqBuCUYoAsAKMe@c@m@k@w@u@_@a@QOc@c@{AyAw@u@IY"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 38.918650899999996,
                  "longitude": -76.93814689999999
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 38.923446899999995,
                  "longitude": -76.9307503
                }
              },
              "navigationInstruction": {
                "maneuver": "RAMP_LEFT",
                "instructions": "Slight left onto the Balt-Wash Pkwy ramp to Baltimore"
              },
              "localizedValues": {
                "distance": {
                  "text": "0.5 mi"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 29393,
              "staticDuration": "1203s",
              "polyline": {
                "encodedPolyline": "qfqlFdpptMsAcAsAs@?A}@m@wA_AaAo@sA}@eCaBiBkAKKQKgHsE}CsBwBgBi@g@aAeAIKuAmBy@sAUa@{@gBUk@a@eAK[Y}@EMa@uAg@mBoAsEe@aB_AoC[u@g@kAa@u@[g@[i@_@m@]e@_@i@m@s@u@y@u@u@gA}@SO}AcAUM}@c@g@U}@_@cAc@qB{@QK_B}@UMm@c@]Ya@[AAYUy@y@UUQQg@i@Y]WYmBuBkEwEgAaAkA_Ac@]i@_@e@YQICAgBy@sC}@i@OwAYyC]wCI}CDsFReBFgABeCAmBKi@EwCa@_ASuA_@SGi@Qi@Si@SkCsA_EkCa@YwCsBw@i@y@i@e@Yu@a@m@[gCcAmBi@YG_C_@qBQa@CmAEg@AkBIS?eBI{@EoDa@cASUEqA]MCcA[}@[k@S}@a@g@UOI{@c@}@i@CCo@a@s@e@m@c@g@_@a@Ym@e@a@Y{@o@s@e@?AqAy@uBqAuAw@yBeAeAg@QIkEgBg@Sq@[KEaCoAqBoAu@i@qC}B{@w@cCcCOOi@k@_@_@qCmCUSuBcBcDwBKG_D_B{D}AgA]iCu@_EcAICgJcCEAcCu@sAc@{@[kBs@wCmAuAq@aB{@g@Y{@g@iAu@s@g@gBsAcA}@i@g@aB}AiBkB}@cAi@o@k@s@u@aAo@y@a@k@MOi@w@i@y@i@w@e@q@w@oACCeAkBc@{@u@}A_@_AKSmAcDSm@m@wBU{@]wAc@qBu@aEg@sCa@uBSmAWuA[eB_@oBWuAMm@Ie@WgA}@sDi@qBgDsJoAuCyB}EeAkBgAgB{BaDoBeC{BwBaCkB{AcAs@a@q@_@}As@cCgAUIi@SICeAa@i@S[KeA_@u@UmDeAkAYEAk@O{HcBe@Kw@QaKuBsJqB{D{@qJsB{IwBmHqBuBm@sFeBsAc@wN_Fw]iM}Ak@i@S]MKEgCaAaCaAy@[mBw@sCiA]OaBq@uD_BcDuAeAe@aBs@UKwAo@{As@cBu@AAwAo@u@_@}@c@wAo@eCoAiL{FyIsEWMgAm@aAg@a@U{T}Lu@_@mHmDwDcBc@QeAc@q@Y_A]y@[mAg@c@OoBu@gCcAeHoCmBu@oHsCkBs@yDyA_DoA}@_@y@]a@QwB_AkAi@q@[c@Sg@UcAg@iFoCmAo@oGsDsIqF{AeAq@e@e@[k@a@c@[k@a@[U{@m@w@i@YUa@Yg@_@a@[m@c@m@e@a@[i@c@i@c@e@_@g@a@g@a@[W{@q@YUSQ_@[GGy@s@i@c@g@c@}@w@m@k@c@_@USi@g@e@_@k@i@m@k@_A}@WWu@s@s@s@gBeBqBuBUUeEyE{@gAa@i@_BuBwEaHiAeBw@kAACk@{@cCuDiAcBmAkBaGaJiBmCAAMSo@}@sBuCoBkCa@g@aC{C_@e@_BmBqA}AcBoBsAyAq@w@cAeA{DaEuBwBmEoEaFcFcBeB_AaAy@}@cBiB{BeCW[eAoAy@aAe@k@UW_@g@o@y@_@e@KMMOw@aA_AqAuAkBc@m@e@m@S[]e@oAgBe@s@e@s@i@w@a@m@eBqCa@m@i@}@a@o@a@q@AAq@gAi@_A{FmJeDoF]i@_AyAsDsFcGgIm@u@cAsAg@m@OSQSYa@cAoA_@c@g@o@w@cAcEiFoBeCwAmBY]wCaEi@w@]g@S[KM[e@e@q@}AcCg@w@KQg@}@eBoC}@_Bo@iAoC_Fy@uA]q@Wc@s@qA{@{AuAaC_BqC}@{AkCeEcFmHmBiCw@cAq@y@u@_AgAuAyCiDQSuB_Cu@w@qAqAQQwEmEiFmE}HaGyI_GoIeFaE{BqC{Ag@WcKaFe@UoHcDs@[{@]cFsB_Bm@WIk@U_Bk@cA]yAi@gEyA"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 38.923446899999995,
                  "longitude": -76.9307503
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 39.1403987,
                  "longitude": -76.75529499999999
                }
              },
              "navigationInstruction": {
                "maneuver": "MERGE",
                "instructions": "Merge onto Baltimore-Washington Pkwy"
              },
              "localizedValues": {
                "distance": {
                  "text": "18.3 mi"
                },
                "staticDuration": {
                  "text": "20 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 14076,
              "staticDuration": "534s",
              "polyline": {
                "encodedPolyline": "or{mFpgnsMeA_@uBu@{Bu@yAe@eBk@cCw@s@WeAa@MCaBm@mAc@gA_@eA_@kSkHcDwA_CqAwBqAk@_@gBqA{@u@_Aw@{@w@s@s@_@a@eAgA_AcAm@q@a@c@}DkEsA{AoAwAkAqAqAuAq@u@iAoAoBwB}BiCeCmC{@_AsAyAiAoA}AcBg@m@i@k@u@y@o@s@e@i@yGoHsB{BoByBk@m@q@u@iAoAECq@s@iBgBg@g@aB}AkAeAgB_BoCcCmAeAo@k@[Ww@q@yAqAcByAaAy@_BuAcGiFs@o@OMcCuBeCyB{EeEgA_Ay@s@uKmJw@s@gA_AsBgB}AuA_BuAaCsBmD}CsBgBMMqCaCwCgCuLkKw@s@iAcA}AqAgAaAsAkAyBmBmC}BaCuBcA}@cCuBi@c@eB}AGEyCgC{@y@gBcBs@y@cBoBo@w@uByCS[i@{@uAcCo@mAi@gAQ_@KW[u@EMsAeDaB}Ec@{AU{@}@aDkB_HiAyD_AeDgA}DcAsDa@}AGUo@}Bq@eC}@qC]}@o@yAyAwCS]sAsBGGw@cAe@i@uAsAa@]y@q@a@[_@WwB}Ao@m@u@w@u@u@g@m@OQeAsASWOS}@qAo@aAyAwByAwBkAeBiEoGcBeCk@y@uAwBwAcCu@wA_AqBi@wAo@gBYy@e@yAk@{BEQU_AWgA]mAUaAYkAo@gCYiAaAcEWeAMc@[sAi@{Bi@yB_@yAS{@k@}BWaAYoAm@eCgBmHgBgHeAmEgBoH]wAi@uBUaAi@uBOq@cAaEg@uBaA_E_@yAc@eBw@uCOi@i@_Bm@cBACi@uAw@cBMWeAsBy@uAo@eAs@cAgAyAw@_AkAsA[]cB_BoBcBmBqAeBy@o@UeA[gAUUEmBQwHo@i@EeAIw@Gc@EyCU_AI_AIgAI"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 39.1403987,
                  "longitude": -76.75529499999999
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 39.230865099999995,
                  "longitude": -76.6498836
                }
              },
              "navigationInstruction": {
                "maneuver": "NAME_CHANGE",
                "instructions": "Continue onto MD-295 N/Baltimore-Washington Pkwy"
              },
              "localizedValues": {
                "distance": {
                  "text": "8.7 mi"
                },
                "staticDuration": {
                  "text": "9 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 402,
              "staticDuration": "22s",
              "polyline": {
                "encodedPolyline": "}gmnFvtyrMUSc@IEAUOOMa@m@Qi@Mw@@y@?Eb@_Fl@{GC]"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 39.230865099999995,
                  "longitude": -76.6498836
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 39.23131000000001,
                  "longitude": -76.6458376
                }
              },
              "navigationInstruction": {
                "maneuver": "RAMP_RIGHT",
                "instructions": "Take the Harbor Tunnel Thrwy/I-895 N exit\nToll road"
              },
              "localizedValues": {
                "distance": {
                  "text": "0.2 mi"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 16793,
              "staticDuration": "690s",
              "polyline": {
                "encodedPolyline": "ujmnFn{xrMt@kHt@eHXeCHw@RsBr@iHRsBX{CNcBLyANyALqAFi@`@{D`@}DbCiUP_BZ}CLgCDqCGaC?IIuAEk@]iCCKKk@[uAIY_@qAACm@yAg@eAa@u@_AuAEGq@w@WY{@u@qAeAiBwAgAy@{@s@wAgAs@i@eBuAiA{@kA_A_@YcDgC{@q@kA}@eA{@}BiBIGyAsAGIg@i@k@s@MQGIYc@w@mAmAcCACi@oA[_A[}@_@yASy@[iBWaBIu@COCUQ_CEu@Es@SaDOcCIsAKgBYmEGcAIqAIuAMqBCc@E_AIwBEaBCwAG}ECiKAkBA{AA}DCoECuIAcDCmB?_BAs@?aBA{BAaBCiFCcH?uC@kB?qD?a@?Q?UCiFCoA?sAAmBA{BCoBG_CEo@IkAE_@UyAEWk@uBOe@e@kAeAgB{@gAcAcAOM_Aq@e@[mEiCgAo@o@a@[QSMqCcBAA_CaBkCqBiPmJ_PgJePiJaFoCaGcDaIiEkEuCiFkDiBiA_Am@UQMM{@eAgA_By@wAyA_CYg@]k@q@eAU_@o@cA}@oAi@u@[a@_AkA[_@]_@kE{EuJuKuC_DqBqBkAeAMKo@k@iA_AuAeA]WgD}BaBy@y@YcA[eB[cAKa@C_@AeB?mEBo@@cB@qCB_DBwCBqB@k@@oA@Y?iBBsA@q@BkBDK?iDHq@B}O`@W@eFLs@Bs@@kADuFNY@{@@W?uAEi@Eo@GOCkAUc@M]KiAc@MIo@[c@YwCqBe@[u@i@w@k@m@a@_CaBm@c@m@a@c@[gAw@s@g@i@_@y@k@uCqBoBuAo@e@UOe@]iAw@iAy@oA{@mA{@oCmB{AgAeCeBg@_@{@k@?Au@i@oBsAWO}AeAgBgAq@_@wC}A]QoB_AcCkA_Ac@_Ae@uE{BwCuAyBeAqCuAs@]IEeBcAa@Ww@g@y@k@cBqA]YyAoAs@s@QOc@c@a@a@aAiASUa@e@{AoBOSgCyDcCgE{@sAgB}B_AcAi@i@SO{AmASO{DuCyAiAoAcAwCgC_G}FwAsAm@k@_@C"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 39.23131000000001,
                  "longitude": -76.6458376
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 39.3238852,
                  "longitude": -76.5282309
                }
              },
              "navigationInstruction": {
                "maneuver": "MERGE",
                "instructions": "Merge onto I-895 N\nToll road"
              },
              "localizedValues": {
                "distance": {
                  "text": "10.4 mi"
                },
                "staticDuration": {
                  "text": "12 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 78214,
              "staticDuration": "2587s",
              "polyline": {
                "encodedPolyline": "im_oFl|arMaB_BeAeAqAmAgAgAiAiAy@{@sAsAeBgBc@c@gCiCaLgLmDoD}A}Ao@m@qAmAaAaAwByBgD_DUSiByAg@a@{@o@uCqBmDuBWMoCwA_Ae@]Mo@[yEsBeDyA}E{B_B_A_BkA]YcBcBCAoBeCyA_CoAgCeAgCk@{AgAmCMYo@aBy@sBkAyC_BeEa@gAsC_IuAeEk@gBY_AQo@o@yBq@iCmAiF_@eBESu@iD[qAGW}@sCQk@_A{B?Ag@eAy@}AKSeBqCcDeFS]c@u@s@qAc@w@]s@iDgHk@oAaAwB_@}@kDaIYm@}@uBmBuEkBuEIS_A}BmA}Cc@gAIQu@gBUi@Se@g@kAc@_A]u@i@eAa@y@Q]Yk@o@mAg@aAkAwB_AaBw@sAgAmBaAiBUa@}@eBgBsDCIiAcCs@aBc@gAKUsAeDy@uBgAmCKYwAkDcCiG}A{D{AsDiBsEgAmCg@oAqAcDqBcFwBqFiAoC{ByFi@oAKWe@cAy@aBoAcCa@s@Ua@cCsDU[eB{B{C}DeCwCqA{As@y@y@_A{@aAc@e@aBiBcAgAaBeBu@y@yCaDqAwAkDuDaAcA_BgBc@c@iAqAg@k@kCsC{@}@eDoDKM}D_EyC{CwD}Dw@y@iBmBaBgBUYuC_D}A_BsByBy@{@qCuCo@s@mAqAm@m@kDgDcAaAkCwBaBuA{BkBgAaAyE}DkCwBuAkAu@k@k@e@oD{CaC_CaCuCc@m@gA_B_@m@_@o@u@iAQWU[_@k@i@w@eAyAm@}@e@s@i@w@eFqHg@s@i@y@}@qAyAwBwGwJmGkJi@w@e@q@Ya@_KmOeD{EsAmBeBsBcCaCsC_Ci@Yg@YeAo@yBmAcBaA}@e@qAs@yCcBiBcAyEqDsAsAkAuAm@y@q@cAsB}D}AwDi@cBi@iBw@eCqAoEsAmEyDoMk@eBeAcDeA_DgCyGgBiEq@}Ak@qAaC}EqBoDeAgB_DmFuCqEwCkEuAyBu@mA{@qAiEwGi@w@{A_CeA_BsCoEcIcM_CoD_AwAuAuBkAkBiC}DcA{AgAcBmB{CgC{D[e@yCyEeAyBk@oAs@gBUo@M_@m@qBk@yBSaAs@cEYsB]wCImAMqBE_AGyCAqE@mA@}C@cEB{CBeC?_CJwSBgF?}CDkD@_E@gF?qG@qH?cC?_C?sA?{BAm@EcAKqBG_AW_Di@qEQ{@YcBc@oBu@oCa@wAg@aB_AiDYgAwAqE}AgGe@}Ag@eBiAgE_AgDw@sC_BwFg@aB{BaIo@}By@uC[iA}@mCkAoD_@eAu@mB[_Ac@cAUm@wAmDi@kAaAuBm@sAo@wAa@{@e@mAa@u@[q@Yk@[o@sAeC{CaGkDsH{@mBq@{Ak@uAuAgDcCgGg@qAs@iBk@}Au@oB}@eCm@}Ae@oAoAqDi@yAUs@q@qB_@iAu@{BSi@k@gBgCcIo@yBM_@Qm@K[g@eBm@uBcAiD[kAa@wAkAcEw@oCW}@W_Aa@wA{DgNq@aCqBgHqCuJuCgKyByHuEiPc@yAOg@cBkFSm@mFyNKWeAiCiCgFoAyByBiDe@o@cByBiAsAoB{BqB{B}AeBuA_BsB}B}AoBi@s@mB}CKSs@sAi@gA}@wBw@uBkBcFsBsFsCyH}CqIq@iBe@kA]_AaAkCqAqDY}@{@iCcAsDoAyF}@aFaE}U]oBEY{A_HkAkEc@{AcA_Dw@wBa@cAu@iBc@_AM[sAqCm@kAe@}@w@qAg@{@kAiByAwBm@w@{BqCgAoAsAuA[]gF{Es@w@kB_CmAuBmAcCaAqBaBgD{@iBoCwFoBaEqBcEISuAoCwAcCSYaAqAy@_Ak@m@cCuBuGoEyAqAq@w@q@{@o@eA[k@}@oBo@mBK[cB{Gs@uC_AyDeBiH_@}Ak@aCa@yAm@uBu@_CEMy@yBSg@o@{AcAyBWi@cAkBwBiDqAgBo@y@i@o@oC{CIKi@k@kAqAeEoEa@c@kAqAcAgAeBmBeAgAeAiAcAiAm@q@uAyAaAeAw@y@aAgAs@u@w@{@}@cAw@w@i@m@uA{AgAkAcAgA_AcA{AaBq@u@{A_BiBqBqAsAqByBaDkD_GoGi@k@qBuBsDaEaJwJOS}AuBuA_Cy@eBQ_@oAmDGSK[mF{PmBgGyAuEaIcW{@aCi@uA]w@_AwBWg@y@}Ai@eA_A}Aw@oA]i@}AwBqBeCc@e@wA{Am@m@oCcCsB}As@g@kAw@oAu@eAm@{GmDQKsH{DeAk@sAq@eGcDw@e@cBiAkCoBqDcDgBkBa@e@kB{BsAeBqCoDeOuRaC}C}Q_Vw@cAwCeEk@{@oDsFu@kAYe@cBkC_EoGwCsE}DkGkG{JmByCmB{CsCmEcCcDeCuCyCyCkC}B}CiCwAkAQMiA_AyE{DmEsDoAcAiHcGkCgCcCqC{BaDmBcD{@eBi@iA_ByDK[m@eB?Ao@wB_@yAWcA]_Bc@}B[uBQoASgBQcBOwBU_FEwAEmECoAEsGA_AY{^EaFA]M}B[iCc@cCe@qBEKa@sAi@{Ai@{AkH{Sm]ibAm@cB}@iCs@_COk@I]]_BCSUcBI_AQkE?}H?s@DyK@mG@qD@}I@qB@mB@wD?iFAuCEeBEaBOeCY{C?E]kCQiAKk@[gBQy@Ka@_@_BAGo@aC[aAk@cB[w@[y@a@_Ae@eAKSq@qAa@s@_@m@uB{C[c@_BwBMQw@eAuBsCa@i@U]W]cBaCw@qAYc@gBkCs@gAyA{By@oAIMU]gBsCMQoA{BO[MW_@y@]{@a@mA]eAQm@_@}ACOk@}CEQ_@aCo@{De@uCW{AW}A_@aCYeBi@gDwBwMm@qDgC{Oy@aFs@eEQgAk@kCOu@w@}CGSq@_Cs@yBGQkB}Eo@_B{IeT}@yBg@mAqAoDOa@aA}CUw@c@cBk@_Cc@uBUeAs@kEi@cEWyBIy@a@}Dg@uEiEaa@s@}G}@mIWeCmAiLYgCg@yESsBg@yEi@{Eg@_Fq@kGq@wEm@cDEUYmAk@sBoAuDKY_AwBSg@Yk@sAeCiAkByCwEEIiBuC}AcC}AcCaA}AsD{FiAiBsAwBc@q@i@y@qAuB}BoD}@wAs@gA{@sAuAyBmCeE_A{Au@kAa@o@a@q@eA_BuAyBq@gA_BiCkAwB]q@m@oAs@_BCEi@sACGw@uBYy@u@}BSq@_AmDk@cC]eB[aBa@iCM}@a@_DI{@]gEO}BSyDIqBg@kLk@wMI_COcDUmFMcCG{AM{BOwBUaCYaCQ{AWgBEUw@mE_AcEQs@}@aD_@iAs@wBUo@}CsHWm@iGoNuDsIeMoYeDsHsA_DoCkG_BqDcB}D}@qBmBmEa@aAk@oAcB{DoA}CqAmD[{@q@iBw@aCu@}Bs@yBs@wBm@gBiAoDy@eCe@yAm@yBa@{AkAcFq@cDY}AeBaKk@kD}@eFs@kEa@}BSsAWeB?AQcBM}AGoAGcBAsA?}ADsCLiCBYL_BTgBb@sCDUp@wCZiAj@_C`BmG`CkJfDyMl@{Bv@}CNg@`@eBXwAVyAPqA^sDLeCFqB@k@?iBAwAAg@KgCUuCEa@q@}Ga@sDYyCc@aE}@oIw@{Hg@_F]aDc@eEYuC[yC[cDq@iGWiCSgCKcBAIOoDI_DCaAA}B?{BBoCB_AHmC@WB_ARaDL_BPuBRmBb@gDh@gDPaAVoA|@gEbA}EXaB`@cCNiAZqCHu@VcD^aHNyF@eFCkDMcFIeBKcBe@}FC[s@}FCK_BaKa@eCwAwIu@qEm@oD{@sFyA{I[mB_CqN{@uFYqB[aCi@sGU}EKiDCqAA{FLiGNkEV}DLyA^uDHm@j@}DRoAVuAzAoHXwApAqGl@sCl@}C`@oBVqAHg@ZgB\\qBNkA^uCd@mF\\oGDmADaCFmC?QBcCD}CDmFDcDHiI@gAVyUHoG@_A?SNwG@a@XiHLwBHcBRoCRsC`@mETcCv@uHd@yEf@gF~@eJRsBVcC`@cELsAl@cGf@gFdAiKRuBD_@Z{DBk@JoBDsAJ}E?]?kC@o@A[CyBE{AGcBKuBc@sFKaAKqAi@wD}@aFKc@{@eEi@_CUmAq@{Cg@eC"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 39.3238852,
                  "longitude": -76.5282309
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 39.6408632,
                  "longitude": -75.7775647
                }
              },
              "navigationInstruction": {
                "maneuver": "MERGE",
                "instructions": "Merge onto I-95 N\nToll road\nEntering Delaware"
              },
              "localizedValues": {
                "distance": {
                  "text": "48.6 mi"
                },
                "staticDuration": {
                  "text": "43 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 16013,
              "staticDuration": "544s",
              "polyline": {
                "encodedPolyline": "kj}pFvhomMWYo@sCw@_Dq@yCi@}BQ}@u@kD[yAmAyF}C_OMm@mB{KsAcHKg@_@aBYmAYiAi@sBgAcEWaAU}@EQ[_BO{@SoAUkBYoCIeAM}BOiEEmAAkD?aHA{C?gGAeG?iI?aC?kI?oC?{@?eAA{K?oBA{@GsCCy@IqBMmBKuAOgBGw@WcCCMq@yFKu@{@eHScBOmAE]E[i@oEc@qDQsA_@{CyA{LgE_^oB_Qw@yGu@kG_Eo\\}AuM]qCcAgIu@qG_AmH[mBa@_CiAkF_AuD]iA_AwCcAsCc@gAqBoE}A{CuB}DQ[aB}C_@s@e@_AwAeDQc@o@eBY}@eCcHiBaFgByD]q@Wc@OY}@yAGKq@_As@_AqBaCQQYYsBmBeAaAmBeBgDwCiAgA{@aAWYU[u@cAU]U][g@m@_A]m@KSUc@_AoBGOuBiF}D_Ky@wB]{@[w@_@cAaAaCe@iAIQi@oAWg@q@wAS_@S_@o@iAg@y@g@{@kAgBQWYa@s@_AwAgBqAaBGI{AkBiDkE}@iAwBoCwBmCmA_Bw@cAKMg@s@{@oAkAiBS[uC}EUc@eAmBiBqDsAoC}@qBgCgG}AeEo@iBwBwGo@{Bs@eCYeAa@}Ag@uBe@qBc@qBYqAUmACKm@aDk@}Cw@qEs@qDOs@aAuEa@gBi@yBw@{Cw@_DYkAYsA[wAu@iDi@yB_@cBsBsJo@{CuAmGm@sCo@{C[wA_I}^kBuIgBkIgBkIkGuYYoAUkA[sAgAeFo@yCKe@mAsFg@_CcA{Ek@eCAGyBwJu@mD_@cBOs@UgAk@mCo@yC"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 39.6408632,
                  "longitude": -75.7775647
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 39.698111499999996,
                  "longitude": -75.6108642
                }
              },
              "navigationInstruction": {
                "maneuver": "TURN_SLIGHT_LEFT",
                "instructions": "Slight left to stay on I-95 N\nToll road"
              },
              "localizedValues": {
                "distance": {
                  "text": "10.0 mi"
                },
                "staticDuration": {
                  "text": "9 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 10443,
              "staticDuration": "415s",
              "polyline": {
                "encodedPolyline": "ephqFzvnlMBY?OsAgHKq@e@gCQeAO_A[uBk@{De@eDc@cDIm@WmBKs@OsAK}@g@iEOaBIw@E[k@{Fe@{FC]UuCm@mIIsAa@iHMuCAOEwAAoA?YBqC@]PgDZgDNqAToAn@{Cx@uCbAoCnAmCHQtBgD`AwAf@y@Xa@rD{Ff@{@`AmBz@kBRc@l@_Bj@_BlAkEFUt@iDTqAJq@@IJgABo@JgCA_B?]IyAKoAMu@SkAoAkFYuACQUoAEYE]SmBA[GoACy@?uB@uABwCBiB@oCBsBBgDFmE?[L}GJ}EJkG@y@BmCBoDBwBJiJFgDDoBB{@DqBDcCBaAFkCPiGRqJJcFHeEHkEDoBNeJDwCD{BDsBBy@DiBNwCHyAJ_BZsDh@iEBYx@aFnAcGVgAvDePdAoEtB_J`AeEbBeHhA_F`@cBh@yBnAoFjAcFj@cC~@}D`@iBj@}B|@yD@GfAwEv@cDb@kBR_ApAqFfAwEjAcFFUtAaG`AaEt@cDfAsEj@aCt@cDr@yCt@cDXmAf@uBn@mCdAoETaA@C\\uAz@qDj@aCZsALi@b@kBj@cC~@_EVkAVsA"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 39.698111499999996,
                  "longitude": -75.6108642
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 39.680851499999996,
                  "longitude": -75.49590460000002
                }
              },
              "navigationInstruction": {
                "maneuver": "FORK_RIGHT",
                "instructions": "Keep right at the fork to continue on I-295 N, follow signs for NJTurnpike/Del Mem Br/NY-NJ\nEntering New Jersey"
              },
              "localizedValues": {
                "distance": {
                  "text": "6.5 mi"
                },
                "staticDuration": {
                  "text": "7 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 1435,
              "staticDuration": "58s",
              "polyline": {
                "encodedPolyline": "ideqFjhxkMb@aCjAmGp@oDbAqFHg@T}APkAPqABS\\gDJmAJcBJeBDw@@kBJkF?kHMwGCw@ScFEw@OsBOoBWmC"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 39.680851499999996,
                  "longitude": -75.49590460000002
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 39.6794077,
                  "longitude": -75.4795627
                }
              },
              "navigationInstruction": {
                "maneuver": "TURN_LEFT",
                "instructions": "Keep left to continue on US-40 E/NJ Turnpike, follow signs for Atlantic City"
              },
              "localizedValues": {
                "distance": {
                  "text": "0.9 mi"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 2553,
              "staticDuration": "94s",
              "polyline": {
                "encodedPolyline": "i{dqFfbukMKaAOuAScBOsAYgCm@oFWwBUuBYgC]qCu@}GW}Bc@{DIs@Y}Bo@sF[qCW{BUqBUoBe@_Ea@oDUwB[mCW}BOsAOmASmBUuBWsBW{BUyBWwBcDmYAWO{A]uDK_BSoD"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 39.6794077,
                  "longitude": -75.4795627
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 39.6848623,
                  "longitude": -75.4505926
                }
              },
              "navigationInstruction": {
                "maneuver": "NAME_CHANGE",
                "instructions": "Continue onto NJ Tpke/NJ Turnpike"
              },
              "localizedValues": {
                "distance": {
                  "text": "1.6 mi"
                },
                "staticDuration": {
                  "text": "2 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 560,
              "staticDuration": "24s",
              "polyline": {
                "encodedPolyline": "k}eqFdmokMM[q@_IKcAe@cEYcCAI[yBa@oCYeB_@kC"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 39.6848623,
                  "longitude": -75.4505926
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 39.6861653,
                  "longitude": -75.4442827
                }
              },
              "navigationInstruction": {
                "maneuver": "TURN_SLIGHT_LEFT",
                "instructions": "Slight left"
              },
              "localizedValues": {
                "distance": {
                  "text": "0.3 mi"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 75231,
              "staticDuration": "2409s",
              "polyline": {
                "encodedPolyline": "qefqFvenkMw@qHAKWwCUqCS}B{AcQ}AqQKmAS}BUmC[sDIcAQsB]yD[yD_@gEYeD_@qEc@{EKqAMuAUiCm@kHa@oEIiAa@yEO_BI_ACSIu@OyAMeAOcAOiAIs@YqBYkBESOeAMs@]mBOw@_@qBQ{@]gB_@aBQ{@c@sBQu@]}A}@cE_@aBy@{Dg@_Ca@uBeAgFc@uBkA_GYqA_@gBYqAa@qB[{AYoAYyA{@_Ey@wD_FqUsA_Gc@sBc@wBWkAk@qC]}AKk@_ByHm@sCYyAs@eDQu@Q}@EQQu@YsAQw@UgAWiAYoAUgASaAUgAUcAMq@EUWgAWmAUiAKg@Oq@]yA]yAWiA[qA[oA]sASy@U}@Qo@EQU}@YeAU}@WcAU{@CMW}@WeAU{@YiA[gA]sA?AQw@Ou@_@yAu@wCmAuE_AoDqFaToA}EcBwG_@uAWcAqAcFq@gC_AqDi@wBk@uBgAkEiDuMoAaFe@cBy@}Cg@iBuAqEQi@}@qCYw@i@{Ao@gB{@_Ce@sA]aAaJgWcAuCaBsEsAuD_AoCc@kAaFmN_BsEuEwMaC}G[{@c@qAgDiJoDcKu@uBm@cBg@yAc@mA_BqE}AkEg@uAk@}A}B{Fq@_Be@eAi@iAgA}BiA{B]q@Sc@gAqBwAsCo@oAa@s@Yk@k@gAuAoC}EmJaBaDa@w@m@kA}EmJaSa`@c@{@eC{EyPm\\mBwDgAsBuCwFwC{Fg@aAsDiHYk@e@}@{Xsi@yJoRqK{SaB_Du@wAOYi@gAw@yAq@sAw@{AcEaIk@iA[m@}A}Cc@y@u@yAaBaDu@uAq@sAm@kAiAyBe@}@_E{Hs@uAmD}GyBgEe@_A{L}Ug@aAaOoYoIiPkEuIcC_F}B}EqCeGcGiMqJmSaAsBeBuDGKePo]a@y@aFsK{Pq^k@oAeBqD]s@oOi\\gGsMmBaE}FeMoOg\\eMcXmL{V{GwNe@aAaHcOaCeFo@wA}EeK{@kBs@}AkIkQeA{B_AoB_@w@gA_C}@qBgDgI}DmKgB{EUk@e@sAyMa^gGePyEiM[{@kDeJkEkL{BeGQe@cCuG}CmIoCmHi@sAg@uAcAoCe@mAwFiOq@gBu@qBYu@g@uAwFiOeAsC_BgEq@gBwB{FuAuD_CmGc@iAe@oAe@oAq@gBu@qBwC_ImCgHa@gA{Mc^}@}B}@sBgDmHsAkCy@{AWe@u@uAeAgBeAeBmAmBo@aAqIuL{GoJeQiViHcKiFkHs@aA{l@az@wDmFs@gAcCuDaE}GsAgCiBoDk@mAgCuFaBaEm@_Bg@oA_AkCa@qAgAeDcAeDe@gBYaAi@oB_@{Ae@kBk@iCyAcHSiAiAwG]yB]_CUkBYyBo@eGYqCKaAYsCg@cF_@uDWqCW_Ca@gE{@mIa@cESsBa@aESmBSuBI}@[{CYsCOyAQcBa@_E[_D{@{Ig@cFw@wHi@oFSuBoByRGq@aBkPc@oE_BsO_@_E]iDAMeAkKg@iFuBuSg@cFe@{EyCkZMoAa@}DgBsQEc@c@gEIo@Is@kAiJcAkG[kBkBmJe@yBy@kDU_AwB_IcB{FQk@uDkMyH{Ws@aCgBcGYaAu@{BQm@g@uA[{@uAwDoA_Da@_A]w@[s@c@_AyBwEg@cAS_@cEuH_A}AgAgBqAoBQWyBaDm@y@mBgCcAoA_@c@kFaG_BaBsBsBcI{HaBaBcC_CgO}NeAeAoBmBsCqCiAiA_@[mAmAaC}BEEg@e@}@y@uImIYYwHqH}FyFA?sAqAaC_CcF}EsDqD_A}@aVsUqCmC{IsIkAiAkAkAyDuDcC_CiDeDwPmPq@q@cAaAmKeKmBmBkDqDeAkAe@g@eAkAiDaEu@{@{JmMm@u@oDuEyBuCY]cCaD_C}CmF_HeAuAaC_DoBgC}@kAY]cByByBsC}ByCoCoD}@iAyAmBe@o@gAuAiEwFqAaBcC_DkA}AsAeBm@y@y@eAg@q@aBsBcEoFOSeAuA_AkAsBoCsBmCc@i@[c@kCgDyAqBq@}@{@mA{@oASY[a@{@mAEIcAyA]g@aEgGwEcHmAgB}FsIoAmBeBgCQWaB_CYe@y@kAi@w@}G_K_AuAiCyDMQoAkBs@eAiCwDgDaFMQeBcC_ByByC}Dc@m@}EqGwFsH{DiFEGeDmEu@eAyFuHaAsAaEmF{DgFu@cAeAwAcCcDqE_G}C{DeD}DcGeHeAkAaBiBu@y@oCyCmAqA[_@e@g@gAmAmBuBuC_DeCoC{GqHw@{@e@g@mE}EuB_Cm@o@eAmAqAyA{@cAq@y@}@kAa@g@s@}@_@i@_@g@{CoEm@}@_A}AsA{BqBoDyC{FSc@gA_C_@y@w@gBWm@eMqZ}CuHmBuE_@}@aA_CqC_HwBcFeEiJMWuEkJc@y@uDcH_BqC}CgFoAqBgBwC_EuG_FcIiEcHiAkBwA}BcEcHKO_BuCi@aAi@cAo@mAgA}BO[ACw@cByAgDKWs@cBy@wBcAkCwCuIM_@iDgL_@oA{AiFsBcHa@uAOe@Uu@e@_B[gAa@qAAAk@kBq@qB]cAGUQe@_AeC]}@_@cAYq@KYc@eAqAyCoCyFa@y@{DmHIO_EuGMQk@{@]g@o@aAY_@s@aAiA}AeAsA_AkAe@i@e@m@m@q@sAyAa@e@kCoC_E_EIIa@a@Y[iBgBuAwA}E_Fw@y@cAcAq@q@eBeBg@g@c@c@q@s@gBgBcAcAi@k@kAiAe@g@eAeA}C_DoDmD_BaBeMiMaAcA{B}BQQeAeASSqBsBq@o@gGkGkBkBkAkAwAyAcCeCqFsF}MaN[[oCoCiCiCi@k@c@c@sEuE{AyAcAgAwAyA}@aA{AaBs@w@kAuA]a@s@y@eAoAgAuAi@q@e@k@e@m@kA}Ao@{@wAmBiCuDcBgCkG{JoE{Hy@yA_EwH_AmBEKuBmEiAcC}BcF{BcFkFoLiBcEuNq[sBsEi@kAyAcD}@qBoGoNw@eB_AsB{BuEw@{A{@eBeCsEsBuDQY_BoCyC_FsBaD_EaG_AsA}@qAa@m@a@k@}BiDgA}A_AuAaBaCgBgC}CqEgBkCcBcC{AyBcBeCcDyEuAsBgEgGeG}IgA_BIMw@kAkAiBs@eA{@qAy@kAi@{@o@}@a@m@g@s@i@w@y@mAw@iAaAuAo@aAk@y@o@aAo@_Am@{@{@oA{@oA{@qAiAcBoAkBgBgC"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 39.6861653,
                  "longitude": -75.4442827
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.0792754,
                  "longitude": -74.7489011
                }
              },
              "navigationInstruction": {
                "maneuver": "MERGE",
                "instructions": "Merge onto NJ Tpke\nToll road"
              },
              "localizedValues": {
                "distance": {
                  "text": "46.7 mi"
                },
                "staticDuration": {
                  "text": "40 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 3508,
              "staticDuration": "108s",
              "polyline": {
                "encodedPolyline": "o~rsFrkfgMUKsC_EyAqBiA{AU]yC}D{@iAaDcEa@i@o@w@mA}AoA{A}E}FoA{Ac@g@_DoDqC}CeDqDkDqDo@q@MKq@s@mCoCgEgEyAwAoBoBiAgAs@s@k@k@k@k@{@{@kBiBY[SQq@q@iAgAqAoAg@i@mAkAaAaAeAeA_A_AcAaAs@s@gCeCuBwBeBcB}@{@yA{AiCeC{A}Ak@k@GEW[iAiAaB}A}@}@MMe@e@g@g@gAiA"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.0792754,
                  "longitude": -74.7489011
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.10375030000001,
                  "longitude": -74.7229645
                }
              },
              "navigationInstruction": {
                "maneuver": "TURN_SLIGHT_LEFT",
                "instructions": "Slight left to stay on NJ Tpke (signs for New Jersey Tpke)\nToll road"
              },
              "localizedValues": {
                "distance": {
                  "text": "2.2 mi"
                },
                "staticDuration": {
                  "text": "2 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 84719,
              "staticDuration": "2716s",
              "polyline": {
                "encodedPolyline": "mwwsFniagMq@o@g@e@qAsAqAoA{@{@u@s@s@u@}@{@s@q@s@s@y@y@i@i@_@_@uDsDeCeC}@}@oCqCcCgCq@s@QSiBoBaAeAw@y@s@w@cAgA}BgCmGkHg@m@sA}A}AkBa@e@cAoAiAuAgC_DOSq@y@u@aAg@m@aBuBi@m@kBgCo@}@cCcDiA}A{@iA_EqFaAqAs@aAyCaEsBoCgBaCeB_CwFuHiA}AaAqAkA_BsFqHaAqAy@kAoAcBu@cAeDmEaAqA}AwBmDyEgNcR_@g@}CgEgDoEgM}Py@gAeAwAkBgCwBuCe@o@o@{@w@eAsO}ScCcDyCaEuBsCcF{GaB{BeAwAgCiDyKcOy@iAsAgBuAkBsIkLoL{OKO}F}HoNoRgAyAm@{@g@s@qEgGiBcCeAwA}GgJoLcPoBqC{AyB{AcCiC_EcC_EmEqH}AoCwAiCcAiB{@}AaAmBy@_B_EcIkAcCaCgFuCiGc@}@g@iAaFoK{AcDqCcGwA}C}ImRoBeE_AqBa@}@cAwBcE{IaAwB_C_FoCcGaD}Gi@iAyAcDuA{CeBqDo@uAa@}@i@iAq@sAg@iAo@qA}@oBy@kB[s@gCoFWi@o@wAmAgCoBiEsAsCiB{DqBkEk@gAqDiHy@wAgCmEGKcBqCy@uAwA}B_A}A{@wAqEqHq@gA{@uAcAaBeAeB}BuD?AaA_Bc@q@iHsLoAoBgBwCiCgEYe@a@q@kAiBoBeDcXqc@iI_NuA{BuKmQeJiOeDoFoBcDyAaCg@{@y@sAm@_AoEmHcR{ZWc@CC_e@kv@eCaEwDiG_JeOkCwEAAeAoB_BcDm@kA_@{@gSwb@g@eAi@kAe@aAKWcBmDeCmFyE_KcM_Xo@wAqCaGcBoDsCcGkDsGuDgGyDuFQWcAsAsAcB{DoEkCoCy@w@aA_AiC{BuEqDkFmDoF_D}C_B}As@o@YaCaA}FsBoF}A_Be@eCq@aAYoF{AoDcA{JqC{NaEiBg@}FaBkGeBcEiAg@OqA_@k@OiBi@}@WgBg@SI_HwBgDiA_FcBaA]}@YgA_@gC{@o@UcQ_Gi@ScFcBkBo@gS}GyUaIcA_@wN}E_A[sBq@eH_CeJcDgC{@oFeB}CcAkTiHsIuCuVgIqIoCoC_AkEwAwBu@gC}@qCeAkKyD}CkAoDsAePeG_GwBCA[KiH_C}GmBiA]oCs@iEgA_FsAyDgAyDmAiA_@eC}@{EaBwAg@eMmEuE_BcKmDef@uPcBk@gIsCeDkAqFkB}DuAaBk@YKyEaByCeAeEyAkC}@_HaC}DuAeC}@y@YwAe@q@UqAe@cFgBu@Us@WyAi@a@OcCy@gDiAs@WaA[mBo@uBq@}Ag@gBk@s@SA?qAa@aA[kCw@yH_CyAc@_@Mw@UkCy@yBq@kDeAyIkC_Cs@eDcAkCy@oBk@qC{@cCu@eEoA}Ae@sDiA}DmA}Bq@s@UeEoAqFcBmEsAiDcAeA]wDiAeGkB}C_AgEqAwLsDoIgCqBm@uDkAgA[yDkAwEwAyAc@qC{@sDiA_D_AiBk@yAc@mAa@eBg@cCu@gBk@_@KqA]iKuCu@SwBk@cBe@gEiAkEgAgEiA}Cw@cAYqA]_@Ks@Qe@Mi@MmA]s@Sw@UqAa@}@YkC{@}@[{F{BIEuAk@w@]kD{AeCgAa@Se@UmAk@qCwAaAg@eB_Ay@c@wBkAmBgACAaAk@}@k@y@e@aBeAsBoAAAiCcBcEqCOK}KgI_JwGwB_BeGoEcJwGkKcH_@U_C}AkD{BcK{GuCmBsA{@cIkFs@c@e@[gAo@{@i@}A{@mBeAkG_DeDaBmAm@gG{CuGcDaCmAuDiBgFgCsIiEyBgA}NkHeAi@c@UmDeBeEuByBgAmHqD{Aw@mOyHuAq@wBgAqEaCsGiDiB_AyC_BgGcDkBaAoBcA[QoAm@cB}@}A{@}@e@wBiAoAs@e@W_@WkAu@e@]QO}GcF_D_CqByAOKuBuA}AcAi@_@{GiEgBiA_CyAcBgAuA}@oCeBuCmBwFcEsDyCe@a@k@g@oAkAcBaBMM}@}@qD{D{AcBcAoAyAaByDoEsA_BmDcEkGkHy@_AiBuBsA}AkDaE_EwEy@_A{@aAaBoBg@k@}AgB{AgBsBaCmGmHqEkFgCyCmT}V[]_EyEw@}@eCuCiFeGcDuDCEmC_DkC}CeKsLsA{AY_@qA{AkAyAeCaDeDwEYe@yA{By@qAe@y@u@mAu@uA{@}AYk@mCoFk@mAOYc@cAsByEmA_DKYw@uBQe@wBqGe@_Be@}A_@oA[kAeBmGi@kB_AgDq@_CeAuDe@cBOo@W{@{E{P{AkFgGqSY{@Uq@gAeDu@wBw@wBo@_BgC}FaAsBm@mA[k@m@kAcBaDw@uAgAoBq@iAoAuB{AiCq@kAYe@c@s@}@yAwAcC{@wAeAeBo@gAo@gAcAeB[k@e@y@GKeAmBk@gAk@iA{A}Ck@oAwAeD]w@c@eA_@_AYu@cBqEGOc@qAc@uAk@eBy@mCe@}Ac@_Bc@aBi@wBi@_CYoAq@_D[yAYqAa@sBs@iDG_@i@}CYyAQeAe@}C]cCIu@_@wC]cDIaAu@iJ_@kFMaB[iFQoCKuAI}AO}BS}CQcCyAsRYsDs@gJ_@}DAMUwBW}By@uG[uB?AUyAuAeI]iBWoA]aBCQYmAWiA_@{As@wC}@kDo@yBk@mB[aAk@eB}B}Ge@kAa@eA_@aAQc@c@eA}AqD{@iBaAsBg@eAu@wAiAyBiAuBq@qA_AeB{AsCoAeCe@{@eHaNmBoDw@wAwBsDm@cAk@}@iBsCqEkGoAcBsAaBkByBoBwBoFqFiAeAeC}B}CuC{@w@u@q@k@i@yFkFcFuEe@c@_Ay@o@m@eAaAoBiBwCoC_EsDu@q@s@q@wAqAkBeBgBaBcB}AeAaAkG{F_HmGoDeDwCmCiAcAqAkAKIwAmAiCsBGGs@i@_BqAkBuAq@g@u@i@WQw@i@gAu@{E_D{BsAsAw@mC}Au@c@s@c@yGuDi@[iGmDsDuBoDqB_B}@WMiEyBsLeGOGuBgAqAu@iBgAg@[QK_Ak@c@YqFeDwBoAeC{Aq@_@CAsH{Di@WaCoAy@c@qBeAyBiAoAo@y@a@wIqEuBeAkCsAgCqAaNeHgCqAwBgAmCwAsCwA_By@wEaCuFsCaCoA{IsEaHoDeG}C_RqJUKaEsBuAs@eB{@OI}Aw@}C}A{H}DgB}@oAs@gAk@w@a@sBiAyBkA_CqAcHwDmBcAqBcA{@e@}C_BeB}@uAs@kAm@cB{@yBiAuAu@aAe@gAi@iDgBaAg@iAm@mE{BqAq@_Ac@yC}AiB_As@_@eAi@aAg@eAi@WMkAi@wB_AQIqBy@_CcAi@Wg@Qa@S}@c@aAi@QKyAcAu@i@oB_Ba@a@iAkAg@k@aAkAe@o@W]OSaA{A[g@c@y@a@s@Ug@uBuEeAaC{@kBe@gAs@{Ag@gA_@{@Ui@e@cAa@_A_@{@q@yAg@gA_@y@y@iB]w@y@kBQa@sAkCu@qAo@cAo@}@W]_@g@QQkAsA]]]]m@k@q@k@m@e@u@i@_@WuCeBkAs@mAs@MIcAm@o@_@_CuAkBiAsBoA}@g@i@]sBoAOKsCmBiAw@sB}AwAiAk@e@a@]wAoAuBkBIKaFsEiB_BmJwIuBoByCoCkCcCeB_BaCyBwAqAoEaEwAoA{AqAyDqCcLgH{JgGkEmCwCgBmPcKyJcGiNsIkBkAcGuDuHaFgG_EwAaAyFuDqBqAuA}@m@_@}@i@uEkCsC{A"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.10375030000001,
                  "longitude": -74.7229645
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.699146,
                  "longitude": -74.15582630000002
                }
              },
              "navigationInstruction": {
                "maneuver": "NAME_CHANGE",
                "instructions": "Continue onto I-95 N/NJ Tpke\nToll road"
              },
              "localizedValues": {
                "distance": {
                  "text": "52.6 mi"
                },
                "staticDuration": {
                  "text": "45 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 13450,
              "staticDuration": "644s",
              "polyline": {
                "encodedPolyline": "u`lwF|prcMK[wDyBg@YwAo@kAi@aBw@_Bs@kAk@eAaAg@k@{@_AsAuAMKIQ_BqAg@]sDcCGE]c@CISo@AOAk@BSJy@BQvAkGtAgF@YxAaE`AkChBgFl@aB~@{C^uAr@yCDQnAeFzAkG|AkHTgAP_ApAeGlA_GdAgFvAcHvK}h@p@iDJg@Jc@Lk@x@}DLm@|@cEp@eDTiAXsA`@qB^gBTeA~@qEh@kCR_ATmAd@}BLk@h@kCj@mCf@cCb@uBZ}AZyAZyAj@qCt@mDDYXqA\\aB\\aBj@oC\\eBd@yB`@oBVeA@IVaAH[ZgA`@kAf@qADKpAkCr@mAl@_ABAv@gApAcBn@y@jA{AfAwAjDuEr@iAJOHQ^{@Na@Xy@Lc@^gBFYVwBBUJgBBo@@uB?e@CgACi@QsBI_AIg@SyAKe@q@gD_@uAg@eBMa@aAoC_@_As@}AeBgD{AcCQWqAeBu@aAi@k@e@e@cCeCq@s@q@q@c@c@QQOOSS}@_Am@m@wAyAcAcAqCsC{B{B_AaAqCuCOQ{@cAgAwAU[Wa@_A{AMSu@sAc@}@_AuB[y@Um@M]M_@e@uA_@sA]sAKa@Ke@[uAWqAWsAWsAOq@ESEY_@eBS_A]uA_@oASo@_@gA[{@GQ[s@[s@Qa@OY[m@We@]m@Ye@{AwBEGMQeAoAe@g@[[mAkAsAsAqAoAi@i@qBqBQSa@c@OUi@y@g@u@m@iA[s@yAoD_@{@s@oBm@yAy@mBe@iA}@uA_@w@u@_BQc@{AwD{CwH_@y@_@w@e@y@}@kAcAcAq@e@WOqAo@UI}@Y[GoB[iBIc@@q@B}AVk@P{@\\cBt@k@XuDjB_A`@c@LmAZiBXkB?]AkCSSEwBYOCoCo@m@M_Ba@i@M_Bc@mBg@eFoA{Cw@cCm@KCYIqA[w@Sa@K_ASuA_@aAWyA]wDaAgBc@sA]k@QeBs@aAi@m@g@IIc@g@KO_@y@Su@O}@IoA?qCBiC@}@?AJcBF_BFwA?{@D}@NmCNcBDq@"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.699146,
                  "longitude": -74.15582630000002
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.730462,
                  "longitude": -74.0446817
                }
              },
              "navigationInstruction": {
                "maneuver": "RAMP_RIGHT",
                "instructions": "Take exit 14-14A-14B-14C to merge onto I-78 E/New Jersey Tpke Newark Bay Ext toward Holland Tunl\nToll road"
              },
              "localizedValues": {
                "distance": {
                  "text": "8.4 mi"
                },
                "staticDuration": {
                  "text": "11 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 319,
              "staticDuration": "66s",
              "polyline": {
                "encodedPolyline": "kdrwFfz|bMBU@e@CQFmABo@JiCBc@FaB@O@OBm@DaABo@Dm@Bc@"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.730462,
                  "longitude": -74.0446817
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.7301326,
                  "longitude": -74.0409322
                }
              },
              "navigationInstruction": {
                "maneuver": "STRAIGHT",
                "instructions": "Continue straight onto 12th St"
              },
              "localizedValues": {
                "distance": {
                  "text": "0.2 mi"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 104,
              "staticDuration": "19s",
              "polyline": {
                "encodedPolyline": "ibrwFxb|bML]@KDaAPaC"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.7301326,
                  "longitude": -74.0409322
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.7299344,
                  "longitude": -74.03974339999999
                }
              },
              "navigationInstruction": {
                "maneuver": "TURN_SLIGHT_RIGHT",
                "instructions": "Slight right to stay on 12th St"
              },
              "localizedValues": {
                "distance": {
                  "text": "341 ft"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 3337,
              "staticDuration": "286s",
              "polyline": {
                "encodedPolyline": "aarwFj{{bMEIFmAJeBBi@Be@@aABq@BqAAwAEWBWH}AHe@JgAx@yFtAyJRyATmEjAyXF}A@WFo@VqCh@{FDs@Da@z@cKrC}Yb@mFBk@VwFTuFFqANkCTgBXqAb@qAb@{@pAmBh@}@n@eAv@kA`BkCpAgBp@o@nCiELQRO@?b@In@BHBZNTXL\\@LBH?`@@~@Pj@DLTV\\HZAHELKHIP[@AFa@?MAKIg@MWIG"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.7299344,
                  "longitude": -74.03974339999999
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.7209838,
                  "longitude": -74.00704929999999
                }
              },
              "navigationInstruction": {
                "maneuver": "NAME_CHANGE",
                "instructions": "Continue onto I-78 E/Holland Tunnel\nContinue to follow I-78 E\nToll road\nEntering New York"
              },
              "localizedValues": {
                "distance": {
                  "text": "2.1 mi"
                },
                "staticDuration": {
                  "text": "5 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 47,
              "staticDuration": "14s",
              "polyline": {
                "encodedPolyline": "cipwF`oubMC]U_@CQ?Q"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.7209838,
                  "longitude": -74.00704929999999
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.721130699999996,
                  "longitude": -74.0065573
                }
              },
              "navigationInstruction": {
                "maneuver": "RAMP_RIGHT",
                "instructions": "Take exit 4 toward Downtown"
              },
              "localizedValues": {
                "distance": {
                  "text": "154 ft"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 320,
              "staticDuration": "75s",
              "polyline": {
                "encodedPolyline": "ajpwF~kubM\\Db@Dh@F\\FtALj@Fz@Jl@FTBNDpANhAL"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.721130699999996,
                  "longitude": -74.0065573
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.718287499999995,
                  "longitude": -74.0071071
                }
              },
              "navigationInstruction": {
                "maneuver": "TURN_RIGHT",
                "instructions": "Turn right onto Varick St"
              },
              "localizedValues": {
                "distance": {
                  "text": "0.2 mi"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 432,
              "staticDuration": "100s",
              "polyline": {
                "encodedPolyline": "ixowFloubMJ?`@Xj@b@^XjBrAx@h@p@f@pBxAn@f@t@f@JTx@h@h@b@"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.718287499999995,
                  "longitude": -74.0071071
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.7149632,
                  "longitude": -74.0097261
                }
              },
              "navigationInstruction": {
                "maneuver": "TURN_SLIGHT_RIGHT",
                "instructions": "Slight right onto W Broadway"
              },
              "localizedValues": {
                "distance": {
                  "text": "0.3 mi"
                },
                "staticDuration": {
                  "text": "2 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 291,
              "staticDuration": "95s",
              "polyline": {
                "encodedPolyline": "ocowFx_vbMpA}DPg@Tc@`BuEp@oB"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.7149632,
                  "longitude": -74.0097261
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.7136077,
                  "longitude": -74.0067704
                }
              },
              "navigationInstruction": {
                "maneuver": "TURN_LEFT",
                "instructions": "Turn left onto Warren St"
              },
              "localizedValues": {
                "distance": {
                  "text": "0.2 mi"
                },
                "staticDuration": {
                  "text": "2 mins"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 75,
              "staticDuration": "30s",
              "polyline": {
                "encodedPolyline": "a{nwFhmubMpB~A"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.7136077,
                  "longitude": -74.0067704
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.7130382,
                  "longitude": -74.0072501
                }
              },
              "navigationInstruction": {
                "maneuver": "TURN_RIGHT",
                "instructions": "Turn right onto Broadway/Canyon of Heroes"
              },
              "localizedValues": {
                "distance": {
                  "text": "246 ft"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            },
            {
              "distanceMeters": 70,
              "staticDuration": "20s",
              "polyline": {
                "encodedPolyline": "ownwFhpubMPUl@aBFM"
              },
              "startLocation": {
                "latLng": {
                  "latitude": 40.7130382,
                  "longitude": -74.0072501
                }
              },
              "endLocation": {
                "latLng": {
                  "latitude": 40.7126819,
                  "longitude": -74.006577
                }
              },
              "navigationInstruction": {
                "maneuver": "TURN_LEFT",
                "instructions": "Turn left\nPartial restricted usage road"
              },
              "localizedValues": {
                "distance": {
                  "text": "230 ft"
                },
                "staticDuration": {
                  "text": "1 min"
                }
              },
              "travelMode": "DRIVE"
            }
          ],
          "localizedValues": {
            "distance": {
              "text": "225 mi"
            },
            "duration": {
              "text": "3 hours 54 mins"
            },
            "staticDuration": {
              "text": "3 hours 54 mins"
            }
          }
        }
      ],
      "distanceMeters": 361714,
      "duration": "14016s",
      "staticDuration": "14016s",
      "polyline": {
        "encodedPolyline": "y`nlFtgeuMTW@EBI?s@AYAGD_@J_AJw@BKDIP}@`@gANe@Li@ZmAl@iCj@}BXkAbAaEvA}FHYPu@EKNm@Ni@Ps@r@yCLa@VmALc@Rs@ZsABMH[^{A^cBFSH_@f@qBT}@FUF[?YAyA?I@s@?wD?]DO@]Cm@E[oBgIeAaESy@Qu@yAcG_@{A_@yAOy@o@}Ba@_BKe@]uAI[m@aCm@aCU_AMk@_AqDkAyEEQg@oBI]Ie@AIQk@WcAsBqIMi@U_A_@}Ac@aB}@sDMk@mAaFeAeEQu@c@eBy@iDe@gBYi@kAmFU{@[oACIeAgE}@qDq@kCWaA[uAkAuEIYAICEAGAGEQEMIy@[qAe@iBg@sBMc@Mk@q@qCu@aDGYKc@WeAQs@_@wAGYqCaLa@_B{AiGw@aDCOk@yB_@}AYgAIa@Kc@Mm@E]Iw@Cy@Cq@?QAmA?[?s@Ay@As@?wCCgB?YCoDAiDAiB?uA?a@@s@?M@}@?u@?a@AkBAe@Ao@?q@Ag@AqAC{BEmF?UD_DNsJB_AToHNeFFsDDgBFuEJqFDeC@yAAqACw@SaBG_@G[w@cC_BaEsCkHm@eB[eAUiAKq@IkAI{ACuCHaCj@_GbA{Kp@yHb@cFL_BJ_F?iCAk@E{ACo@KkB{@}Ho@{EKOe@uCQ{@e@sBy@mCe@qAkAiCeAoBqBuCUYoAsAKMe@c@m@k@w@u@_@a@QOc@c@{AyAw@u@IYsAcAsAs@?A}@m@wA_AaAo@sA}@eCaBiBkAKKQKgHsE}CsBwBgBi@g@aAeAIKuAmBy@sAUa@{@gBUk@a@eAK[Y}@EMa@uAg@mBoAsEe@aB_AoC[u@g@kAa@u@[g@[i@_@m@]e@_@i@m@s@u@y@u@u@gA}@SO}AcAUM}@c@g@U}@_@cAc@qB{@QK_B}@UMm@c@]Ya@[AAYUy@y@UUQQg@i@Y]WYmBuBkEwEgAaAkA_Ac@]i@_@e@YQICAgBy@sC}@i@OwAYyC]wCI}CDsFReBFgABeCAmBKi@EwCa@_ASuA_@SGi@Qi@Si@SkCsA_EkCa@YwCsBw@i@y@i@e@Yu@a@m@[gCcAmBi@YG_C_@qBQa@CmAEg@AkBIS?eBI{@EoDa@cASUEqA]MCcA[}@[k@S}@a@g@UOI{@c@}@i@CCo@a@s@e@m@c@g@_@a@Ym@e@a@Y{@o@s@e@?AqAy@uBqAuAw@yBeAeAg@QIkEgBg@Sq@[KEaCoAqBoAu@i@qC}B{@w@cCcCOOi@k@_@_@qCmCUSuBcBcDwBKG_D_B{D}AgA]iCu@_EcAICgJcCEAcCu@sAc@{@[kBs@wCmAuAq@aB{@g@Y{@g@iAu@s@g@gBsAcA}@i@g@aB}AiBkB}@cAi@o@k@s@u@aAo@y@a@k@MOi@w@i@y@i@w@e@q@w@oACCeAkBc@{@u@}A_@_AKSmAcDSm@m@wBU{@]wAc@qBu@aEg@sCa@uBSmAWuA[eB_@oBWuAMm@Ie@WgA}@sDi@qBgDsJoAuCyB}EeAkBgAgB{BaDoBeC{BwBaCkB{AcAs@a@q@_@}As@cCgAUIi@SICeAa@i@S[KeA_@u@UmDeAkAYEAk@O{HcBe@Kw@QaKuBsJqB{D{@qJsB{IwBmHqBuBm@sFeBsAc@wN_Fw]iM}Ak@i@S]MKEgCaAaCaAy@[mBw@sCiA]OaBq@uD_BcDuAeAe@aBs@UKwAo@{As@cBu@AAwAo@u@_@}@c@wAo@eCoAiL{FyIsEWMgAm@aAg@a@U{T}Lu@_@mHmDwDcBc@QeAc@q@Y_A]y@[mAg@c@OoBu@gCcAeHoCmBu@oHsCkBs@yDyA_DoA}@_@y@]a@QwB_AkAi@q@[c@Sg@UcAg@iFoCmAo@oGsDsIqF{AeAq@e@e@[k@a@c@[k@a@[U{@m@w@i@YUa@Yg@_@a@[m@c@m@e@a@[i@c@i@c@e@_@g@a@g@a@[W{@q@YUSQ_@[GGy@s@i@c@g@c@}@w@m@k@c@_@USi@g@e@_@k@i@m@k@_A}@WWu@s@s@s@gBeBqBuBUUeEyE{@gAa@i@_BuBwEaHiAeBw@kAACk@{@cCuDiAcBmAkBaGaJiBmCAAMSo@}@sBuCoBkCa@g@aC{C_@e@_BmBqA}AcBoBsAyAq@w@cAeA{DaEuBwBmEoEaFcFcBeB_AaAy@}@cBiB{BeCW[eAoAy@aAe@k@UW_@g@o@y@_@e@KMMOw@aA_AqAuAkBc@m@e@m@S[]e@oAgBe@s@e@s@i@w@a@m@eBqCa@m@i@}@a@o@a@q@AAq@gAi@_A{FmJeDoF]i@_AyAsDsFcGgIm@u@cAsAg@m@OSQSYa@cAoA_@c@g@o@w@cAcEiFoBeCwAmBY]wCaEi@w@]g@S[KM[e@e@q@}AcCg@w@KQg@}@eBoC}@_Bo@iAoC_Fy@uA]q@Wc@s@qA{@{AuAaC_BqC}@{AkCeEcFmHmBiCw@cAq@y@u@_AgAuAyCiDQSuB_Cu@w@qAqAQQwEmEiFmE}HaGyI_GoIeFaE{BqC{Ag@WcKaFe@UoHcDs@[{@]cFsB_Bm@WIk@U_Bk@cA]yAi@gEyAeA_@uBu@{Bu@yAe@eBk@cCw@s@WeAa@MCaBm@mAc@gA_@eA_@kSkHcDwA_CqAwBqAk@_@gBqA{@u@_Aw@{@w@s@s@_@a@eAgA_AcAm@q@a@c@}DkEsA{AoAwAkAqAqAuAq@u@iAoAoBwB}BiCeCmC{@_AsAyAiAoA}AcBg@m@i@k@u@y@o@s@e@i@yGoHsB{BoByBk@m@q@u@iAoAECq@s@iBgBg@g@aB}AkAeAgB_BoCcCmAeAo@k@[Ww@q@yAqAcByAaAy@_BuAcGiFs@o@OMcCuBeCyB{EeEgA_Ay@s@uKmJw@s@gA_AsBgB}AuA_BuAaCsBmD}CsBgBMMqCaCwCgCuLkKw@s@iAcA}AqAgAaAsAkAyBmBmC}BaCuBcA}@cCuBi@c@eB}AGEyCgC{@y@gBcBs@y@cBoBo@w@uByCS[i@{@uAcCo@mAi@gAQ_@KW[u@EMsAeDaB}Ec@{AU{@}@aDkB_HiAyD_AeDgA}DcAsDa@}AGUo@}Bq@eC}@qC]}@o@yAyAwCS]sAsBGGw@cAe@i@uAsAa@]y@q@a@[_@WwB}Ao@m@u@w@u@u@g@m@OQeAsASWOS}@qAo@aAyAwByAwBkAeBiEoGcBeCk@y@uAwBwAcCu@wA_AqBi@wAo@gBYy@e@yAk@{BEQU_AWgA]mAUaAYkAo@gCYiAaAcEWeAMc@[sAi@{Bi@yB_@yAS{@k@}BWaAYoAm@eCgBmHgBgHeAmEgBoH]wAi@uBUaAi@uBOq@cAaEg@uBaA_E_@yAc@eBw@uCOi@i@_Bm@cBACi@uAw@cBMWeAsBy@uAo@eAs@cAgAyAw@_AkAsA[]cB_BoBcBmBqAeBy@o@UeA[gAUUEmBQwHo@i@EeAIw@Gc@EyCU_AI_AIgAIUSc@IEAUOOMa@m@Qi@Mw@@y@?Eb@_Fl@{GC]t@kHt@eHXeCHw@RsBr@iHRsBX{CNcBLyANyALqAFi@`@{D`@}DbCiUP_BZ}CLgCDqCGaC?IIuAEk@]iCCKKk@[uAIY_@qAACm@yAg@eAa@u@_AuAEGq@w@WY{@u@qAeAiBwAgAy@{@s@wAgAs@i@eBuAiA{@kA_A_@YcDgC{@q@kA}@eA{@}BiBIGyAsAGIg@i@k@s@MQGIYc@w@mAmAcCACi@oA[_A[}@_@yASy@[iBWaBIu@COCUQ_CEu@Es@SaDOcCIsAKgBYmEGcAIqAIuAMqBCc@E_AIwBEaBCwAG}ECiKAkBA{AA}DCoECuIAcDCmB?_BAs@?aBA{BAaBCiFCcH?uC@kB?qD?a@?Q?UCiFCoA?sAAmBA{BCoBG_CEo@IkAE_@UyAEWk@uBOe@e@kAeAgB{@gAcAcAOM_Aq@e@[mEiCgAo@o@a@[QSMqCcBAA_CaBkCqBiPmJ_PgJePiJaFoCaGcDaIiEkEuCiFkDiBiA_Am@UQMM{@eAgA_By@wAyA_CYg@]k@q@eAU_@o@cA}@oAi@u@[a@_AkA[_@]_@kE{EuJuKuC_DqBqBkAeAMKo@k@iA_AuAeA]WgD}BaBy@y@YcA[eB[cAKa@C_@AeB?mEBo@@cB@qCB_DBwCBqB@k@@oA@Y?iBBsA@q@BkBDK?iDHq@B}O`@W@eFLs@Bs@@kADuFNY@{@@W?uAEi@Eo@GOCkAUc@M]KiAc@MIo@[c@YwCqBe@[u@i@w@k@m@a@_CaBm@c@m@a@c@[gAw@s@g@i@_@y@k@uCqBoBuAo@e@UOe@]iAw@iAy@oA{@mA{@oCmB{AgAeCeBg@_@{@k@?Au@i@oBsAWO}AeAgBgAq@_@wC}A]QoB_AcCkA_Ac@_Ae@uE{BwCuAyBeAqCuAs@]IEeBcAa@Ww@g@y@k@cBqA]YyAoAs@s@QOc@c@a@a@aAiASUa@e@{AoBOSgCyDcCgE{@sAgB}B_AcAi@i@SO{AmASO{DuCyAiAoAcAwCgC_G}FwAsAm@k@_@CaB_BeAeAqAmAgAgAiAiAy@{@sAsAeBgBc@c@gCiCaLgLmDoD}A}Ao@m@qAmAaAaAwByBgD_DUSiByAg@a@{@o@uCqBmDuBWMoCwA_Ae@]Mo@[yEsBeDyA}E{B_B_A_BkA]YcBcBCAoBeCyA_CoAgCeAgCk@{AgAmCMYo@aBy@sBkAyC_BeEa@gAsC_IuAeEk@gBY_AQo@o@yBq@iCmAiF_@eBESu@iD[qAGW}@sCQk@_A{B?Ag@eAy@}AKSeBqCcDeFS]c@u@s@qAc@w@]s@iDgHk@oAaAwB_@}@kDaIYm@}@uBmBuEkBuEIS_A}BmA}Cc@gAIQu@gBUi@Se@g@kAc@_A]u@i@eAa@y@Q]Yk@o@mAg@aAkAwB_AaBw@sAgAmBaAiBUa@}@eBgBsDCIiAcCs@aBc@gAKUsAeDy@uBgAmCKYwAkDcCiG}A{D{AsDiBsEgAmCg@oAqAcDqBcFwBqFiAoC{ByFi@oAKWe@cAy@aBoAcCa@s@Ua@cCsDU[eB{B{C}DeCwCqA{As@y@y@_A{@aAc@e@aBiBcAgAaBeBu@y@yCaDqAwAkDuDaAcA_BgBc@c@iAqAg@k@kCsC{@}@eDoDKM}D_EyC{CwD}Dw@y@iBmBaBgBUYuC_D}A_BsByBy@{@qCuCo@s@mAqAm@m@kDgDcAaAkCwBaBuA{BkBgAaAyE}DkCwBuAkAu@k@k@e@oD{CaC_CaCuCc@m@gA_B_@m@_@o@u@iAQWU[_@k@i@w@eAyAm@}@e@s@i@w@eFqHg@s@i@y@}@qAyAwBwGwJmGkJi@w@e@q@Ya@_KmOeD{EsAmBeBsBcCaCsC_Ci@Yg@YeAo@yBmAcBaA}@e@qAs@yCcBiBcAyEqDsAsAkAuAm@y@q@cAsB}D}AwDi@cBi@iBw@eCqAoEsAmEyDoMk@eBeAcDeA_DgCyGgBiEq@}Ak@qAaC}EqBoDeAgB_DmFuCqEwCkEuAyBu@mA{@qAiEwGi@w@{A_CeA_BsCoEcIcM_CoD_AwAuAuBkAkBiC}DcA{AgAcBmB{CgC{D[e@yCyEeAyBk@oAs@gBUo@M_@m@qBk@yBSaAs@cEYsB]wCImAMqBE_AGyCAqE@mA@}C@cEB{CBeC?_CJwSBgF?}CDkD@_E@gF?qG@qH?cC?_C?sA?{BAm@EcAKqBG_AW_Di@qEQ{@YcBc@oBu@oCa@wAg@aB_AiDYgAwAqE}AgGe@}Ag@eBiAgE_AgDw@sC_BwFg@aB{BaIo@}By@uC[iA}@mCkAoD_@eAu@mB[_Ac@cAUm@wAmDi@kAaAuBm@sAo@wAa@{@e@mAa@u@[q@Yk@[o@sAeC{CaGkDsH{@mBq@{Ak@uAuAgDcCgGg@qAs@iBk@}Au@oB}@eCm@}Ae@oAoAqDi@yAUs@q@qB_@iAu@{BSi@k@gBgCcIo@yBM_@Qm@K[g@eBm@uBcAiD[kAa@wAkAcEw@oCW}@W_Aa@wA{DgNq@aCqBgHqCuJuCgKyByHuEiPc@yAOg@cBkFSm@mFyNKWeAiCiCgFoAyByBiDe@o@cByBiAsAoB{BqB{B}AeBuA_BsB}B}AoBi@s@mB}CKSs@sAi@gA}@wBw@uBkBcFsBsFsCyH}CqIq@iBe@kA]_AaAkCqAqDY}@{@iCcAsDoAyF}@aFaE}U]oBEY{A_HkAkEc@{AcA_Dw@wBa@cAu@iBc@_AM[sAqCm@kAe@}@w@qAg@{@kAiByAwBm@w@{BqCgAoAsAuA[]gF{Es@w@kB_CmAuBmAcCaAqBaBgD{@iBoCwFoBaEqBcEISuAoCwAcCSYaAqAy@_Ak@m@cCuBuGoEyAqAq@w@q@{@o@eA[k@}@oBo@mBK[cB{Gs@uC_AyDeBiH_@}Ak@aCa@yAm@uBu@_CEMy@yBSg@o@{AcAyBWi@cAkBwBiDqAgBo@y@i@o@oC{CIKi@k@kAqAeEoEa@c@kAqAcAgAeBmBeAgAeAiAcAiAm@q@uAyAaAeAw@y@aAgAs@u@w@{@}@cAw@w@i@m@uA{AgAkAcAgA_AcA{AaBq@u@{A_BiBqBqAsAqByBaDkD_GoGi@k@qBuBsDaEaJwJOS}AuBuA_Cy@eBQ_@oAmDGSK[mF{PmBgGyAuEaIcW{@aCi@uA]w@_AwBWg@y@}Ai@eA_A}Aw@oA]i@}AwBqBeCc@e@wA{Am@m@oCcCsB}As@g@kAw@oAu@eAm@{GmDQKsH{DeAk@sAq@eGcDw@e@cBiAkCoBqDcDgBkBa@e@kB{BsAeBqCoDeOuRaC}C}Q_Vw@cAwCeEk@{@oDsFu@kAYe@cBkC_EoGwCsE}DkGkG{JmByCmB{CsCmEcCcDeCuCyCyCkC}B}CiCwAkAQMiA_AyE{DmEsDoAcAiHcGkCgCcCqC{BaDmBcD{@eBi@iA_ByDK[m@eB?Ao@wB_@yAWcA]_Bc@}B[uBQoASgBQcBOwBU_FEwAEmECoAEsGA_AY{^EaFA]M}B[iCc@cCe@qBEKa@sAi@{Ai@{AkH{Sm]ibAm@cB}@iCs@_COk@I]]_BCSUcBI_AQkE?}H?s@DyK@mG@qD@}I@qB@mB@wD?iFAuCEeBEaBOeCY{C?E]kCQiAKk@[gBQy@Ka@_@_BAGo@aC[aAk@cB[w@[y@a@_Ae@eAKSq@qAa@s@_@m@uB{C[c@_BwBMQw@eAuBsCa@i@U]W]cBaCw@qAYc@gBkCs@gAyA{By@oAIMU]gBsCMQoA{BO[MW_@y@]{@a@mA]eAQm@_@}ACOk@}CEQ_@aCo@{De@uCW{AW}A_@aCYeBi@gDwBwMm@qDgC{Oy@aFs@eEQgAk@kCOu@w@}CGSq@_Cs@yBGQkB}Eo@_B{IeT}@yBg@mAqAoDOa@aA}CUw@c@cBk@_Cc@uBUeAs@kEi@cEWyBIy@a@}Dg@uEiEaa@s@}G}@mIWeCmAiLYgCg@yESsBg@yEi@{Eg@_Fq@kGq@wEm@cDEUYmAk@sBoAuDKY_AwBSg@Yk@sAeCiAkByCwEEIiBuC}AcC}AcCaA}AsD{FiAiBsAwBc@q@i@y@qAuB}BoD}@wAs@gA{@sAuAyBmCeE_A{Au@kAa@o@a@q@eA_BuAyBq@gA_BiCkAwB]q@m@oAs@_BCEi@sACGw@uBYy@u@}BSq@_AmDk@cC]eB[aBa@iCM}@a@_DI{@]gEO}BSyDIqBg@kLk@wMI_COcDUmFMcCG{AM{BOwBUaCYaCQ{AWgBEUw@mE_AcEQs@}@aD_@iAs@wBUo@}CsHWm@iGoNuDsIeMoYeDsHsA_DoCkG_BqDcB}D}@qBmBmEa@aAk@oAcB{DoA}CqAmD[{@q@iBw@aCu@}Bs@yBs@wBm@gBiAoDy@eCe@yAm@yBa@{AkAcFq@cDY}AeBaKk@kD}@eFs@kEa@}BSsAWeB?AQcBM}AGoAGcBAsA?}ADsCLiCBYL_BTgBb@sCDUp@wCZiAj@_C`BmG`CkJfDyMl@{Bv@}CNg@`@eBXwAVyAPqA^sDLeCFqB@k@?iBAwAAg@KgCUuCEa@q@}Ga@sDYyCc@aE}@oIw@{Hg@_F]aDc@eEYuC[yC[cDq@iGWiCSgCKcBAIOoDI_DCaAA}B?{BBoCB_AHmC@WB_ARaDL_BPuBRmBb@gDh@gDPaAVoA|@gEbA}EXaB`@cCNiAZqCHu@VcD^aHNyF@eFCkDMcFIeBKcBe@}FC[s@}FCK_BaKa@eCwAwIu@qEm@oD{@sFyA{I[mB_CqN{@uFYqB[aCi@sGU}EKiDCqAA{FLiGNkEV}DLyA^uDHm@j@}DRoAVuAzAoHXwApAqGl@sCl@}C`@oBVqAHg@ZgB\\qBNkA^uCd@mF\\oGDmADaCFmC?QBcCD}CDmFDcDHiI@gAVyUHoG@_A?SNwG@a@XiHLwBHcBRoCRsC`@mETcCv@uHd@yEf@gF~@eJRsBVcC`@cELsAl@cGf@gFdAiKRuBD_@Z{DBk@JoBDsAJ}E?]?kC@o@A[CyBE{AGcBKuBc@sFKaAKqAi@wD}@aFKc@{@eEi@_CUmAq@{Cg@eCWYo@sCw@_Dq@yCi@}BQ}@u@kD[yAmAyF}C_OMm@mB{KsAcHKg@_@aBYmAYiAi@sBgAcEWaAU}@EQ[_BO{@SoAUkBYoCIeAM}BOiEEmAAkD?aHA{C?gGAeG?iI?aC?kI?oC?{@?eAA{K?oBA{@GsCCy@IqBMmBKuAOgBGw@WcCCMq@yFKu@{@eHScBOmAE]E[i@oEc@qDQsA_@{CyA{LgE_^oB_Qw@yGu@kG_Eo\\}AuM]qCcAgIu@qG_AmH[mBa@_CiAkF_AuD]iA_AwCcAsCc@gAqBoE}A{CuB}DQ[aB}C_@s@e@_AwAeDQc@o@eBY}@eCcHiBaFgByD]q@Wc@OY}@yAGKq@_As@_AqBaCQQYYsBmBeAaAmBeBgDwCiAgA{@aAWYU[u@cAU]U][g@m@_A]m@KSUc@_AoBGOuBiF}D_Ky@wB]{@[w@_@cAaAaCe@iAIQi@oAWg@q@wAS_@S_@o@iAg@y@g@{@kAgBQWYa@s@_AwAgBqAaBGI{AkBiDkE}@iAwBoCwBmCmA_Bw@cAKMg@s@{@oAkAiBS[uC}EUc@eAmBiBqDsAoC}@qBgCgG}AeEo@iBwBwGo@{Bs@eCYeAa@}Ag@uBe@qBc@qBYqAUmACKm@aDk@}Cw@qEs@qDOs@aAuEa@gBi@yBw@{Cw@_DYkAYsA[wAu@iDi@yB_@cBsBsJo@{CuAmGm@sCo@{C[wA_I}^kBuIgBkIgBkIkGuYYoAUkA[sAgAeFo@yCKe@mAsFg@_CcA{Ek@eCAGyBwJu@mD_@cBOs@UgAk@mCo@yCBY?OsAgHKq@e@gCQeAO_A[uBk@{De@eDc@cDIm@WmBKs@OsAK}@g@iEOaBIw@E[k@{Fe@{FC]UuCm@mIIsAa@iHMuCAOEwAAoA?YBqC@]PgDZgDNqAToAn@{Cx@uCbAoCnAmCHQtBgD`AwAf@y@Xa@rD{Ff@{@`AmBz@kBRc@l@_Bj@_BlAkEFUt@iDTqAJq@@IJgABo@JgCA_B?]IyAKoAMu@SkAoAkFYuACQUoAEYE]SmBA[GoACy@?uB@uABwCBiB@oCBsBBgDFmE?[L}GJ}EJkG@y@BmCBoDBwBJiJFgDDoBB{@DqBDcCBaAFkCPiGRqJJcFHeEHkEDoBNeJDwCD{BDsBBy@DiBNwCHyAJ_BZsDh@iEBYx@aFnAcGVgAvDePdAoEtB_J`AeEbBeHhA_F`@cBh@yBnAoFjAcFj@cC~@}D`@iBj@}B|@yD@GfAwEv@cDb@kBR_ApAqFfAwEjAcFFUtAaG`AaEt@cDfAsEj@aCt@cDr@yCt@cDXmAf@uBn@mCdAoETaA@C\\uAz@qDj@aCZsALi@b@kBj@cC~@_EVkAVsAb@aCjAmGp@oDbAqFHg@T}APkAPqABS\\gDJmAJcBJeBDw@@kBJkF?kHMwGCw@ScFEw@OsBOoBWmCKaAOuAScBOsAYgCm@oFWwBUuBYgC]qCu@}GW}Bc@{DIs@Y}Bo@sF[qCW{BUqBUoBe@_Ea@oDUwB[mCW}BOsAOmASmBUuBWsBW{BUyBWwBcDmYAWO{A]uDK_BSoDM[q@_IKcAe@cEYcCAI[yBa@oCYeB_@kCw@qHAKWwCUqCS}B{AcQ}AqQKmAS}BUmC[sDIcAQsB]yD[yD_@gEYeD_@qEc@{EKqAMuAUiCm@kHa@oEIiAa@yEO_BI_ACSIu@OyAMeAOcAOiAIs@YqBYkBESOeAMs@]mBOw@_@qBQ{@]gB_@aBQ{@c@sBQu@]}A}@cE_@aBy@{Dg@_Ca@uBeAgFc@uBkA_GYqA_@gBYqAa@qB[{AYoAYyA{@_Ey@wD_FqUsA_Gc@sBc@wBWkAk@qC]}AKk@_ByHm@sCYyAs@eDQu@Q}@EQQu@YsAQw@UgAWiAYoAUgASaAUgAUcAMq@EUWgAWmAUiAKg@Oq@]yA]yAWiA[qA[oA]sASy@U}@Qo@EQU}@YeAU}@WcAU{@CMW}@WeAU{@YiA[gA]sA?AQw@Ou@_@yAu@wCmAuE_AoDqFaToA}EcBwG_@uAWcAqAcFq@gC_AqDi@wBk@uBgAkEiDuMoAaFe@cBy@}Cg@iBuAqEQi@}@qCYw@i@{Ao@gB{@_Ce@sA]aAaJgWcAuCaBsEsAuD_AoCc@kAaFmN_BsEuEwMaC}G[{@c@qAgDiJoDcKu@uBm@cBg@yAc@mA_BqE}AkEg@uAk@}A}B{Fq@_Be@eAi@iAgA}BiA{B]q@Sc@gAqBwAsCo@oAa@s@Yk@k@gAuAoC}EmJaBaDa@w@m@kA}EmJaSa`@c@{@eC{EyPm\\mBwDgAsBuCwFwC{Fg@aAsDiHYk@e@}@{Xsi@yJoRqK{SaB_Du@wAOYi@gAw@yAq@sAw@{AcEaIk@iA[m@}A}Cc@y@u@yAaBaDu@uAq@sAm@kAiAyBe@}@_E{Hs@uAmD}GyBgEe@_A{L}Ug@aAaOoYoIiPkEuIcC_F}B}EqCeGcGiMqJmSaAsBeBuDGKePo]a@y@aFsK{Pq^k@oAeBqD]s@oOi\\gGsMmBaE}FeMoOg\\eMcXmL{V{GwNe@aAaHcOaCeFo@wA}EeK{@kBs@}AkIkQeA{B_AoB_@w@gA_C}@qBgDgI}DmKgB{EUk@e@sAyMa^gGePyEiM[{@kDeJkEkL{BeGQe@cCuG}CmIoCmHi@sAg@uAcAoCe@mAwFiOq@gBu@qBYu@g@uAwFiOeAsC_BgEq@gBwB{FuAuD_CmGc@iAe@oAe@oAq@gBu@qBwC_ImCgHa@gA{Mc^}@}B}@sBgDmHsAkCy@{AWe@u@uAeAgBeAeBmAmBo@aAqIuL{GoJeQiViHcKiFkHs@aA{l@az@wDmFs@gAcCuDaE}GsAgCiBoDk@mAgCuFaBaEm@_Bg@oA_AkCa@qAgAeDcAeDe@gBYaAi@oB_@{Ae@kBk@iCyAcHSiAiAwG]yB]_CUkBYyBo@eGYqCKaAYsCg@cF_@uDWqCW_Ca@gE{@mIa@cESsBa@aESmBSuBI}@[{CYsCOyAQcBa@_E[_D{@{Ig@cFw@wHi@oFSuBoByRGq@aBkPc@oE_BsO_@_E]iDAMeAkKg@iFuBuSg@cFe@{EyCkZMoAa@}DgBsQEc@c@gEIo@Is@kAiJcAkG[kBkBmJe@yBy@kDU_AwB_IcB{FQk@uDkMyH{Ws@aCgBcGYaAu@{BQm@g@uA[{@uAwDoA_Da@_A]w@[s@c@_AyBwEg@cAS_@cEuH_A}AgAgBqAoBQWyBaDm@y@mBgCcAoA_@c@kFaG_BaBsBsBcI{HaBaBcC_CgO}NeAeAoBmBsCqCiAiA_@[mAmAaC}BEEg@e@}@y@uImIYYwHqH}FyFA?sAqAaC_CcF}EsDqD_A}@aVsUqCmC{IsIkAiAkAkAyDuDcC_CiDeDwPmPq@q@cAaAmKeKmBmBkDqDeAkAe@g@eAkAiDaEu@{@{JmMm@u@oDuEyBuCY]cCaD_C}CmF_HeAuAaC_DoBgC}@kAY]cByByBsC}ByCoCoD}@iAyAmBe@o@gAuAiEwFqAaBcC_DkA}AsAeBm@y@y@eAg@q@aBsBcEoFOSeAuA_AkAsBoCsBmCc@i@[c@kCgDyAqBq@}@{@mA{@oASY[a@{@mAEIcAyA]g@aEgGwEcHmAgB}FsIoAmBeBgCQWaB_CYe@y@kAi@w@}G_K_AuAiCyDMQoAkBs@eAiCwDgDaFMQeBcC_ByByC}Dc@m@}EqGwFsH{DiFEGeDmEu@eAyFuHaAsAaEmF{DgFu@cAeAwAcCcDqE_G}C{DeD}DcGeHeAkAaBiBu@y@oCyCmAqA[_@e@g@gAmAmBuBuC_DeCoC{GqHw@{@e@g@mE}EuB_Cm@o@eAmAqAyA{@cAq@y@}@kAa@g@s@}@_@i@_@g@{CoEm@}@_A}AsA{BqBoDyC{FSc@gA_C_@y@w@gBWm@eMqZ}CuHmBuE_@}@aA_CqC_HwBcFeEiJMWuEkJc@y@uDcH_BqC}CgFoAqBgBwC_EuG_FcIiEcHiAkBwA}BcEcHKO_BuCi@aAi@cAo@mAgA}BO[ACw@cByAgDKWs@cBy@wBcAkCwCuIM_@iDgL_@oA{AiFsBcHa@uAOe@Uu@e@_B[gAa@qAAAk@kBq@qB]cAGUQe@_AeC]}@_@cAYq@KYc@eAqAyCoCyFa@y@{DmHIO_EuGMQk@{@]g@o@aAY_@s@aAiA}AeAsA_AkAe@i@e@m@m@q@sAyAa@e@kCoC_E_EIIa@a@Y[iBgBuAwA}E_Fw@y@cAcAq@q@eBeBg@g@c@c@q@s@gBgBcAcAi@k@kAiAe@g@eAeA}C_DoDmD_BaBeMiMaAcA{B}BQQeAeASSqBsBq@o@gGkGkBkBkAkAwAyAcCeCqFsF}MaN[[oCoCiCiCi@k@c@c@sEuE{AyAcAgAwAyA}@aA{AaBs@w@kAuA]a@s@y@eAoAgAuAi@q@e@k@e@m@kA}Ao@{@wAmBiCuDcBgCkG{JoE{Hy@yA_EwH_AmBEKuBmEiAcC}BcF{BcFkFoLiBcEuNq[sBsEi@kAyAcD}@qBoGoNw@eB_AsB{BuEw@{A{@eBeCsEsBuDQY_BoCyC_FsBaD_EaG_AsA}@qAa@m@a@k@}BiDgA}A_AuAaBaCgBgC}CqEgBkCcBcC{AyBcBeCcDyEuAsBgEgGeG}IgA_BIMw@kAkAiBs@eA{@qAy@kAi@{@o@}@a@m@g@s@i@w@y@mAw@iAaAuAo@aAk@y@o@aAo@_Am@{@{@oA{@oA{@qAiAcBoAkBgBgCUKsC_EyAqBiA{AU]yC}D{@iAaDcEa@i@o@w@mA}AoA{A}E}FoA{Ac@g@_DoDqC}CeDqDkDqDo@q@MKq@s@mCoCgEgEyAwAoBoBiAgAs@s@k@k@k@k@{@{@kBiBY[SQq@q@iAgAqAoAg@i@mAkAaAaAeAeA_A_AcAaAs@s@gCeCuBwBeBcB}@{@yA{AiCeC{A}Ak@k@GEW[iAiAaB}A}@}@MMe@e@g@g@gAiAq@o@g@e@qAsAqAoA{@{@u@s@s@u@}@{@s@q@s@s@y@y@i@i@_@_@uDsDeCeC}@}@oCqCcCgCq@s@QSiBoBaAeAw@y@s@w@cAgA}BgCmGkHg@m@sA}A}AkBa@e@cAoAiAuAgC_DOSq@y@u@aAg@m@aBuBi@m@kBgCo@}@cCcDiA}A{@iA_EqFaAqAs@aAyCaEsBoCgBaCeB_CwFuHiA}AaAqAkA_BsFqHaAqAy@kAoAcBu@cAeDmEaAqA}AwBmDyEgNcR_@g@}CgEgDoEgM}Py@gAeAwAkBgCwBuCe@o@o@{@w@eAsO}ScCcDyCaEuBsCcF{GaB{BeAwAgCiDyKcOy@iAsAgBuAkBsIkLoL{OKO}F}HoNoRgAyAm@{@g@s@qEgGiBcCeAwA}GgJoLcPoBqC{AyB{AcCiC_EcC_EmEqH}AoCwAiCcAiB{@}AaAmBy@_B_EcIkAcCaCgFuCiGc@}@g@iAaFoK{AcDqCcGwA}C}ImRoBeE_AqBa@}@cAwBcE{IaAwB_C_FoCcGaD}Gi@iAyAcDuA{CeBqDo@uAa@}@i@iAq@sAg@iAo@qA}@oBy@kB[s@gCoFWi@o@wAmAgCoBiEsAsCiB{DqBkEk@gAqDiHy@wAgCmEGKcBqCy@uAwA}B_A}A{@wAqEqHq@gA{@uAcAaBeAeB}BuD?AaA_Bc@q@iHsLoAoBgBwCiCgEYe@a@q@kAiBoBeDcXqc@iI_NuA{BuKmQeJiOeDoFoBcDyAaCg@{@y@sAm@_AoEmHcR{ZWc@CC_e@kv@eCaEwDiG_JeOkCwEAAeAoB_BcDm@kA_@{@gSwb@g@eAi@kAe@aAKWcBmDeCmFyE_KcM_Xo@wAqCaGcBoDsCcGkDsGuDgGyDuFQWcAsAsAcB{DoEkCoCy@w@aA_AiC{BuEqDkFmDoF_D}C_B}As@o@YaCaA}FsBoF}A_Be@eCq@aAYoF{AoDcA{JqC{NaEiBg@}FaBkGeBcEiAg@OqA_@k@OiBi@}@WgBg@SI_HwBgDiA_FcBaA]}@YgA_@gC{@o@UcQ_Gi@ScFcBkBo@gS}GyUaIcA_@wN}E_A[sBq@eH_CeJcDgC{@oFeB}CcAkTiHsIuCuVgIqIoCoC_AkEwAwBu@gC}@qCeAkKyD}CkAoDsAePeG_GwBCA[KiH_C}GmBiA]oCs@iEgA_FsAyDgAyDmAiA_@eC}@{EaBwAg@eMmEuE_BcKmDef@uPcBk@gIsCeDkAqFkB}DuAaBk@YKyEaByCeAeEyAkC}@_HaC}DuAeC}@y@YwAe@q@UqAe@cFgBu@Us@WyAi@a@OcCy@gDiAs@WaA[mBo@uBq@}Ag@gBk@s@SA?qAa@aA[kCw@yH_CyAc@_@Mw@UkCy@yBq@kDeAyIkC_Cs@eDcAkCy@oBk@qC{@cCu@eEoA}Ae@sDiA}DmA}Bq@s@UeEoAqFcBmEsAiDcAeA]wDiAeGkB}C_AgEqAwLsDoIgCqBm@uDkAgA[yDkAwEwAyAc@qC{@sDiA_D_AiBk@yAc@mAa@eBg@cCu@gBk@_@KqA]iKuCu@SwBk@cBe@gEiAkEgAgEiA}Cw@cAYqA]_@Ks@Qe@Mi@MmA]s@Sw@UqAa@}@YkC{@}@[{F{BIEuAk@w@]kD{AeCgAa@Se@UmAk@qCwAaAg@eB_Ay@c@wBkAmBgACAaAk@}@k@y@e@aBeAsBoAAAiCcBcEqCOK}KgI_JwGwB_BeGoEcJwGkKcH_@U_C}AkD{BcK{GuCmBsA{@cIkFs@c@e@[gAo@{@i@}A{@mBeAkG_DeDaBmAm@gG{CuGcDaCmAuDiBgFgCsIiEyBgA}NkHeAi@c@UmDeBeEuByBgAmHqD{Aw@mOyHuAq@wBgAqEaCsGiDiB_AyC_BgGcDkBaAoBcA[QoAm@cB}@}A{@}@e@wBiAoAs@e@W_@WkAu@e@]QO}GcF_D_CqByAOKuBuA}AcAi@_@{GiEgBiA_CyAcBgAuA}@oCeBuCmBwFcEsDyCe@a@k@g@oAkAcBaBMM}@}@qD{D{AcBcAoAyAaByDoEsA_BmDcEkGkHy@_AiBuBsA}AkDaE_EwEy@_A{@aAaBoBg@k@}AgB{AgBsBaCmGmHqEkFgCyCmT}V[]_EyEw@}@eCuCiFeGcDuDCEmC_DkC}CeKsLsA{AY_@qA{AkAyAeCaDeDwEYe@yA{By@qAe@y@u@mAu@uA{@}AYk@mCoFk@mAOYc@cAsByEmA_DKYw@uBQe@wBqGe@_Be@}A_@oA[kAeBmGi@kB_AgDq@_CeAuDe@cBOo@W{@{E{P{AkFgGqSY{@Uq@gAeDu@wBw@wBo@_BgC}FaAsBm@mA[k@m@kAcBaDw@uAgAoBq@iAoAuB{AiCq@kAYe@c@s@}@yAwAcC{@wAeAeBo@gAo@gAcAeB[k@e@y@GKeAmBk@gAk@iA{A}Ck@oAwAeD]w@c@eA_@_AYu@cBqEGOc@qAc@uAk@eBy@mCe@}Ac@_Bc@aBi@wBi@_CYoAq@_D[yAYqAa@sBs@iDG_@i@}CYyAQeAe@}C]cCIu@_@wC]cDIaAu@iJ_@kFMaB[iFQoCKuAI}AO}BS}CQcCyAsRYsDs@gJ_@}DAMUwBW}By@uG[uB?AUyAuAeI]iBWoA]aBCQYmAWiA_@{As@wC}@kDo@yBk@mB[aAk@eB}B}Ge@kAa@eA_@aAQc@c@eA}AqD{@iBaAsBg@eAu@wAiAyBiAuBq@qA_AeB{AsCoAeCe@{@eHaNmBoDw@wAwBsDm@cAk@}@iBsCqEkGoAcBsAaBkByBoBwBoFqFiAeAeC}B}CuC{@w@u@q@k@i@yFkFcFuEe@c@_Ay@o@m@eAaAoBiBwCoC_EsDu@q@s@q@wAqAkBeBgBaBcB}AeAaAkG{F_HmGoDeDwCmCiAcAqAkAKIwAmAiCsBGGs@i@_BqAkBuAq@g@u@i@WQw@i@gAu@{E_D{BsAsAw@mC}Au@c@s@c@yGuDi@[iGmDsDuBoDqB_B}@WMiEyBsLeGOGuBgAqAu@iBgAg@[QK_Ak@c@YqFeDwBoAeC{Aq@_@CAsH{Di@WaCoAy@c@qBeAyBiAoAo@y@a@wIqEuBeAkCsAgCqAaNeHgCqAwBgAmCwAsCwA_By@wEaCuFsCaCoA{IsEaHoDeG}C_RqJUKaEsBuAs@eB{@OI}Aw@}C}A{H}DgB}@oAs@gAk@w@a@sBiAyBkA_CqAcHwDmBcAqBcA{@e@}C_BeB}@uAs@kAm@cB{@yBiAuAu@aAe@gAi@iDgBaAg@iAm@mE{BqAq@_Ac@yC}AiB_As@_@eAi@aAg@eAi@WMkAi@wB_AQIqBy@_CcAi@Wg@Qa@S}@c@aAi@QKyAcAu@i@oB_Ba@a@iAkAg@k@aAkAe@o@W]OSaA{A[g@c@y@a@s@Ug@uBuEeAaC{@kBe@gAs@{Ag@gA_@{@Ui@e@cAa@_A_@{@q@yAg@gA_@y@y@iB]w@y@kBQa@sAkCu@qAo@cAo@}@W]_@g@QQkAsA]]]]m@k@q@k@m@e@u@i@_@WuCeBkAs@mAs@MIcAm@o@_@_CuAkBiAsBoA}@g@i@]sBoAOKsCmBiAw@sB}AwAiAk@e@a@]wAoAuBkBIKaFsEiB_BmJwIuBoByCoCkCcCeB_BaCyBwAqAoEaEwAoA{AqAyDqCcLgH{JgGkEmCwCgBmPcKyJcGiNsIkBkAcGuDuHaFgG_EwAaAyFuDqBqAuA}@m@_@}@i@uEkCsC{AK[wDyBg@YwAo@kAi@aBw@_Bs@kAk@eAaAg@k@{@_AsAuAMKIQ_BqAg@]sDcCGE]c@CISo@AOAk@BSJy@BQvAkGtAgF@YxAaE`AkChBgFl@aB~@{C^uAr@yCDQnAeFzAkG|AkHTgAP_ApAeGlA_GdAgFvAcHvK}h@p@iDJg@Jc@Lk@x@}DLm@|@cEp@eDTiAXsA`@qB^gBTeA~@qEh@kCR_ATmAd@}BLk@h@kCj@mCf@cCb@uBZ}AZyAZyAj@qCt@mDDYXqA\\aB\\aBj@oC\\eBd@yB`@oBVeA@IVaAH[ZgA`@kAf@qADKpAkCr@mAl@_ABAv@gApAcBn@y@jA{AfAwAjDuEr@iAJOHQ^{@Na@Xy@Lc@^gBFYVwBBUJgBBo@@uB?e@CgACi@QsBI_AIg@SyAKe@q@gD_@uAg@eBMa@aAoC_@_As@}AeBgD{AcCQWqAeBu@aAi@k@e@e@cCeCq@s@q@q@c@c@QQOOSS}@_Am@m@wAyAcAcAqCsC{B{B_AaAqCuCOQ{@cAgAwAU[Wa@_A{AMSu@sAc@}@_AuB[y@Um@M]M_@e@uA_@sA]sAKa@Ke@[uAWqAWsAWsAOq@ESEY_@eBS_A]uA_@oASo@_@gA[{@GQ[s@[s@Qa@OY[m@We@]m@Ye@{AwBEGMQeAoAe@g@[[mAkAsAsAqAoAi@i@qBqBQSa@c@OUi@y@g@u@m@iA[s@yAoD_@{@s@oBm@yAy@mBe@iA}@uA_@w@u@_BQc@{AwD{CwH_@y@_@w@e@y@}@kAcAcAq@e@WOqAo@UI}@Y[GoB[iBIc@@q@B}AVk@P{@\\cBt@k@XuDjB_A`@c@LmAZiBXkB?]AkCSSEwBYOCoCo@m@M_Ba@i@M_Bc@mBg@eFoA{Cw@cCm@KCYIqA[w@Sa@K_ASuA_@aAWyA]wDaAgBc@sA]k@QeBs@aAi@m@g@IIc@g@KO_@y@Su@O}@IoA?qCBiC@}@?AJcBF_BFwA?{@D}@NmCNcBDq@BU@e@CQFmABo@JiCBc@FaB@O@OBm@DaABo@Dm@Bc@L]@KDaAPaCEIFmAJeBBi@Be@@aABq@BqAAwAEWBWH}AHe@JgAx@yFtAyJRyATmEjAyXF}A@WFo@VqCh@{FDs@Da@z@cKrC}Yb@mFBk@VwFTuFFqANkCTgBXqAb@qAb@{@pAmBh@}@n@eAv@kA`BkCpAgBp@o@nCiELQRO@?b@In@BHBZNTXL\\@LBH?`@@~@Pj@DLTV\\HZAHELKHIP[@AFa@?MAKIg@MWIGC]U_@CQ?Q\\Db@Dh@F\\FtALj@Fz@Jl@FTBNDpANhALJ?`@Xj@b@^XjBrAx@h@p@f@pBxAn@f@t@f@JTx@h@h@b@pA}DPg@Tc@`BuEp@oBpB~APUl@aBFM"
      },
      "description": "I-95 N",
      "warnings": [
        "This route has tolls.",
        "This route includes a highway."
      ],
      "viewport": {
        "low": {
          "latitude": 38.902906,
          "longitude": -77.036915
        },
        "high": {
          "latitude": 40.730850499999995,
          "longitude": -74.00653510000001
        }
      },
      "travelAdvisory": {},
      "localizedValues": {
        "distance": {
          "text": "225 mi"
        },
        "duration": {
          "text": "3 hours 54 mins"
        },
        "staticDuration": {
          "text": "3 hours 54 mins"
        }
      },
      "routeLabels": [
        "DEFAULT_ROUTE"
      ]
    }
  ],
  "geocodingResults": {
    "origin": {
      "geocoderStatus": {},
      "type": [
        "locality",
        "political"
      ],
      "placeId": "ChIJW-T2Wt7Gt4kRKl2I1CJFUsI"
    },
    "destination": {
      "geocoderStatus": {},
      "type": [
        "locality",
        "political"
      ],
      "placeId": "ChIJOwg_06VPwokRYv534QaPC8g"
    }
  }
}
```


# Getaroutematrix

A route matrix contains a matrix of information for recommended routes between multiple start and end points, including distance and estimated arrival times.

You can use a route matrix to help you choose the best combinations of origins and destinations based on your business needs, such as the following use cases:

- Find the best warehouses from which to send out deliveries.

- Match the closest suitable vehicle to make a pick-up or drop-off request.

The Routes API provides several options to customize the types of routes and information provided in a route matrix. These guide topics can help you get started:

| Topic | Description |
| --- | --- |
| [<b>Get a route matrix</b>](https://developers.google.com/maps/documentation/routes/compute_route_matrix) | Learn how to create a route matrix and what information to include. |
| [<b>Available route matrix vehicle types</b>](https://developers.google.com/maps/documentation/routes/vehicles-rm) | Select what type of vehicle that you want the routes for. |
| [<b>Available route matrix options</b>](https://developers.google.com/maps/documentation/routes/options-rm) | Select the type of information to include in your route matrix. |
| [<b>Review the route matrix response</b>](https://developers.google.com/maps/documentation/routes/understand-rm-response) | Review how a route matrix is returned from the Routes API, so you know how to handle the response in your application. |

```java
CompletableFuture<List<M200OK42>> getaroutematrixAsync(
    final String xGoogFieldMask,
    final String xGoogApiKey,
    final String body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGoogFieldMask` | `String` | Header, Required | - |
| `xGoogApiKey` | `String` | Header, Required | - |
| `body` | `String` | Body, Required | - |

## Response Type

[`List<M200OK42>`](../../doc/models/m200-ok42.md)

## Example Usage

```java
String xGoogFieldMask = "*";
String xGoogApiKey = "{{GMP API Key}}";
String body = "{\n  \"origins\": [\n    {\n      \"waypoint\": {\n        \"location\": {\n          \"latLng\": {\n            \"latitude\": {{$randomLatitude}},\n            \"longitude\": {{$randomLongitude}}\n          }\n        }\n      },\n      \"routeModifiers\": { \"avoid_ferries\": true}\n    },\n    {\n      \"waypoint\": {\n        \"location\": {\n          \"latLng\": {\n            \"latitude\": {{$randomLatitude}},\n            \"longitude\": {{$randomLongitude}}\n          }\n        }\n      },\n      \"routeModifiers\": { \"avoid_ferries\": true}\n    }\n  ],\n  \"destinations\": [\n    {\n      \"waypoint\": {\n        \"location\": {\n          \"latLng\": {\n            \"latitude\": {{$randomLatitude}},\n            \"longitude\": {{$randomLongitude}}\n          }\n        }\n      }\n    },\n    {\n      \"waypoint\": {\n        \"location\": {\n          \"latLng\": {\n            \"latitude\": {{$randomLatitude}},\n            \"longitude\": {{$randomLongitude}}\n          }\n        }\n      }\n    }\n  ],\n  \"travelMode\": \"DRIVE\",\n  \"routingPreference\": \"TRAFFIC_AWARE\"\n    // \"departureTime\": string,\n    // \"arrivalTime\": string,\n    // \"languageCode\": string,\n    // \"regionCode\": string,\n    // \"units\": enum (Units),\n    // \"extraComputations\": [\n  //   enum (ExtraComputation)\n    // ],\n    // \"trafficModel\": enum (TrafficModel),\n    // \"transitPreferences\": {\n  //   object (TransitPreferences)\n    // }\n}";

routesAPIController.getaroutematrixAsync(xGoogFieldMask, xGoogApiKey, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
[
  {
    "originIndex": 0,
    "destinationIndex": 0,
    "status": {},
    "distanceMeters": 825,
    "duration": "117s",
    "staticDuration": "163s",
    "travelAdvisory": {},
    "condition": "ROUTE_EXISTS",
    "localizedValues": {
      "distance": {
        "text": "0.8 km"
      },
      "duration": {
        "text": "2 mins"
      },
      "staticDuration": {
        "text": "3 mins"
      }
    }
  },
  {
    "originIndex": 1,
    "destinationIndex": 1,
    "status": {},
    "distanceMeters": 5647,
    "duration": "359s",
    "staticDuration": "463s",
    "travelAdvisory": {},
    "condition": "ROUTE_EXISTS",
    "localizedValues": {
      "distance": {
        "text": "5.6 km"
      },
      "duration": {
        "text": "6 mins"
      },
      "staticDuration": {
        "text": "8 mins"
      }
    }
  },
  {
    "originIndex": 0,
    "destinationIndex": 1,
    "status": {},
    "distanceMeters": 8662,
    "duration": "570s",
    "staticDuration": "747s",
    "travelAdvisory": {},
    "condition": "ROUTE_EXISTS",
    "localizedValues": {
      "distance": {
        "text": "8.7 km"
      },
      "duration": {
        "text": "10 mins"
      },
      "staticDuration": {
        "text": "12 mins"
      }
    }
  },
  {
    "originIndex": 1,
    "destinationIndex": 0,
    "status": {},
    "distanceMeters": 2920,
    "duration": "256s",
    "staticDuration": "353s",
    "travelAdvisory": {},
    "condition": "ROUTE_EXISTS",
    "localizedValues": {
      "distance": {
        "text": "2.9 km"
      },
      "duration": {
        "text": "4 mins"
      },
      "staticDuration": {
        "text": "6 mins"
      }
    }
  }
]
```

