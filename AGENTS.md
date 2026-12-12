# AGENTS.md

## Project
Biblionet: a static, Spanish-language bookstore front end (plain HTML + CSS + JS, no framework or bundler). Catalog and orders live in Supabase, accessed through PostgREST `fetch`. There is **no** `package.json`, build step, test suite, linter, or formatter — don't look for or invent commands for them; verify in a browser.

## Run and verify
- Serve the folder over HTTP (e.g. `py -m http.server 8000`) and open `http://localhost:8000/`; avoid `file://`.
- Smoke test: `index.html` (cards + genre filters) → `detalle.html?id=1` → add to cart → `carrito.html` (totals) → `fin-compra.html` (order insert) → `cuenta.html` (history row). Watch the DevTools console; failures are logged there.
- `detalle.html` requires `?id=<libro id>`; without it the page shows an error. `fin-compra.html?id=<id>` buys one book, while no query string buys the cart.

## Code layout
- `biblionet.js` is the only JS file, loaded with `defer` on every page except `contacto.html`. It is a classic script, not a module. Feature blocks self-start only when their root element exists (`#catalogo_productos`, `#detalle_libro`, `.productos_carrito tbody`, `.finalizar_compra`, `.historial_compras tbody`). Add behavior as another guarded block here, or wrap any new classic script in an IIFE — top-level `const`s are shared across scripts.
- Header/nav/footer are copy-pasted into each of the 6 HTML files; there is no templating. Update all pages when changing them.
- `index.html` = catalog + multi-select genre filters; `detalle.html` = single product + random 3-book mini catalog; `carrito.html` = cart; `fin-compra.html` = checkout; `cuenta.html` = static profile + order history. Only one `detalle.html` exists now; the old per-book detail pages are gone.
- `style.css` is one file with numbered sections and a `:root` token set (green/cream palette, spacing, radii). Add page rules as a new numbered section and reuse the variables instead of raw values.

## Data and state gotchas
- Supabase URL/key are hard-coded at the top of `biblionet.js` (publishable anon key, intended for this class project). Tables: `libros` and `compras`. If reads/writes start returning 401/403, check Supabase RLS policies/dashboard, not just the front end.
- The signed-in user is fake and hard-coded: `ID_CUENTA = 'Fulano_213'` in `biblionet.js`, with matching text in `cuenta.html`. There is no auth/session; changing the account means editing both.
- Cart state lives in `localStorage` under `carritobibionet` (yes, that spelling). Renaming the key silently drops existing carts.
- Shipping only applies to physical formats; `esFormatoFisico()` handles accents. `envio` may arrive as `"$8.964,00"`, so parse it with `numeroDePrecio()` rather than `Number()`. Money is displayed as `$` + `toFixed(2)`.
- `libros.genero` is a free-form string like `#CienciaFicción, #Aventura`; genre parsing/normalization (including CamelCase splitting) lives in `biblionet.js`. Filtering is OR across selected genres.
- Checkout inserts one `compras` row per cart item and clears the cart only when the purchase came from the cart (no `?id=`). All writes happen client-side with the anon key.

## Conventions
- Keep UI copy, comments, and identifiers in Spanish; follow existing naming (Spanish `snake_case` classes/ids, `camelCase` JS).
- Files are UTF-8 without BOM and contain accented characters; edit with tools that preserve encoding (avoid PowerShell `>` redirection).
- Only checkout is functional. The contact form (no JS, posts to `#`) and the "Cerrar sesión" button are static placeholders.
- `prediction.md` is the student's assignment roadmap, not current-behavior documentation; don't assume its items are implemented.

## Git workflow
- This is a personal copy of the course template (not a fork). Work on a feature branch, never `main`, then push and open a PR in this same repo; `README.MD` has the full flow.
- `.github/pull_request_template.md` requires the full AI chat history in the "Prompt usado y historial con Open Code" section; keep that in mind when preparing a PR.
