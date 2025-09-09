# Aerial View API

```java
AerialViewAPIController aerialViewAPIController = client.getAerialViewAPIController();
```

## Class Name

`AerialViewAPIController`

## Methods

* [Rendervideo](../../doc/controllers/aerial-view-api.md#rendervideo)
* [Getvideo](../../doc/controllers/aerial-view-api.md#getvideo)


# Rendervideo

The `renderVideo` method requests the generation of an aerial view video for the specified US postal address. If the video already exists for the specified address, then this method returns metadata about the video.

```java
CompletableFuture<M200OK2> rendervideoAsync(
    final Rendervideorequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`Rendervideorequest`](../../doc/models/rendervideorequest.md) | Body, Required | - |

## Response Type

[`M200OK2`](../../doc/models/m200-ok2.md)

## Example Usage

```java
Rendervideorequest body = new Rendervideorequest.Builder(
    "285 Fulton St, New York, NY 10007"
)
.build();

aerialViewAPIController.rendervideoAsync(body).thenAccept(result -> {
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
  "state": "ACTIVE",
  "metadata": {
    "videoId": "-rIf24HbG2apR1gNa3-lCs"
  }
}
```


# Getvideo

Given a valid address or video ID, the `lookupVideo` method returns URIs identifying a set of Aerial View API videos. The `lookupVideo` method only returns URIs when Google has already generated a video for that location.

```java
CompletableFuture<M200OK4> getvideoAsync(
    final String videoId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `videoId` | `String` | Query, Required | - |

## Response Type

[`M200OK4`](../../doc/models/m200-ok4.md)

## Example Usage

```java
String videoId = "{{videoId}}";

aerialViewAPIController.getvideoAsync(videoId).thenAccept(result -> {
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
  "uris": {
    "IMAGE": {
      "landscapeUri": "https://www.gstatic.com/aerialview/thumbnail/-8941615585167409151.jpg?sqp=CNuwkrYGGPQD&rs=AHRQkOe3DbKQSdZO4DGgrV354Mwk07787w",
      "portraitUri": "https://www.gstatic.com/aerialview/thumbnail/-4329929566740021247.jpg?sqp=CNuwkrYGGPQD&rs=AHRQkOe2tLSiINvAkYaIMKjYpCRsRKX6iQ"
    },
    "MP4_HIGH": {
      "landscapeUri": "https://rr3---sn-ab5sznzr.googlevideo.com/videoplayback?expire=1724160591&ei=W5jEZt2pJvOBkucP_cmFSA&ip=0.0.0.0&id=03e9000000000001&itag=375&source=aerial_view&requiressl=yes&xpc=Eghoy-b0JXoBAQ==&mh=Ec&mm=31&mn=sn-ab5sznzr&ms=au&mv=D&mvi=3&pl=0&susc=av&acao=yes&mime=video/mp4&vprv=1&rqh=1&gir=yes&clen=37410297&dur=40.016&lmt=1683599281234773&mt=1724159393&txp=0011224&sparams=expire,ei,ip,id,itag,source,requiressl,xpc,susc,acao,mime,vprv,rqh,gir,clen,dur,lmt&sig=AJfQdSswRQIhALge-8Ogdee1hiq9ffRKyKSPMFaaynLQ1FxCwCILAhELAiB7BUWopLjp9IXYUHxSP_ppzysvwUA0yA-wuqiaXwteUg==&lsparams=mh,mm,mn,ms,mv,mvi,pl&lsig=AGtxev0wRQIhANnXVxr0yZCfKnEgXb4nTgRRsM_QjKZbuzd6kjY6peKqAiABM4bhesbG5hqc0P_71_AtswLiakzLp9DMr4Y4PTrbnA==",
      "portraitUri": "https://rr3---sn-ab5l6nk6.googlevideo.com/videoplayback?expire=1724160591&ei=W5jEZtesJruGkucPgOTp4Qs&ip=0.0.0.0&id=43e9000000000001&itag=375&source=aerial_view&requiressl=yes&xpc=Eghoy-b0JXoBAQ==&mh=cA&mm=31&mn=sn-ab5l6nk6&ms=au&mv=D&mvi=3&pl=0&susc=av&acao=yes&mime=video/mp4&vprv=1&rqh=1&gir=yes&clen=11873109&dur=40.016&lmt=1683599289716960&mt=1724159393&txp=0011224&sparams=expire,ei,ip,id,itag,source,requiressl,xpc,susc,acao,mime,vprv,rqh,gir,clen,dur,lmt&sig=AJfQdSswRQIhAMCN2qTOSYXnCDPpIHy-8RBeLXwHhyMYctc7YuCOJ-LlAiBnKE5wPUVE4FjpQmz0V2qR5ExBaFkjqBYt-dxCKLXt8A==&lsparams=mh,mm,mn,ms,mv,mvi,pl&lsig=AGtxev0wRgIhAJdsZCJLenDTqBiiErEqcXQJBdY1k_wOuKn1fnLFUnhFAiEAum8sVznh3gd0sulpkTEBZ5r9OyayipnWgyztjAAZfVs="
    },
    "MP4_LOW": {
      "landscapeUri": "https://rr3---sn-ab5sznzr.googlevideo.com/videoplayback?expire=1724160591&ei=W5jEZt2pJvOBkucP_cmFSA&ip=0.0.0.0&id=03e9000000000001&itag=134&source=aerial_view&requiressl=yes&xpc=Eghoy-b0JXoBAQ==&mh=Ec&mm=31&mn=sn-ab5sznzr&ms=au&mv=D&mvi=3&pl=0&susc=av&acao=yes&mime=video/mp4&vprv=1&rqh=1&gir=yes&clen=3157136&dur=39.999&lmt=1683599027620543&mt=1724159393&txp=0011224&sparams=expire,ei,ip,id,itag,source,requiressl,xpc,susc,acao,mime,vprv,rqh,gir,clen,dur,lmt&sig=AJfQdSswRAIgTT4AGEPxbhTOKo_V1PhCVa6Rmv9mH21LIdLNhYX4AOECIAYJSUiZiqdIKUW90ZU2m-VUm9LkXNW2MFcPesNPk6pp&lsparams=mh,mm,mn,ms,mv,mvi,pl&lsig=AGtxev0wRQIgM8CpLIteGDVz_czn-w5JKaKlfkpquj6U7ssyplmJMsoCIQD35jKkEK2_XdZpHA30MLx1f5PlZz4SptW4DnUF2ODIvw==",
      "portraitUri": "https://rr3---sn-ab5l6nk6.googlevideo.com/videoplayback?expire=1724160591&ei=W5jEZtesJruGkucPgOTp4Qs&ip=0.0.0.0&id=43e9000000000001&itag=134&source=aerial_view&requiressl=yes&xpc=Eghoy-b0JXoBAQ==&mh=cA&mm=31&mn=sn-ab5l6nk6&ms=au&mv=D&mvi=3&pl=0&susc=av&acao=yes&mime=video/mp4&vprv=1&rqh=1&gir=yes&clen=1003893&dur=39.999&lmt=1683599407142205&mt=1724159393&txp=0011224&sparams=expire,ei,ip,id,itag,source,requiressl,xpc,susc,acao,mime,vprv,rqh,gir,clen,dur,lmt&sig=AJfQdSswRQIhAOY7Op5u6UAbqIxqJW5uLUJgMoAFg5OH4FaZARs6pxofAiBgcGvaAZ2wLmC-_eVx8S7W0xbkW5p0ncPtMEUXzbtajg==&lsparams=mh,mm,mn,ms,mv,mvi,pl&lsig=AGtxev0wRAIgbJKzPgfCg0G3-BMgNB2r1BdXUE4P3cu8uEbf4SVFJDACIFHndT-wo6ior1rr2R7gMXnpF4AyeR1TG9aPRGgoqKVy"
    },
    "MP4_MEDIUM": {
      "landscapeUri": "https://rr3---sn-ab5sznzr.googlevideo.com/videoplayback?expire=1724160591&ei=W5jEZt2pJvOBkucP_cmFSA&ip=0.0.0.0&id=03e9000000000001&itag=374&source=aerial_view&requiressl=yes&xpc=Eghoy-b0JXoBAQ==&mh=Ec&mm=31&mn=sn-ab5sznzr&ms=au&mv=D&mvi=3&pl=0&susc=av&acao=yes&mime=video/mp4&vprv=1&rqh=1&gir=yes&clen=25925863&dur=40.016&lmt=1683599469641423&mt=1724159393&txp=0011224&sparams=expire,ei,ip,id,itag,source,requiressl,xpc,susc,acao,mime,vprv,rqh,gir,clen,dur,lmt&sig=AJfQdSswRAIgEEYxnpLqZ_xSJhWODq1XJwiBxDxOmH5jCC7DOkPNp2UCIBw32muzO6JU_RGiRFEvmSK5xjBCY3Wmhr_4855OOtGI&lsparams=mh,mm,mn,ms,mv,mvi,pl&lsig=AGtxev0wRQIhANii3kuaBZL2wk-hXQs6vPL6jtjmHMgyYM8ZLizFROlUAiAxUKD1q87m9P1aPsKx6pljPuzf6oz5dHgBzmM1UlNcrg==",
      "portraitUri": "https://rr3---sn-ab5l6nk6.googlevideo.com/videoplayback?expire=1724160591&ei=W5jEZtesJruGkucPgOTp4Qs&ip=0.0.0.0&id=43e9000000000001&itag=374&source=aerial_view&requiressl=yes&xpc=Eghoy-b0JXoBAQ==&mh=cA&mm=31&mn=sn-ab5l6nk6&ms=au&mv=D&mvi=3&pl=0&susc=av&acao=yes&mime=video/mp4&vprv=1&rqh=1&gir=yes&clen=8247963&dur=40.016&lmt=1683599317459784&mt=1724159393&txp=0011224&sparams=expire,ei,ip,id,itag,source,requiressl,xpc,susc,acao,mime,vprv,rqh,gir,clen,dur,lmt&sig=AJfQdSswRQIhAObVJ0BdjYkYTYvzfmchzWntb8DP5ij07vBJU-x4UPB1AiAS4d0yEeVHZ8X3IVMpah2SphB8VwIn5igIAaJ4zKWXBg==&lsparams=mh,mm,mn,ms,mv,mvi,pl&lsig=AGtxev0wRAIgL4F-zJLWa9qjskklEEITNxlgqE_9CvLSmTs7oq7vDucCIGFBFqSWe_1XolYtRJIIxlKVHmDm5WzPvJpUovONlVyY"
    },
    "DASH": {
      "landscapeUri": "https://manifest.googlevideo.com/api/manifest/dash/expire/1724160591/ei/W5jEZt2pJvOBkucP_cmFSA/ip/0.0.0.0/id/03e9000000000001/source/aerial_view/requiressl/yes/xpc/Eghoy-b0JXoBAQ%3D%3D/susc/av/acao/yes/playback_host/rr3---sn-ab5sznzr.googlevideo.com/mh/Ec/mm/31/mn/sn-ab5sznzr/ms/au/mv/D/mvi/3/pl/0/hfr/all/vprv/1/rqh/2/pacing/0/mt/1724159393/itag/0/sparams/expire,ei,ip,id,source,requiressl,xpc,susc,acao,hfr,vprv,rqh,itag/sig/AJfQdSswRQIhAPzFiulW_3103dPLQfDzjWmW_C9R8HKnOgVxMjrlnCUCAiAa7P6CdxMthUpFpM-7XVrRUSa5SfIPpKIzvzMUb72iNQ%3D%3D/lsparams/playback_host,mh,mm,mn,ms,mv,mvi,pl/lsig/AGtxev0wRQIgD028hXa4atDQquH9QwuBdLg14oNWfX7ze4JobcCR0DICIQCo-fW_nBvAeaK77BFgsYQCNwvL7x1IQcMbir8-pFz-aQ%3D%3D",
      "portraitUri": "https://manifest.googlevideo.com/api/manifest/dash/expire/1724160591/ei/W5jEZtesJruGkucPgOTp4Qs/ip/0.0.0.0/id/43e9000000000001/source/aerial_view/requiressl/yes/xpc/Eghoy-b0JXoBAQ%3D%3D/susc/av/acao/yes/playback_host/rr3---sn-ab5l6nk6.googlevideo.com/mh/cA/mm/31/mn/sn-ab5l6nk6/ms/au/mv/D/mvi/3/pl/0/hfr/all/vprv/1/rqh/2/pacing/0/mt/1724159393/itag/0/sparams/expire,ei,ip,id,source,requiressl,xpc,susc,acao,hfr,vprv,rqh,itag/sig/AJfQdSswRAIgW_Y4LbT1oYylLIE1el7oVmiNyGPearDlL2Vo2d5OPbsCIBC7CnQ0wSunT7e1FFsTeTAlbOjA9ThbdBKmp7cJJyzp/lsparams/playback_host,mh,mm,mn,ms,mv,mvi,pl/lsig/AGtxev0wRAIgPkUPyt-XIuJVuyXpbTqg_e9cA3C7X_107k1rRGHWexACIC7e2pdj_YXxk1oHi_702ib3j0G_6A6Rft41F9Xf82Hj"
    },
    "HLS": {
      "landscapeUri": "https://manifest.googlevideo.com/api/manifest/hls_variant/expire/1724160591/ei/W5jEZt2pJvOBkucP_cmFSA/ip/0.0.0.0/id/03e9000000000001/source/aerial_view/requiressl/yes/xpc/Eghoy-b0JXoBAQ%3D%3D/susc/av/acao/yes/playback_host/rr3---sn-ab5sznzr.googlevideo.com/mh/Ec/mm/31/mn/sn-ab5sznzr/ms/au/mv/D/mvi/3/pl/0/hfr/all/vprv/1/rqh/5/pacing/0/mt/1724159393/itag/0/playlist_type/LIVE/sparams/expire,ei,ip,id,source,requiressl,xpc,susc,acao,hfr,vprv,rqh,itag,playlist_type/sig/AJfQdSswRAIgK1Wv3iN97eJr7odeHc0Y5CtpAtymWGqUGudhPu3AN0ICIHeI9jW0whBMBxOnKiFarl38jZS1hCWZ9zv5QgiPcOH-/lsparams/playback_host,mh,mm,mn,ms,mv,mvi,pl/lsig/AGtxev0wRQIgZ0fTKZlu0jamuDdYTUYI9gmh2HgrrscuqQbmLAlSTkoCIQCimtqDxGILRxDNXsww1pPnCVBzQ5fkQauicXstUZGJcA%3D%3D/file/index.m3u8",
      "portraitUri": "https://manifest.googlevideo.com/api/manifest/hls_variant/expire/1724160591/ei/W5jEZtesJruGkucPgOTp4Qs/ip/0.0.0.0/id/43e9000000000001/source/aerial_view/requiressl/yes/xpc/Eghoy-b0JXoBAQ%3D%3D/susc/av/acao/yes/playback_host/rr3---sn-ab5l6nk6.googlevideo.com/mh/cA/mm/31/mn/sn-ab5l6nk6/ms/au/mv/D/mvi/3/pl/0/hfr/all/vprv/1/rqh/5/pacing/0/mt/1724159393/itag/0/playlist_type/LIVE/sparams/expire,ei,ip,id,source,requiressl,xpc,susc,acao,hfr,vprv,rqh,itag,playlist_type/sig/AJfQdSswRAIgTsR80MkHRKbu_2hp-4YumrdbGGasAflT-X3SfXWNXFICIEaEokHU9HAPaT9qfsvUxwmduBbP2POIuRMEt_Fe6uJA/lsparams/playback_host,mh,mm,mn,ms,mv,mvi,pl/lsig/AGtxev0wRQIgZ0XVSl1iNBsKxZG8E7R_CD7gNXmyO0-RJfxW4gXnzWUCIQCEMiNR0-aib7B822GpOqCOe5hQjCoigEOrk54IJRvRSA%3D%3D/file/index.m3u8"
    }
  },
  "state": "ACTIVE",
  "metadata": {
    "videoId": "-rIf24HbG2apR1gNa3-lCs",
    "duration": "40s"
  }
}
```

