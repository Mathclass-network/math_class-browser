<div align="center">

<img width="760" height="224" alt="banner" src="https://github.com/user-attachments/assets/160bae9d-e74c-4b9c-9b7f-b510d86442ce" />

### A whole web browser and proxy in one file.

Tabs, bookmarks, games, and a proxy with compatibility better than Scramjet and Ultraviolet.<br>
Zero-dependency!

<br>

![Node](https://img.shields.io/badge/node-20.19%2B-8b5cf6?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-0-7c8cf8?style=for-the-badge)
![Single file](https://img.shields.io/badge/single-file-60a5fa?style=for-the-badge)
![License](https://img.shields.io/badge/license-GPL--3.0-22d3ee?style=for-the-badge)

</div>

<br>
<br>

## Running statically through wisp

### Structure

```
knoiren-browser/
├── sw.js           Main proxying logic
├── vendor/         libcurl.js + libcurl.wasm, served from this host (no CDN)
├── open.svg        Launcher: opens the UI and installs sw.js
└── index.html      Whole UI
```

The transport is part of the deployment rather than loaded from jsDelivr. A
network that blocks a public CDN would otherwise fail at `Could not load
libcurl.js` before the relay is ever dialled — the page renders, and nothing
inside it loads.

> **Security note:** in this static build the proxied pages and the browser UI
> share one origin. The injected runtime separates them, but the browser does
> not. Treat this build as a compatibility proxy, not a security boundary, and
> do not store passwords in it. The Node build below runs the UI and the proxy
> on separate ports for the stronger separation.

<br>

### Unblocked links

#### Main link: https://ltorl.github.io/knoiren-browser

Other main links:
1. https://cdn.jsdelivr.net/gh/ltorl/knoiren-svg/open.svg
2. https://cdn.jsdelivr.net/npm/knoiren-browser/open.svg

These wont be blocked because it would break real school sites.

<br>
<br>

Other links:
```
https://jsd.yizex.cn/gh/ltorl/knoiren-svg/open.svg
https://jsd.nmmsl.top/gh/ltorl/knoiren-svg/open.svg
https://jsd.cdn.zzko.cn/gh/ltorl/knoiren-svg/open.svg
https://code.webcache.cn/gh/ltorl/knoiren-svg/open.svg
https://jsd.proxy.aks.moe/gh/ltorl/knoiren-svg/open.svg
https://cdn.jsdmirror.com/gh/ltorl/knoiren-svg/open.svg
https://jsdelivr.b-cdn.net/gh/ltorl/knoiren-svg/open.svg
https://jsd.onmicrosoft.cn/gh/ltorl/knoiren-svg/open.svg
https://cdn.jsdelivr.net.cn/gh/ltorl/knoiren-svg/open.svg
https://cdn.statically.io/gh/ltorl/knoiren-svg@main/open.svg
```

<br>

These all use a public wisp which may have some site limitations. <br>

You can run a wisp server locally with:

```bash
npx @mercuryworkshop/wisp-js
```

Then enter `ws://localhost:5001` in the settings page.

<br>
<br>
<br>
<br>

## Running through node backend

### Structure

```
knoiren-browser/
└── index.js         Whole UI + Proxying logic
```

### Quick start

One line, no cloning:

```bash
curl -sL https://cdn.jsdelivr.net/gh/ltorl/knoiren-browser/index.js | node
```

Then open **http://localhost:8080**.

<br>

### Using proxy for your own server

```bash
curl -sL https://cdn.jsdelivr.net/gh/ltorl/knoiren-browser/index.js | node - -proxy
```
This will just run the proxy. 

<br>
<br>

<details>
<summary><b>Other ways to run it</b></summary>

<br>

**From a clone**

```bash
git clone https://github.com/ltorl/knoiren-browser
cd knoiren-browser
node index.js
```

**Older Node** (before 22.7 / 20.19) needs to be told the piped code is a module:

```bash
curl -sL https://cdn.jsdelivr.net/gh/ltorl/knoiren-browser/index.js | node --input-type=module
```

**Custom ports**

```bash
curl -sL https://cdn.jsdelivr.net/gh/ltorl/knoiren-browser/index.js | PORT=9000 UI_PORT=9001 node
```

</details>

<br>
<br>
<br>
<br>

## Features

<table>
<tr>
<td width="50%" valign="top">

### The browser

- **Real tabs**: drag to reorder, pin, duplicate, close others / left / right

<br>

- **Mute tabs**: a speaker shows on tabs playing sound; click it to silence the tab

<br>

- **Bookmarks bar**: star any page, and **bookmarklets** run inside the page

<br>

- **Pop-up control**: links open as new tabs, and scripted pop-ups ask first

<br>

- **Close warning**: will stop teacher from closing it through an extension

<br>

- **Page-load limit**: 50 loads per five minutes by default, counted in the browser's own storage; Settings offers 25, 50 or 100, and a message says how long to wait when the limit is hit

<br>

- **Saved sessions**: cookies are kept per site in this browser; Settings → Cookies & sessions lets you sign out of one site or clear all of them

<br>

- **Reopen closed tab**: right-click a tab or press `Ctrl/Cmd+Shift+T`; the last ten closed tabs are remembered for the current session

<br>

- **Shortcuts**: `Ctrl/Cmd+T` new tab, `Ctrl/Cmd+L` address bar, `Ctrl/Cmd+R` or `F5` reload, `Alt+←/→` back and forward

<br>

- **Start muted**: new tabs can start silent, and each tab's speaker control still overrides it

<br>

</td>
<td width="50%" valign="top">

### The Peekaboom proxy
#### Best proxy on the web because:
- Rewrites **HTML, CSS and JavaScript** as you are actively browsing
- Handles **WebSockets**, **EventSource**, **sendBeacon** and **workers**
- A **service worker** gets requests past the rewriter
- Keeps each site's **cookies** apart
- Patches `location`, `document.domain`, `top` / `parent` so sites think they're at home
- Mutes **audio, video, Web Audio and speech**, even inside shadow DOM and nested frames
- Plays ordinary **HTML5 video and audio**, including fullscreen; DRM services (Netflix, Spotify, many YouTube videos) still cannot work through a proxy

<br>

- **No ad blocking**: advertisements and the scripts games depend on are left alone, so ad-supported game and dynamic sites keep working

<br>

- **Dynamic sites**: Web Workers, WebAssembly, WebGL, SharedArrayBuffer, Web Audio, pointer lock and gamepad input are supported

<br>

These make it support almost all sites just like a regular browser. The only sites that it can't support are ones that specifically look for node's TLS signature which no proxy can evade.

<br>

### Signing in

Some providers, notably Google, refuse OAuth inside an embedded or proxied
browser. Google's policy requires a browser where the user can verify the
connection and the page cannot inject scripts or read session cookies. That is
a provider-side decision, so a proxy cannot make the provider trust it. Use a
site's email/password or app-password login where offered, or sign in from a
normal browser. Cookies a site does set are kept per site in this browser.

<br>
<br>

</td>
</tr>
</table>

<br>
<br>
<br>

<details>
<summary>
<h2>How it works - wisp proxy</h2>
</summary>

```
                 ┌────────────────────────────┐
  you  ───────▶  │ Knoiren UI      index.html │   tabs, bookmarks, settings
                 └─────────────┬──────────────┘
                               │ 
                 ┌─────────────▼──────────────┐
                 │ Peekaboom proxy      sw.js │   fetches + rewrites every page
                 └─────────────┬──────────────┘
                               ▼
                 ┌─────────────▼──────────────┐
                 │ Wisp server          [set] │   forwards fetch request
                 └─────────────┬──────────────┘
                               ▼
                         the real web
                          
```

<br>

### Configuration 

Everything is optional. Set these in settings:

| Setting        | Default           | What it does                                                                 |
| -------------- | ----------------- | ---------------------------------------------------------------------------- |
| `WISP RELAY`   | `wss://anura.pro` | forwards fetch request                                                       |


</details>



<details>
<summary>
<h2>How it works - node server</h2>
</summary>

```
                 ┌────────────────────────────┐
  you  ───────▶  │  Knoiren UI      :8080     │   tabs, bookmarks, settings
                 └─────────────┬──────────────┘
                               │ <iframe> per tab
                 ┌─────────────▼──────────────┐
                 │  Peekaboom proxy :8787     │   fetches + rewrites every page
                 └─────────────┬──────────────┘
                               ▼
                          the real web
```

The UI and the proxy run on **two separate ports on purpose**. They're different origins, so a proxied site can never read the browser's own storage, bookmarks or tabs. The UI only talks to pages through `postMessage`, and only messages from the UI's own origin can run bookmarklets or mute a tab.

Everything lives in **`index.js`**: both HTTP servers, the proxy, an HTML rewriter, the script injected into every page, and the full browser UI.

<br>

### Configuration 

Everything is optional. Set these as environment variables:

| Variable       | Default   | What it does                                                                 |
| -------------- | --------- | ---------------------------------------------------------------------------- |
| `UI_PORT`      | `8080`    | Port for the browser UI                                                      |
| `PORT`         | `8787`    | Port for the proxy                                                           |
| `HOST`         | `0.0.0.0` | Interface both servers listen on                                             |

</details>

<details>
<summary> 
<h2>Embedding the proxy in your own site</h2>
</summary>

<br>

Peekaboom works without the UI too. Any page can frame a proxied site:

```html
<iframe src="https://peekaboom-proxy.github.io/__px/https://example.com/"></iframe>
```

This will use `wss://anura.pro`. This is the same proxying logic used in this site.

</details>

<details>
<summary>
<h2>Running the relay on your own domain (Cloudflare)</h2>
</summary>

<br>

A public Wisp relay is one name for a network to block. When the UI loads but every
site inside it fails, the relay is usually what the network refused — the browser
never gets to send a request. `wisp-relay/` is a Cloudflare Worker that serves the
same relay from the site's own domain:

```
you ──▶ wss://browse.mathclass.uk        ──▶ the UI
you ──▶ wss://wisp.mathclass.uk/         ──▶ Cloudflare Worker ──▶ anura.pro ──▶ the real web
```

The page loaded from `browse.mathclass.uk`, so a filter that blocks the public
relay's name does not block `wisp.mathclass.uk`: same registrable domain, same
allowlist. Cloudflare holds the connection to the public relay from there.

```sh
cd wisp-relay
npx wrangler deploy     # first time: wrangler login
```

`wrangler.jsonc` attaches `wisp.mathclass.uk` as a custom domain and points the
Worker at `https://anura.pro/`. Change `WISP_UPSTREAM` to forward to a different
relay. For another domain, deploy in its account with its own custom domain —
`browse.benlaunches.icu` needs `wisp.benlaunches.icu`, and the zone and the Worker
have to be in the same Cloudflare account.

On startup the UI probes the two relays a deployment can serve: `/wisp/` on its own
host first (for a host that can answer it as a route), then `wisp.<domain>`. The
first that answers with a Wisp handshake becomes the default, `This site` appears in
**Settings → Wisp relay**, and the error page offers it when some other relay is
blocked. When neither answers, the checks fail quietly and the public relay stays
the default. Only the site's own origin — or a sibling host on the same registrable
domain — may use the relay; any other `Origin` is refused.

</details>


<br>
<br>
<br>
<br>
<br>
<br>

