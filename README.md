# bcss-email-assets

Public images and templates for blueCaribou Software Solutions email signatures and out-of-office replies.

Everything here is public so that email recipients can load the images. Only put files here that are meant to be seen by anyone: no client data, credentials or internal documents. Brand masters, strategy and the website plan live in the private `mybluecaribou/mybcss` repo.

## Structure

```
email-signature/
  bcss-logo-horizontal-440.png  Official horizontal logo, 440x156 (displayed at 220x78). Current.
  bcss-logo-240.png        Square logo, 240x240. Retired; kept so earlier sent emails still load it.
  chad-jongeneelen.html    Chad's signature (Gmail: Signature 2027)
out-of-office/
  chad-jongeneelen.html    Chad's vacation responder (message only)
campaigns/
  holiday/
    holiday-header-1200.png  Year-neutral client holiday email header (1200x600, displayed at 600x300)
    holiday-footer-1200.png  Matching footer banner (1200x500, displayed at 600x250)
    social/
      holiday-social-portrait-1080x1350.png   Instagram and Facebook feed (4:5)
      holiday-social-square-1200x1200.png     LinkedIn (1:1)
      holiday-social-landscape-1600x900.png   X (16:9)
```

Campaign images follow the same rule as signature images: never rename or delete one that a sent campaign uses. They are year-neutral so the same files are reused every year.

Gmail adds the person's default signature to vacation replies automatically, so out-of-office files contain the message only (adding a signature makes it appear twice). After pasting, replace the bracketed return date and remove the brackets.

Add one HTML file per person in `email-signature/`, named `firstname-lastname.html`, copied from an existing one.

## Image addresses

Signatures load images from:

```
https://raw.githubusercontent.com/mybluecaribou/bcss-email-assets/main/email-signature/<file>
```

Do not rename, move or delete an image once a signature uses it. Emails already sent still point to the old address, so the logo would break in them. To change the logo, add a new file with a new name and update the signatures.

## Brand

- Cyan `#00AEEF`, grey `#A8A8A8` (wordmark), body text `#333333` / `#666666`, links `#0079AA` (darker cyan for readable small text).
- Arial/Helvetica only: email clients do not load web fonts reliably.
- One image per signature; everything else is live text so the signature still reads when images are blocked.

## Installing a signature in Gmail

1. Open the person's HTML file in a web browser (download it, then open it).
2. Select all (Ctrl+A) and copy (Ctrl+C).
3. In Gmail, go to Settings > See all settings > General > Signature, create or select the signature, paste into the editor (Ctrl+V) and click Save Changes.

Do not paste the HTML code itself; Gmail's editor only takes the formatted version.

## Layout and mobile

Signatures use a stacked layout (name and title, cyan rule, horizontal logo, then contact details), matching blueCaribou Chartered Accountants' signature style. Every line break is fixed and the widest line fits a 320px phone screen, so the signature looks identical on desktop and mobile. Keep lines short when editing: the longest line is the address.
