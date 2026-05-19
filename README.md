# Auth & AuthZ — Frontend Security Deep Dive

Single-file interactive HTML lesson about authentication and authorization in frontend apps.

## What’s inside

- AuthN vs AuthZ
- Sessions, cookies, and `HttpOnly`
- Bearer tokens, access/refresh flows
- JWT structure and interactive decoding
- OAuth 2.0, OIDC, PKCE, and BFF patterns
- React examples for protected routes
- XSS, token storage, and practical do/don’t guidance

## How to use

Open `auth.html` directly in a browser, or serve it with any static file server.

Example:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/auth.html
```

## Notes

- The page uses Google Fonts, so an internet connection helps the intended look.
- The interactive JWT decoder is for learning only.
- The content is designed as a frontend study resource, not a production auth implementation guide.
