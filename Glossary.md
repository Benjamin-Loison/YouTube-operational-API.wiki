# Instance

A [YouTube operational API](https://github.com/Benjamin-Loison/YouTube-operational-API) instance consists in a website (more precisely a HTTPS server) using this repository code. The YouTube operational API proposes 2 services:
1. Web-scraping based endpoints consist in parsing [YouTube UI](https://www.youtube.com) webpages content complementing [YouTube Data API v3](https://developers.google.com/youtube/v3) features. For instance with YouTube operational API web-scraping based endpoints you can:
    - [retrieve YouTube most replayed video curve](https://stackoverflow.com/a/72624653)
    - [list the shorts of a given YouTube channel](https://stackoverflow.com/a/71194751)
    - and many more features as shown on https://yt.lemnoslife.com
2. The no-key service enables YouTube Data API v3 requests without spending [YouTube Data API v3 quota](https://developers.google.com/youtube/v3/getting-started#quota). To use this no-key service retrieve for instance https://A_YOUTUBE_OPERATIONAL_API_INSTANCE/noKey/search?q=test instead of https://www.googleapis.com/youtube/v3/search?q=test&key=AIzaSy... with `AIzaSy...` being a YouTube Data API v3 key. As the no-key service actually relies on an instance specific set of YouTube Data API v3 keys and I do not share any, [hosting your own YouTube operational API instance](https://github.com/Benjamin-Loison/YouTube-operational-API/blob/4aa67e35b44c1ae2f4a80d488cc8f486fad6a4c5/README.md#install-your-own-instance-of-the-api) will not have its no-key service working.

