# Sancert email signature

A page for the Sancert team to build, copy and install their email signature, in a regular or Christmas version.

- `index.html`: the signature builder. Fill in name, job title, email and numbers, pick Regular or Christmas, copy the signature, then follow the install steps for Outlook, Gmail, Apple Mail or phones.
- `signature.html`: Matthew Swart's signature (Christmas version) as a standalone HTML file.

## Images

The signature loads its logos from `https://sancert.global/wp-content/uploads/2026/12/`:

- `sancert-seal-email_1.gif` (regular)
- `sancert-ornament-email_1.gif` (Christmas)

Keep those files in the website's media library. Renaming or deleting them breaks every signature.

## Editing

- **On the page:** change the details in the form, pick the version, then copy again.
- **In `signature.html`:** the name, job title, phone, mobile and email sit straight after the `<!-- NAME -->`, `<!-- TITLE -->`, `<!-- PHONE -->`, `<!-- MOBILE -->` and `<!-- EMAIL -->` markers. Lines left empty on the page are left out of the file. Every link is an `href` value. Phone links are written `tel:+27210000000`, with no spaces.
- **After 4 January 2027:** switch to Regular on the page and copy again, or in `signature.html` delete everything from `<!-- FESTIVE START -->` to `<!-- FESTIVE END -->` and change `sancert-ornament-email_1.gif` to `sancert-seal-email_1.gif`.
