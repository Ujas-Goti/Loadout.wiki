# Validation

I used the W3C checkers (same engine as the W3Schools validators):

- HTML: https://validator.w3.org/nu/
- CSS: https://jigsaw.w3.org/css-validator/

I checked the hosted page:

https://cs351-ujas-goti-project1.storage.googleapis.com/index.html

## HTML

The live `index.html` has no errors and no warnings. Earlier I had to take the `/>` off the void tags because Vite’s starter used those.

![HTML](html-validator.png)

## CSS I wrote

`src/css/store.css` validates as CSS3. No errors.

I used to clamp card text with `-webkit-line-clamp`. The checker called that a vendor extension, so I switched to `max-height` and `overflow: hidden`.

Four warnings are left. They are not errors. The filled cyan buttons use the same color for background and border on purpose.

![CSS](store-css-validator.png)

## CSS on the live site

Vite puts Bootstrap and my CSS in one file (`assets/index-DGL-Y5lS.css`). Pasting the live URL into the CSS checker reports 2 parse errors and a lot of vendor-extension warnings (`-webkit-autofill`, `-webkit-any`, CSS variables). Those lines are Bootstrap. I did not write that file, so I am not treating those as my errors.

![Live CSS](css-live-validator.png)
