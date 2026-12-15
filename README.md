# GeoLang.github.io

The public website and developer documentation for the GeoLang open geospatial
platform.

- [Project website](https://geolang.github.io/)
- [Developer documentation](https://geolang.github.io/docs/)
- [Source repositories](https://github.com/GeoLang)

The site is static HTML. Run `python3 -m http.server 8000` from this repository
and open `http://localhost:8000/` to preview the home page and developer guide.

The organization site serves the shared stylesheet at `/assets/geolang-pages.css`.
Project sites on `geolang.github.io` use that same path. Publish the organization
site before the project page updates. To preview the full site locally, copy
each project repository's `docs/` output to a directory named after the project
under the preview root, alongside `assets/` and `docs/`.

The home page links to the
[self-hosted preview releases](https://github.com/GeoLang/viewtopia/releases).
Each release archive ships its own setup README and Compose files.

## License

AGPL-3.0-or-later, see [LICENSE](LICENSE).

Copyright (C) 2026 Grok Image Compression Inc.
