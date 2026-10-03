# Templates and other code

I did not copy another student’s store. I used React, Bootstrap, Vite, Unsplash photos, and Cursor (an AI editor) for some of the typing.

## AI

Most of this is me. Cursor helped with the Vite folder, Bootstrap class names I could not remember, and grabbing Unsplash photos. I still changed a lot: shop name Loadout, the colors, the 25 products, cart rules, the account checks, and I dropped extra UI I did not want (a second row of nav buttons). Saying only “I used ChatGPT” would be wrong. I used Cursor in the editor.

## Libraries (not a design template)

I did not start from a store theme or HTML template. Bootstrap is a CSS/JS library [2]. React is the UI library [1]. Vite builds the files [3].

- React 19 — components, `useState`, props. I wrote the files under `src/views` and `src/components`.
- Bootstrap 5 — grid, navbar collapse, forms, pagination. My look is in `src/css/store.css` (dark background, cyan buttons).
- Vite 8 — `npm run dev` and `npm run build`.

No React Router. The navbar collapse is Bootstrap’s documented pattern: `data-bs-toggle="collapse"` and `data-bs-target="#mainNav"` plus `bootstrap.bundle.min.js` in `main.jsx` [2].

Photos are from Unsplash [4], saved in `public/images/`. I am not claiming those pictures.

How Bootstrap works here: the CSS file sets a 12-column grid. `col-lg-4` means four of twelve columns on a large screen, so three cards in a row. Under the `lg` breakpoint the class `col-12` takes the full row. The JS bundle listens for clicks on the hamburger and toggles `show` on the collapsible list.

## Folders

CSS is in `src/css`. Helpers are in `src/js`. Products are in `src/data`. Images are in `public/images`. That matches the “put CSS, JS, and product data in directories” note.

## References

[1] Meta Platforms, Inc., "React," v19, 2025. [Online]. Available: https://react.dev/

[2] M. Otto, J. Thornton, and Bootstrap contributors, "Bootstrap 5," v5.3, 2024. [Online]. Available: https://getbootstrap.com/docs/5.3/getting-started/introduction/

[3] VoidZero Inc. and Vite contributors, "Vite," v8, 2025. [Online]. Available: https://vite.dev/

[4] Unsplash, Inc., "Unsplash License," 2025. [Online]. Available: https://unsplash.com/license

[5] W3C, "Markup Validation Service," 2025. [Online]. Available: https://validator.w3.org/nu/

[6] W3C, "CSS Validation Service," 2025. [Online]. Available: https://jigsaw.w3.org/css-validator/

[7] Anysphere, Inc., "Cursor," 2026. [Online]. Available: https://cursor.com/

[8] W3Schools, "HTML Validator" and "CSS Validator," 2025. [Online]. Available: https://www.w3schools.com/html/html_validate.asp
