# Home

CS 351 Project 1 — Ujas Goti

**Live site:** [[text](https://cs351-ujas-goti-project1.storage.googleapis.com/index.html#/)](https://cs351-ujas-goti-project1.storage.googleapis.com/index.html#/)

**Code:** https://github.com/Ujas-Goti/Loadout

Loadout is a fake PC gear shop. It runs in the browser only. No server, no database. The 25 products are in `src/data/products.json`. Cart and account sit in React state inside `App.jsx`.

I used hash URLs so each screen has an address without React Router. That still works on Google Cloud static hosting because the server always sends `index.html`.

| Page | Hash |
| --- | --- |
| Home | `#/` |
| Shop | `#/shop` |
| Product | `#/product/3` |
| Account | `#/account` |
| Create account | `#/create-account` |
| Cart | `#/cart` |

## Layout of the code

`main.jsx` loads Bootstrap CSS + JS, then my CSS from `src/css/store.css`, then `App`. `App` holds `view`, `cartItems`, `account`, and `signedIn`. Navigation and Footer wrap every page.

Folders:

- `src/views/` — Home, Shop, product, Account, Create account, Cart
- `src/components/` — ProductList, ProductCard, Cart, CartItem, Navigation, Footer
- `src/data/products.json`
- `src/css/store.css`
- `src/js/utils.js`
- `public/images/`

ProductList takes the full list as a prop and uses `.map()` to make a ProductCard. Shop shows 10 cards per page. Under that is a table of all 25 names, each name is a link to that product.

Cart uses `.map()` for CartItem. Each line stores product id, name, image, size, color, qty, and unit price. You cannot add until size and color are picked.

## What I wrote in JS

Hash change picks the view. `useState` in App is the cart. Create account and sign in validate on submit (`noValidate` so the browser does not hide my messages).
