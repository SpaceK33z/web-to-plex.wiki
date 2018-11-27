*This Wiki is a Work in Progress, and will be updated*

This browser extension searches your [Plex Media Server (PMS)](https://www.plex.tv/downloads/) for matching media on sites like [IMDb](https://imdb.com), letting you immediately open the movie or TV show in Plex, if it is available. If the item isn't found on your PMS, then a download button is added instead.

Optionally, you can configure [Sonarr](https://sonarr.tv/) (TV Shows), [Radarr](https://radarr.video/) (Movies), [Watcher 3](https://nosmokingbandit.github.io/) (Movies), and/or [CouchPotato](https://couchpota.to/) (Both) in the extension's options. After that, you can immediately add a TV show or movie to CouchPotato/Sonarr/Radarr with one click, right from your favorite site.

![Examples](https://github.com/Ephellon/web-to-plex/blob/master/example.png)

----

## Features
### Easy login
You can log into Plex using either an access token, or your credentials.

### Download (![download icon](https://github.com/Ephellon/web-to-plex/blob/master/src/img/16.png))
On certain sites (denoted with the "download" icon), the user can choose to save/engage media directly instead of waiting for their NZB manager to find the item.

### Plex It! (![plex it icon](https://github.com/Ephellon/web-to-plex/blob/master/src/img/plexit.16.png))
This button is used as a watchlist service. Click it to open the Plex It! sidebar (left), click it again to add the current item(s) to the list.

It's primary purpose is to provide a watchlist service on sites that don't support watchlists.

### Hide Web to Plex (![hide icon](https://github.com/Ephellon/web-to-plex/blob/master/src/img/hide.16.png))
This is used to hide the Web to Plex button. It changes the button's opacity to 10% to make it almost invisible so that it isn't as distracting on sites like Netflix.

### Reload Web to Plex (![reload icon](https://github.com/Ephellon/web-to-plex/blob/master/src/img/reload.16.png))
Use this to reload Web to Plex on the current page. This can sometimes fix loading issues or cache errors.

### Plex URL
This is an *moderately advance* setting but is very useful to know. If you know your Plex server's URL (e.g. `https://localhost:32400`), then you can specify this and avoid bandwidth usage, as the extension will communicate with Plex on your device instead of `https://app.plex.tv/`.

### Find this | Right Click
If you aren't satisfied with a found item, or it is incorrect, you can right click the page and use the **Web to Plex | Find "XYZ"** feature to search for the item.

--------

## Supported sites

*Given in order of completion*

1.  [Movieo](http://movieo.me/)
2.  [IMDb](http://imdb.com/)
3.  [Trakt.tv](https://trakt.tv/)
4.  [Letterboxd](https://letterboxd.com/)
5.  [GoStream](https://gostream.site/)<sup>1</sup>
    - Replaced Flenix
6.  [TV Maze](http://www.tvmaze.com/)
7.  [The TVDb](https://www.thetvdb.com/)
8.  [The MovieDb](https://www.themoviedb.org/)
9.  [VRV](https://vrv.co/)<sup>2</sup>
10. [Hulu](https://hulu.com/)<sup>2/3/4</sup>
11. [Google Play Store](https://play.google.com/store/movies/)
    - Also runs on Google search results
12. [iTunes](https://itunes.apple.com/)<sup>3/5</sup>
13. [Metacritic](http://www.metacritic.com/)<sup>4</sup>
14. [Fandango](https://www.fandango.com/)
15. [Amazon](https://www.amazon.com/)<sup>5</sup>
16. [Vudu](https://www.vudu.com/)
17. [Verizon](https://www.tv.verizon.com/)
18. [CouchPotato](http://couchpotato.life/)
19. [Rotten Tomatoes](https://www.rottentomatoes.com/)
20. [ShowRSS](https://showrss.info/)<sup>1</sup> (button isn't meant to appear)
21. [Netflix](https://netflix.com/)<sup>3</sup>
22. [Toloka](https://toloka.to/)<sup>6</sup>
23. [Shana Project](https://www.shanaproject.com/)<sup>6</sup>
24. [My Anime List](https://myanimelist.com/)<sup>6</sup>

*Notes*

- `1` *This site uses the `Right click | Web to Plex | Save as...` feature (file download), or a direct link (usually magnet URL).*
- `2` *This site has a loading issue, simply refresh the page if the button doesn't appear.*
- `3` *This site doesn't allow media browsing, or requires a subscription beforehand.*
- `4` *This site is network intensive (loads slowly). Be patient.*
- `5` *This site is known to update frequently, support may change without notice.*
- `6` *This site is only supported via a plugin (enabled in the settings)*

## Requirements

- [**Plex Media Server v1.4.3.0**](https://www.plex.tv/downloads/#getdownload) or higher
- Before using the [extension](chrome://extensions/), you must configure the settings

--------

# Troubleshooting
## I can't find my Plex token, what should I do?
Plex offers a [detailed guide](https://support.plex.tv/hc/en-us/articles/204059436-Finding-your-account-token-X-Plex-Token), explaining where and how you can find your Plex token.

If you still can't seem to find your plex token, then please use the alternative method under **Web to Plex Options | Plex Settings | Login | Login Settings** and provide your username and password used to login to Plex.

*Please note that your credentials won't be saved, only your **Plex token.***

## I have an idea, where can I tell someone?
If you want to request a feature, please [make an issue](https://github.com/SpaceK33z/web-to-plex/issues/new) and add "Feature" to the beginning of the title (e.g. "Feature: Support XYZ.com").

## I'm having trouble, where can I find help?
You can find common help items in the next section. If you want to report a bug/problem, please [make an issue](https://github.com/SpaceK33z/web-to-plex/issues/new).
