*This page is projected for later usage. Will change without notice.*

# Fail Location Addresses

| Identifier | Script Type | Literal Location |
| ---------- | ----------- | ---------------- |
| __##__     |             | __/__ |
| `0B`       | Required    | /background.js |
| `0H`       | Optional    | /helpers.js |
| `1H`       | Optional    | /history-hack.js |
| `0P`       | Required    | /plugn.js |
| `0U`       | Required    | /utils.js |
| __C##__    |             | __/cloud__ |
| `C_L`      | Reference   | /cloud/\_\_layout\_\_.js |
| `C_T`      | Optional    | /cloud/\_\_test\_\_.js |
| `C0A`      | Optional    | /cloud/allocine.js |
| `C1A`      | Optional    | /cloud/amazon.js |
| `C0C`      | Optional    | /cloud/couchpotato.js |
| `C0F`      | Optional    | /cloud/fandango.js |
| `C1F`      | Optional    | /cloud/flickmetrix.js |
| `C0G`      | Optional    | /cloud/google.js |
| `C1G`      | Optional    | /cloud/google.play.js |
| `C2G`      | Optional    | /cloud/gostream.js |
| `C0H`      | Optional    | /cloud/hulu.js |
| `C0I`      | Optional    | /cloud/imdb.js |
| `C1I`      | Optional    | /cloud/itunes.js |
| `C0J`      | Optional    | /cloud/justwatch.js |
| `C0L`      | Optional    | /cloud/letterboxd.js |
| `C0M`      | Optional    | /cloud/metacritic.js |
| `C1M`      | Optional    | /cloud/moviemeter.js |
| `C2M`      | Optional    | /cloud/movieo.js |
| `C0N`      | Optional    | /cloud/netflix.js |
| `C0P`      | Optional    | /cloud/plugin.myanimelist.js |
| `C1P`      | Optional    | /cloud/plugin.myshows.js |
| `C2P`      | Optional    | /cloud/plugin.shanaproject.js |
| `C3P`      | Optional    | /cloud/plugin.toloka.js |
| `C0R`      | Optional    | /cloud/rottentomatoes.js |
| `C0T`      | Optional    | /cloud/tmdb.js |
| `C1T`      | Optional    | /cloud/trakt.js |
| `C2T`      | Optional    | /cloud/tubi.js |
| `C3T`      | Optional    | /cloud/tvdb.js |
| `C4T`      | Optional    | /cloud/tvmaze.js |
| `C0V`      | Optional    | /cloud/verizon.js |
| `C1V`      | Optional    | /cloud/vrv.js |
| `C2V`      | Optional    | /cloud/vudu.js |
| `C3V`      | Optional    | /cloud/vumoo.js |
| `C0Y`      | Optional    | /cloud/youtube.js |
| __D##__    |             | __/download__ |
| `D0O`      | Optional    | /download/oload.js |
| __Q##__    |             | __/options__ |
| `Q/`       | Required    | /options/index.html
| `Q$`       | Required    | /options/index.js |
| `Q0L`      | Required    | /options/lodash.min.js |
| `Q0X`      | Required    | /options/xml.js |
| __QT#__    |             | __/options/test |
| `QT/`      | Required    | /options/test/index.html |
| `QT?`      | Required    | /options/test/blank.html |
| `QT$`      | Required    | /options/test/index.js |
| __P##__    |             | __/popup__ |
| `P/`       | Required    | /popup/index.html |
| `P$`       | Required    | /popup/index.js |
| __S##__    |             | __/sites__ |
| `S_L`      | Reference   | /sites/\_\_layout\_\_.js |
| `S_T`      | Optional    | /sites/\_\_test\_\_.js |
| `S0A`      | Optional    | /sites/allocine/index.js |
| `S1A`      | Optional    | /sites/amazon/index.js |
| `S0C`      | Optional    | /sites/couchpotato/index.js |
| `S0F`      | Optional    | /sites/fandango/index.js |
| `S1F`      | Optional    | /sites/flickmetrix/index.js |
| `S0G`      | Optional    | /sites/google/index.js |
| `S1G`      | Optional    | /sites/google.play/index.js |
| `S2G`      | Optional    | /sites/gostream/index.js |
| `S0H`      | Optional    | /sites/hulu/index.js |
| `S0I`      | Optional    | /sites/imdb/index.js |
| `S1I`      | Optional    | /sites/itunes/index.js |
| `S0J`      | Optional    | /sites/justwatch/index.js |
| `S0L`      | Optional    | /sites/letterboxd/index.js |
| `S0M`      | Optional    | /sites/metacritic/index.js |
| `S1M`      | Optional    | /sites/moviemeter/index.js |
| `S2M`      | Optional    | /sites/movieo/index.js |
| `S0N`      | Optional    | /sites/netflix/index.js |
| `S0R`      | Optional    | /sites/rottentomatoes/index.js |
| `S0T`      | Optional    | /sites/tmdb/index.js |
| `S1T`      | Optional    | /sites/trakt/index.js |
| `S2T`      | Optional    | /sites/tubi/index.js |
| `S3T`      | Optional    | /sites/tvdb/index.js |
| `S4T`      | Optional    | /sites/tvmaze/index.js |
| `S0V`      | Optional    | /sites/verizon/index.js |
| `S1V`      | Optional    | /sites/vrv/index.js |
| `S2V`      | Optional    | /sites/vudu/index.js |
| `S3V`      | Optional    | /sites/vumoo/index.js |
| `S0Y`      | Optional    | /sites/youtube/index.js |

--------------------------------------------------------------------------------------------------------------------------

> Example error: "line 1439 for options/index.js failed to add the event listener"

> Fail location would be `Q$-1439/0` (**O**ptions/index.**J**s:**1439,0** (line 1439, col 0): `$('#json_get').addEventListener('click', event => ...)`)