# *Web to Plex Settings*
# Plex Settings
> ## Login | Login Settings
> **Use this section to provide/obtain a [Plex token](https://support.plex.tv/hc/en-us/articles/204059436-Finding-your-account-token-X-Plex-Token), and determine which server to get data from.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888083-7cd09080-06d7-11ea-8778-647d229c32aa.png)

</details>

You can either:
1. **Use your Plex token** &mdash; provide a Plex token 
2. **Login with Plex** &mdash; login with your Plex credentials (they won't be saved, only the token that Plex returns)
3. **Attach to Ombi** &mdash; Ombi's Plex token will be used (shared) by the extension
- **Fill in Manager Settings with Ombi?** &mdash; if **Attach to Ombi** is successful the extension will proceed to fill in your remaining settings using Ombi's configuration
- **Select a server** &mdash; select the server you want the extension to query for media
  - **No Plex Server (GitHub)** &mdash; this is a special option that won't talk to any servers. This will force every query to return `false` (item not found)

----

> ## Advance | Plex Server Options
> **Use this section to define advance settings for your Plex server.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888142-9671d800-06d7-11ea-8496-fae03619b8bf.png)

</details>

- **Plex Server URL** &mdash; this address will be used to communicate with Plex (e.g. `http://localhost:32400/`)

----

# Manager Settings
> ## Ombi | Connection Settings
> **Use this section to setup your Ombi connection.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888177-ad182f00-06d7-11ea-963e-d84cf12da9ab.png)

</details>

- **Ombi URL** &mdash; the URL for your Ombi server (usually on port `5000`)
- **Ombi API Key** &mdash; your API Key when connecting to Ombi (can be found at `Ombi | Settings | Ombi`; ask your admin for help if you can't find it)

----

> ## Watcher | Connection Settings
> **Use this section to setup your Watcher connection.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888196-b73a2d80-06d7-11ea-9e61-7d7e2cfe9ca7.png)

</details>

- **Watcher URL** &mdash; the URL for your Watcher server (usually on port `9090`)
- **Watcher API Key** &mdash; your API Key when connecting to Watcher (can be found at `Watcher | Settings | Server`)
- **Username** &mdash; your Watcher username (default is `watcher`)
- **Password** &mdash; your Watcher password (default is `rehctaw`)
- **Watcher Storage Path** &mdash; where to save your media (can only be changed within Watcher)
- **Quality Profile** &mdash; the quality to save your media

----

> ## Radarr | Connection Settings
> **Use this section to setup your Radarr connection.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888230-c5884980-06d7-11ea-9986-1f6e99f989ae.png)

</details>

- **Radarr URL** &mdash; the URL for your Radarr server (usually on port `7878`)
- **Radarr API Key** &mdash; your API Key when connecting to Radarr (can be found at `Radarr | Settings | General`; enable `Show advanced`)
- **Username** &mdash; your Radarr username
- **Password** &mdash; your Radarr password
- **Radarr Storage Path** &mdash; where to save your media
- **Quality Profile** &mdash; the quality to save your media

----

> ## CouchPotato | Connection Settings
> **Use this section to setup your CouchPotato connection.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888241-ca4cfd80-06d7-11ea-9ccd-11833ee5dcd9.png)

</details>

- **CouchPotato URL** &mdash; the URL for your CouchPotato server (usually on port `5050`)
- **CouchPotato API Key** &mdash; your API Key when connecting to CouchPotato (can be found at `CouchPotato | Settings`)
- **Username** &mdash; your CouchPotato username
- **Password** &mdash; your CouchPotato password
- **Enable CouchPotato** &mdash; enables the use of CouchPotato

----

> ## Medusa | Connection Settings
> **Use this section to setup your Medusa connection.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888263-d20ca200-06d7-11ea-96f3-318754915c34.png)

</details>

- **Medusa URL** &mdash; the URL for your Medusa server (usually on port `8081`)
- **Medusa API Key** &mdash; your API Key when connecting to Medusa (can be found at `Medusa | Settings | General | Interface | Web Interface`)
- **Username** &mdash; your Medusa (HTTP) username
- **Password** &mdash; your Medusa (HTTP) password
- **Medusa Storage Path** &mdash; where to save your media
- **Quality Profile Type** &mdash; the quality type to save your media (i.e. "Default," "User Defined," "Any," etc.)
- **Quality Profile** &mdash; the quality to save your media

----

> ## Sonarr | Connection Settings
> **Use this section to setup your Sonarr connection.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888282-dafd7380-06d7-11ea-8d08-2cd61a233538.png)

</details>

- **Sonarr URL** &mdash; the URL for your Sonarr server (usually on port `8989`)
- **Sonarr API Key** &mdash; your API Key when connecting to Sonarr (can be found at `Sonarr | Settings | General`; enable `Show advanced`)
- **Username** &mdash; your Sonarr username
- **Password** &mdash; your Sonarr password
- **Sonarr Storage Path** &mdash; where to save your media
- **Quality Profile** &mdash; the quality to save your media

----

> ## Sick Beard | Connection Settings
> **Use this section to setup your Sick Beard connection.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888290-df299100-06d7-11ea-9a97-8ce77c21ff87.png)

</details>

- **Sick Beard URL** &mdash; the URL for your Sick Beard server (usually on port `8081`)
- **Sick Beard API Key** &mdash; your API Key when connecting to Sick Beard (can be found at `Sick Beard | Config | General | API`)
- **Username** &mdash; your Sick Beard username
- **Password** &mdash; your Sick Beard password
- **Sick Beard Storage Path** &mdash; where to save your media
- **Quality Profile Type** &mdash; the quality type to save your media ("Initial," or "Archive")
- **Quality Profile** &mdash; the quality to save your media

----

# Other Settings
> ## Theme Settings
> **Use this section to customize Web to Plex's look and feel**

*Each theme is **activated** when the save button is engaged and the affected pages are refreshed.*

----

> ## Site Settings | Experimental Sites
> **Use this section to enable/disable experimentally supported sites**

*Each site is disabled by default, and may change support without notice.*

----

> ## Site Settings | Default Sites
> **Use this section to enable/disable supported sites**

*Each site is enabled by default, and may change support without notice.*

----

> ## Connection Settings | Proxy Settings
> **Use this section to control the extension's proxy connection settings**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888329-fb2d3280-06d7-11ea-8116-d3848d1e47af.png)

</details>

- **Force Secure Connections** &mdash; forces all insecure (HTTP) connections to be proxied through HTTPS.
- **Proxy URL & Syntax** &mdash; specify the proxy URL (and syntax) to use
  - `{url}` OR `{raw-url}` &mdash; the URL of the page, without any changes
  - `{enc-url}` OR `{encode-url}` &mdash; encodes the URL (i.e. all " " become "%20")
  - `{b64-url}` OR `{base64-url}` &mdash; encodes the URL using [Base-64](https://en.wikipedia.org/wiki/Base64) (`btoa`)
- **Proxy Headers** &mdash; specify the headers to pass to the proxy
  - `Header="Value"`
  - `Header=Value`
  - `Header=@property` (allows basic parsing of objects, where `@` represents `top`/`window`)
    - e.g. `Origin=@location.origin` (`https://github.com`)
  - `Header=@{...}` &mdash; returns the same values as the **Proxy URL & Syntax** section
- **Native Proxy Settings** &mdash; your computer's network settings (Windows only)

----

> ## Media Settings
> **Use this section to control how the extension handles lists of items**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888364-084a2180-06d8-11ea-8e51-3dcc08488536.png)

</details>

- **AutoGrab** &mdash; should the extension ask before downloading multiple items, or not?
- **Maximum AutoGrabs** &mdash; if **AutoGrab** is set to continue without the user's permission, how many items are allowed before requiring permission? The absolute maximum is `100`
- **Ignore Found Items** &mdash; when encountering an item already accounted for, should the extension show an error message?
- **Prompt for Save Location** &mdash; for each prompt, should the user be allowed to change each save location individually?
- **Prompt for Quality** &mdash; for each prompt, should the user be allowed to change each quality individually?

----

> ## Notification Settings
> **Use this section to control notifications from the extension**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/68888372-0c763f00-06d8-11ea-9bb6-5991eb6ece29.png)

</details>

- **Ignore Found Items** &mdash; if enabled, items returned as "already exists" (or similar) will be ignored
- **Ignore Repetitive Notifications** &mdash; if enabled, all but the first notification marked as `info` (grey) will be ignored

----

> ## Search Settings
> **Use this section to control how the extension searches for media**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/72225747-3a47fa80-3546-11ea-973e-3481c6536044.png)

</details>

- **Loose Searching** &mdash; if enabled the extension will attempt to match media using [RegExps](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) when it has exhausted all other search methods
  - **Searching Sensitivity** &mdash; if **Loose Searching** is enabled, how strict should the match be before being accepted?
- **Manager Searching** &mdash; if enabled, the extension will search your managers (if applicable) for media IDs
- **ID Fetching Mode** &mdash; if enabled (**ALL**), when a page loads the extension will ask for all IDs from every Manager installed. Otherwise, it will simply cache a small amount of IDs.

----

> ## Advance Settings | API Keys
> **Use this section to define extra API Keys**

*Each API Key may not even be used, or may be used in place of the default key.*

----

> ## Advance Settings | Data Handling
> **Use this section to control the extension's data**

- **Configuration Data** &mdash; use this to backup/restore your current configuration of the extension (excluding cached searches). You **cannot** use this feature if *Data Compression* is enabled
- **Erase Cache** &mdash; use this to erase your cached searches (found media information such as correct dates, IDs, etc.), permissions, and other miscellaneous data

----

> ## Advance Settings | Developer Options
> **Use this section to control developer options.**
> *This section may cause data loss!*

- **Developer Mode** &mdash; use this to enable/disable developer mode. Enabling this will log all errors, warnings, and miscellaneous messages for the user to view and/or interact with
