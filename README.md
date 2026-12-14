# Gongola Tech Lab

Gongola Tech Lab is a software development studio based in Yola, Adamawa State, Nigeria. We build web applications, business websites, dashboards, AI integrations and trading technology.

This repository contains the studio's public website and a collection of web-based pages and applications. It is hosted on GitHub Pages.

**Live website:** https://gongolatechlab.github.io/

## Repository overview

| Directory or file | Purpose |
| --- | --- |
| `index.html` | Studio homepage and overview of services |
| `gongola-ict-hub/` | Trading institution website, educational resources and related interfaces |
| `security/` | Cybersecurity and data protection services page |
| `school/` | School campus portal services page |
| `kas-solar/` | Solar engineering website, calculator and dashboard interface |
| `dibbul-huruf/` | Hausa-language informational pages |
| `main.html`, `juz/` | Digital reading and audio resources |
| `manifest.json`, `sw.js` | Root website progressive web app resources |

The repository includes static HTML, CSS and JavaScript. Some directories contain client-branded material, proprietary interfaces or third-party content; inclusion here does not mean that all material is available for reuse.

## Getting started

To inspect the public website locally, clone this repository and serve it with a local HTTP server:

```sh
git clone https://github.com/gongolatechlab/gongolatechlab.github.io.git
cd gongolatechlab.github.io
python -m http.server 8000
```

Open http://localhost:8000 in a browser. The commands require Git and Python 3. No build step is required to serve the static pages. Some features may depend on external services, network access or separately configured credentials. Do not use production credentials or real customer data for local testing.

## Maintenance and contributions

The repository is maintained by the Gongola Tech Lab account, [@gongolatechlab](https://github.com/gongolatechlab).

Bug reports, accessibility feedback and documentation improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the review process and [SECURITY.md](SECURITY.md) for responsible security reporting.

For ordinary bugs and feature suggestions, use the [issue tracker](https://github.com/gongolatechlab/gongolatechlab.github.io/issues). For security issues, do not use public issues.

## Development priorities

- Improve accessibility and usability across mobile and desktop browsers.
- Keep public documentation and links accurate.
- Improve reliability, performance and safe handling of external integrations.
- Document the ownership and licensing of individual components before offering them for open-source reuse.

## License and content ownership

This repository does not currently declare a repository-wide open-source license. Public visibility is not a grant of permission to redistribute or reuse all code and assets. Client-branded content, third-party media, personal documents and proprietary trading technology require separate consideration. Any future open-source release will identify its covered files and applicable license explicitly.

The private Gongola Terminal project is not part of this repository's open-source documentation.
