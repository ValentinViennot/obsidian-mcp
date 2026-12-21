# Consent page QA — 21 December 2026

Upstream #445 changes the colour of the selected access level's title on the
OAuth consent page (a new `--consent-option-active-text` token). These captures
are of the real application, not a stand-in: the repository's own source run
under uvicorn in the test image against a disposable pgvector PostgreSQL
database migrated to head, an empty-but-for-one-synthetic-note vault, the local
panel login with a throwaway administrator account, and a client registered
through the server's own dynamic client registration. The consent screen was
reached through `/authorize` with PKCE, then "Read + Write" was selected.

Chromium headless shell, reduced motion. Desktop is 1280 × 900 (full page),
mobile is 390 × 844 (full page, touch emulation). The page address bar is not
in the images. Embedding was not configured, so the log shows unreachable-model
warnings; they are unrelated to the page. Browser console and page-error
collection was empty for all three captures, under the enforcing nonce CSP.

Measured computed colour of the selected title: light `rgb(87, 58, 176)`
(`#573ab0`), dark `rgb(224, 217, 248)` (`#e0d9f8`), matching the tokens. The
unit test `tests/test_consent_selected_title_contrast.py` pins the 4.5:1
contrast for all three theme blocks.

- `consent-light-desktop.png`, `consent-light-mobile.png`: the previously
  unreadable case, now legible.
- `consent-dark-desktop.png`: the dark theme, which gained the same token.

The images contain the fictional client "Example MCP Client", the destination
`client.example.com` (never contacted), a random client id and the date. No
real contact, credential, note, path or address bar. PNG chunks are only IHDR,
IDAT and IEND: no textual or EXIF metadata.

The dashboard line for excluded sync-conflict copies (#392) only appears when
`INDEX_EXCLUDE_CONFLICT_FILES=true` and a pass has counted a scope; it is off
here and not captured. Its logic is covered by `tests/test_issue_392_conflict_copies.py`.

## Source SHA-256 at capture

- `src/control_panel/templates/authorize.html`: `ef9d032c5b2881d43132fdfed90ddaa60eb0f2b11f5ab4a1740ad5c164bba94f`
- `src/control_panel/templates/_theme.html`: `3d01360f1137f547e8115ae752615c91c1a82fea79742baa9f5c0b014d63b0f4`
