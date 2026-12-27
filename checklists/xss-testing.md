# XSS Testing Checklist

Cross-site scripting (XSS) happens when user input is shown in a page
without proper encoding. Test only in a lab or on a target you are
authorized to test.

## Where to look

- [ ] Search boxes and search result pages
- [ ] Comment forms, reviews, and forum posts
- [ ] Profile fields such as name, bio, and website URL
- [ ] Error messages that repeat the input back
- [ ] URL parameters that are reflected in the page
- [ ] File names and uploaded file descriptions
- [ ] Admin panels that display user-submitted data

## Types to check

- [ ] Reflected XSS: input comes back in the same response
- [ ] Stored XSS: input is saved and shown later to other users
- [ ] DOM-based XSS: client-side JavaScript writes input into the page

## Basic approach

1. Send a simple unique string, for example `xssprobe123`.
2. Check where the string appears in the page source.
3. Note the context: HTML body, attribute, or JavaScript.
4. Try a harmless marker with special characters, such as `<b>test</b>`.
5. See if characters like `<`, `>`, `"`, and `'` are encoded or removed.

## Simple payloads for a lab

- `<script>alert(1)</script>`
- `<img src=x onerror=alert(1)>`
- `<svg onload=alert(1)>`
- `" onmouseover="alert(1)` for attribute context
- `';alert(1);//` for JavaScript string context

Use `alert(document.domain)` instead of `alert(1)` when you need to
show which origin the script ran on.

## Context checks

- [ ] HTML context: can you inject a new tag?
- [ ] Attribute context: can you break out of the quotes?
- [ ] JavaScript context: can you break out of the string?
- [ ] URL context: does a `javascript:` link get accepted?
- [ ] Check if input lands inside a comment or a textarea

## Filter bypass ideas

- [ ] Try different case, for example `<ScRiPt>`
- [ ] Try other tags and events, such as `svg`, `body`, or `details`
- [ ] Try encoding the input once, and then twice
- [ ] Check if only the word `script` is blocked
- [ ] Try payloads without spaces or without quotes

## Impact to think about

- Session hijacking if cookies are not protected
- Actions performed as the victim user
- Fake login forms and phishing inside a trusted page
- Stored XSS in an admin panel is usually more serious

## Reporting

- [ ] Give the exact URL and parameter or field
- [ ] Include the payload you used
- [ ] Add a screenshot showing the alert box
- [ ] Explain who can trigger it and who is affected
- [ ] Suggest output encoding and a Content Security Policy
