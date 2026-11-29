---
title: IP Masking and Logging Privacy
description: Understand how Xeno.JS masks client IP addresses in logging context and the limits of this privacy measure.
keywords: [Xeno.JS, GDPR, IP masking, logging, privacy]
tags: [logging, privacy, security]
---

## IP addresses in log context

Before logger providers receive a message, Xeno.JS builds a restricted logging context from the current request. The `network.clientIp` field is passed through `HttpHelper.maskIp()`. The other fields are copied as they are: `identity.userId`, `identity.tenantId`, `network.requestId`, `network.path`, `network.origin`, the `tracing` fields and `messaging`. See [Logging Overview](/docs/application/logging/overview/) for the full context.

`maskIp()` behaves as follows:

- **IPv4:** if the address has exactly four dot-separated parts, the last part becomes `x`. For example, `192.168.1.150` becomes `192.168.1.x`.
- **IPv6 and other colon-separated values:** the last colon-separated segment becomes `x`.
- **Anything else:** returned unchanged. An IPv4 address with a different number of parts, for example, is not masked.
- **Missing value:** returns `undefined`.

The helper does not validate IP addresses and does not guarantee anonymization. See [HttpHelper](/docs/utils/http/).

## Privacy limits

Masking the client IP does not make logs GDPR-compliant on its own. `identity.userId`, `identity.tenantId`, `network.path`, `network.origin`, `requestId` and tracing identifiers are not masked and can identify a person or a session. Application messages, errors and provider-specific telemetry can also contain sensitive data; IP masking does not sanitize them.

Do not include credentials, cookies, tokens, request bodies or other sensitive values in log messages. Review provider-side filtering, access controls, retention and any applicable legal requirements for your application.
