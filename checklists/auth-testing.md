# Auth Testing Checklist

I use this checklist when I test login and session flow.

## Login

- Check weak password policy.
- Check brute force protection.
- Check error message. It should not reveal a valid username.
- Check forgot password flow.
- Check reset token expiry.

## Session

- Check session cookie flags. HttpOnly, Secure, SameSite.
- Check session timeout.
- Check logout. Old session should not work after logout.
- Check session fixation. Session id should change after login.

## Access control

- Test IDOR by changing the id in the request.
- Test horizontal access. User A should not see User B data.
- Test vertical access. Normal user should not open admin page.

## Notes

- Test in Burp Suite with two accounts.
- Save request and response for the report.
- Do not test on production without permission.
