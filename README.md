# Early-access waitlist page

One static page, served by GitHub Pages from the `main` branch.

- `index.html` is the whole page: words, styles, the sample drawing and the sign-up script.
- `fonts/` holds the Barlow typefaces (SIL Open Font License, see `fonts/OFL.txt`).
- Sign-ups are posted to a Google Form. The form's ID and the number of each
  question live in the `SIGNUP` block near the bottom of `index.html`. If a
  question is added to or removed from the form, that block has to change too.
- A link ending in `?src=tiktok` (or any other word) records that word with the
  sign-up, so each place the link is posted can be told apart.
