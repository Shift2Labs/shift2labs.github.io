# Shift 2 Labs

Corporate website for [shift2labs.com](https://shift2labs.com) — an independent software studio.

> Making useful things for useful people that care about their craft.

## Hosting

Static site served by **GitHub Pages** from the `main` branch (repository root).

| File | Purpose |
| --- | --- |
| `index.html` | Homepage |
| `styles.css` | Shared styles (light/dark via `prefers-color-scheme`) |
| `404.html` | Custom not-found page |
| `assets/s2l-logo.png` | Shift 2 Labs logo (transparent PNG for UI) |
| `assets/s2l-og.jpg` | Open Graph / social share image (dark background) |
| `assets/favicon-32.png` | Browser tab favicon (transparent) |
| `assets/apple-touch-icon.png` | Apple touch icon (dark background) |
| `CNAME` | Custom domain (`shift2labs.com`) |
| `.nojekyll` | Bypass Jekyll processing on GitHub Pages |

## Local preview

Serve the repository root with any static file server, for example:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Contact

- Email: [admin@shift2labs.com](mailto:admin@shift2labs.com)
- GitHub: [github.com/Shift2Labs](https://github.com/Shift2Labs)
