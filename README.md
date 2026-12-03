# Toos public pages

Static pages for the Toos app (Google Play requirements), served by GitHub Pages:

- https://toostheplace.com/privacy.html
- https://toostheplace.com/delete-account.html

Edit the HTML here, commit, push; Pages redeploys in about a minute.

## Smart link

- https://toostheplace.com/get sends an Android phone to Google Play and an iPhone or iPad to the App Store; a computer sees both buttons and the QR code.
- Add `?s=<name>` to say where the link was posted (`?s=facebook`, `?s=shop`). Google Play reports it as the campaign source. `?stay` keeps a phone on the page.
- `qr-get.svg` / `qr-get.png` encode `https://toostheplace.com/get?s=qr`. `share.png` is the picture shown when the link is posted on social media.
