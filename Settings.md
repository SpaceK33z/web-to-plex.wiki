# *Web to Plex Settings*
# Plex Settings
> ## Login | Login Settings
> **Use this section to provide/obtain a [Plex token](https://support.plex.tv/hc/en-us/articles/204059436-Finding-your-account-token-X-Plex-Token), and determine which server to get data from.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/61466914-5b85b080-a940-11e9-9a43-8e2f55f85539.png)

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

![image](https://user-images.githubusercontent.com/8632548/61466976-76f0bb80-a940-11e9-994e-50e4be1d6ea8.png)

</details>

- **Plex Server URL** &mdash; this address will be used to communicate with Plex (e.g. `http://localhost:32400/`)

----

# Manager Settings
> ## Ombi | Connection Settings
> **Use this section to setup your Ombi connection.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/61468217-84a74080-a942-11e9-933a-3c0423d8dd3a.png)

</details>

- **Ombi URL** &mdash; the URL for your Ombi server (usually on port `5000`)
- **Ombi API Key** &mdash; your API Key when connecting to Ombi (can be found at `Ombi | Settings | Ombi`; ask your admin for help if you can't find it)

----

> ## CouchPotato | Connection Settings
> **Use this section to setup your CouchPotato connection.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/61468478-fb443e00-a942-11e9-9995-78271eabaf5e.png)

</details>

- **CouchPotato URL** &mdash; the URL for your CouchPotato server (usually on port `5050`)
- **CouchPotato API Key** &mdash; your API Key when connecting to CouchPotato (can be found at `CouchPotato | Settings`)
- **Username** &mdash; your CouchPotato username
- **Password** &mdash; your CouchPotato password
- **Enable CouchPotato** &mdash; enables the use of CouchPotato

----

> ## Watcher | Connection Settings
> **Use this section to setup your Watcher connection.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/61468519-1020d180-a943-11e9-8e57-b66bb629952d.png)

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

![image](https://user-images.githubusercontent.com/8632548/61468581-347cae00-a943-11e9-9b83-43ca33607842.png)

</details>

- **Radarr URL** &mdash; the URL for your Radarr server (usually on port `7878`)
- **Radarr API Key** &mdash; your API Key when connecting to Radarr (can be found at `Radarr | Settings | General`; enable `Show advanced`)
- **Username** &mdash; your Radarr username
- **Password** &mdash; your Radarr password
- **Radarr Storage Path** &mdash; where to save your media
- **Quality Profile** &mdash; the quality to save your media
----

> ## Medusa | Connection Settings
> **Use this section to setup your Medusa connection.**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/61468604-43fbf700-a943-11e9-8534-7dd7f600157b.png)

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

![image](https://user-images.githubusercontent.com/8632548/61468662-61c95c00-a943-11e9-84a5-33f4761c3262.png)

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

![image](https://user-images.githubusercontent.com/8632548/65378086-0c763780-dc71-11e9-9a7a-155de342bbbe.png)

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

![image](https://user-images.githubusercontent.com/8632548/61467209-d4850800-a940-11e9-8392-54ee75adb2ea.png)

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

----

> ## Media Settings
> **Use this section to control how the extension handles lists of items**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/61467249-e797d800-a940-11e9-88f3-4c00e7f4c9ec.png)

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

![image](https://user-images.githubusercontent.com/8632548/61467280-f7172100-a940-11e9-9c50-8f6108b97dfd.png)

</details>

- **Ignore Found Items** &mdash; if enabled, items returned as "already exists" (or similar) will be ignored
- **Ignore Repetitive Notifications** &mdash; if enabled, all but the first notification marked as `info` (grey) will be ignored

----

> ## Search Settings
> **Use this section to control how the extension searches for media**

<details><summary><b>Screenshot</b></summary>

![image](https://user-images.githubusercontent.com/8632548/61467309-0302e300-a941-11e9-801f-1447fd769a86.png)

</details>

- **Loose Searching** &mdash; if enabled the extension will attempt to match media using [RegExps](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) when it has exhausted all other search methods
  - **Searching Sensitivity** &mdash; if **Loose Searching** is enabled, how strict should the match be before being accepted?
- **Manager Searching** &mdash; if enabled, the extension will search your managers (if applicable) for media IDs

----

> ## Advance Settings | API Keys
> **Use this section to define extra API Keys**

*Each API Key may not even be used, or may be used in place of the default key.*

----

> ## Advance Settings | Data Handling
> **Use this section to control the extension's data**

- **Configuration Data** &mdash; use this to backup/restore your current configuration of the extension (excluding cached searches)
- **Erase Cache** &mdash; use this to erase your cached searches (found media information such as correct dates, IDs, etc.), permissions, and other miscellaneous data

----

> ## Advance Settings | Developer Options
> **Use this section to control developer options.**
> *This section may cause data loss!*

- **Developer Mode** &mdash; use this to enable/disable developer mode. Enabling this will log all errors, warnings, and miscellaneous messages for the user to view and/or interact with
