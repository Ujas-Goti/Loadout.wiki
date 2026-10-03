# Validation

I used the W3C checkers (same engine as the W3Schools validators):

- HTML: https://validator.w3.org/nu/
- CSS: https://jigsaw.w3.org/css-validator/

**I will paste the live Google Cloud URL into both validators after hosting and replace these screenshots.** The assignment wants the hosted page checked, not only the local files.

I did not dump Bootstrap’s CSS into the checker. I did not write that file.

## HTML

Local `index.html` had no errors after I took the `/>` off the void tags (Vite’s starter had those).

![HTML](html-validator.png)

## CSS

`src/css/store.css` validates as CSS3. No errors.

I used to clamp card text with `-webkit-line-clamp`. The checker called that a vendor extension, so I switched to `max-height` and `overflow: hidden`.

Four warnings are left. They are not errors. The filled cyan buttons use the same color for background and border on purpose.

![CSS](css-validator.png)

After deploy, extra CSS warnings are likely Bootstrap getting bundled into the same `.css` file. I will note that on this page when I swap the live screenshots.
