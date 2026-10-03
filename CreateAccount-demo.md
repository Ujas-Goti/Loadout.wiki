# CreateAccount demo

Video: (YouTube link after I record)

The form is `src/views/CreateAccountView.jsx`. I set `noValidate` so my JS runs instead of the browser bubbles. Errors use Bootstrap `is-invalid` and `invalid-feedback`.

Required: login, password, email.  
Optional: street, city, state, ZIP, phone. If I fill any address field, all four have to be valid. If I type a phone, it has to be 10 digits.

## What the video shows

1. Submit blank. Required errors on login, password, and email. Address and phone stay quiet.

2. Submit junk (`ab`, `short`, `ujas@`, street `12`, state `California`, ZIP `945`, phone `555`). Format errors: login 3–20 starting with a letter, password 8+ with a letter and a number, email shape, full address, 10-digit phone.

3. Submit a real one (`Ujas351` / `Loadout99` / `ujas@csueastbay.edu`, Hayward address, `5105550147`). It goes to Account signed in. Phone shows as `510-555-0147`.
