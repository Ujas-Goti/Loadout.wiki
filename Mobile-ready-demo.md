# Mobile ready demo

These shots are from my laptop. After Google Cloud is up I will take the same shots on the live URL (wide window, then Chrome DevTools at 375px) and replace them.

## Wide screen

Navbar is one row: Home, Shop, Account, Cart. Logo + name go home. Shop is three columns. Create account puts login/password on one row.

![Home desktop](home-desktop.png)

![Shop desktop](shop-desktop.png)

![Create account desktop](create-desktop.png)

## Phone (low resolution)

Navbar collapses. The hamburger opens the links in a vertical list (`navbar-expand-lg` + `navbar-toggler` + `collapse`). Cards go to one column (`col-12`). Form fields go full width. Footer stacks.

![Home mobile](home-mobile.png)

![Shop mobile](shop-mobile.png)

![Account mobile](account-mobile.png)

![Create account mobile](create-mobile.png)

## Bootstrap I actually used

I did not pick a Bootstrap theme. I used the library for layout and the menu.

**CSS**

- `container`, `row`, `g-4`, `col-12 col-sm-6 col-lg-4` — 1 column on a phone, 2 on a tablet, 3 on a desktop
- `navbar navbar-expand-lg navbar-dark` — links stay in a row from 992px up
- `navbar-toggler` — the button on small screens
- `collapse navbar-collapse` — the list that opens
- `form-control`, `form-select`, `is-invalid`, `invalid-feedback`
- `pagination` / `page-link`
- `d-flex flex-column flex-md-row` on the footer
- `table` for the list of 25 product name links

**JavaScript**

`main.jsx` imports `bootstrap/dist/js/bootstrap.bundle.min.js`. That file watches `data-bs-toggle="collapse"` and `data-bs-target="#mainNav"` on the hamburger. I did not write my own menu script. When you tap the button, Bootstrap adds/removes the `show` class on `#mainNav`.

## CSS I wrote for small screens

In `src/css/store.css`:

- under 992px, nav links are a column and full width
- cart line is photo + text under 768px; four columns from 768px up so qty buttons do not sit on the name
- `clamp()` on the big Loadout heading so it shrinks on a phone
