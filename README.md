# octo-site

A two-page static site for testing Grow's Git-backed local browsing flow. It is hosted as source on GitHub and served locally by Grow, rather than deployed as a conventional website.

## Try it

With the Grow browser extension and local daemon already running, open:

~~~text
grow://github.com/elci-group/octo-site
~~~

The demo exercises regular and `grow://` links. To preview the static pages without testing Grow, serve this directory as the HTTP document root:

~~~sh
python3 -m http.server 8000 --bind 127.0.0.1
~~~

Open `http://127.0.0.1:8000/`. The Grow portal and custom links still require Grow.

- [Home page](index.html) and [about page](about.html)
- [Stylesheet](assets/style.css)
- [Grow manifest](.grow/manifest.toml), which disables network, camera and microphone permissions and restricts filesystem access
