---
title: CSRF Token Service
description: Learn how Xeno.JS generates and validates user-bound CSRF tokens and how they fit into the middleware flow.
keywords: [Xeno.JS, CSRF, token, HMAC, nonce]
tags: [security, middleware, csrf]
---

## User-bound tokens

`CsrfTokenService` generates and validates signed tokens bound to a user ID. The DI container creates it with the CSRF secret from the middleware configuration. Configure CSRF through `XenoAppBuilder.addMiddlewares()`; you do not need to construct the service yourself. See [CSRF Middleware](/docs/security/middlewares/csrf-middleware/).

## Generation and validation

`generate(subject)` creates 32 random bytes, encodes them as a base64url nonce, and signs `subject.nonce` with HMAC-SHA256 using the configured secret. The token has the form `nonce.signature`.

`validate(token, subject)` splits the token at the first dot and returns `false` if the nonce or signature is missing. It recomputes the signature for the supplied subject, returns `false` if the two encoded signatures differ in length, and otherwise compares them with a timing-safe comparison. Tokens have no expiration timestamp, so a token stays valid for its subject until the secret changes.

## Request checks

The CSRF middleware applies these checks to `POST`, `PUT`, `DELETE` and `PATCH` requests, unless the route disables CSRF:

1. The request header token and the cookie token must both be present.
2. The two tokens must match.
3. The request must have an authenticated `identity.userId`, and the header token must validate for that user ID.

A failed check returns `403 Forbidden` with the details `CSRF token missing`, `CSRF token mismatch` or `CSRF token invalid`.

Keep the signing secret on the server, and use the same secret on every instance that validates the same tokens. CSRF protection complements authentication and authorization; it does not replace either.
