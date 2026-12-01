# sebroadband
Updated sebroadband.com site omitting Wordpress in favor of static html, css, and a pinch of js 

## Structure

- `index.html` – home page (account management, coverage, business services, about)
- `lifeline.html` – Lifeline program resources
- `styles.css`, `main.js` – shared styles and mobile menu script
- `img/` – logo, favicon and optimized photos

No build step. Serve the folder with any static web server, for example with Caddy:

```
sebroadband.justek.dev {
    root * /var/www/sebroadband
    file_server
}
```
