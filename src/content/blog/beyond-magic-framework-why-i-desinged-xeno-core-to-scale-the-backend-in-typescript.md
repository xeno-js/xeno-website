---
title: 'Beyond "Magic" Frameworks: Why I Designed Xeno.JS Core'
description: Explore the architectural ideas behind Xeno.JS Core, from explicit dependency injection to CQRS and transport-independent application logic.
keywords: "Xeno.JS, TypeScript, dependency injection, CQRS, application architecture"
author: "Xeno"
pubDate: 2026-09-24
canonical: "https://www.xeno-js.it/blog/beyond-magic-framework-why-i-desinged-xeno-core-to-scale-the-backend-in-typescript"
tags: ["TypeScript", "Architecture", "Open Source"]
---

## Why explicit architecture?

Xeno.JS Core grew from the desire to structure TypeScript applications without relying on decorator-based dependency injection or hidden registration. Explicit factories make the composition of services visible, while application code can remain separate from a particular HTTP transport.

## Separating application logic from infrastructure

Commands, queries, handlers and pipelines provide a way to organize use cases and cross-cutting behavior. Domain rules can remain independent of the framework, while adapters handle concerns such as HTTP and persistence. This separation requires registrations and types; it is not a promise of zero boilerplate or automatic freedom from technical debt.

The default Node context uses `AsyncLocalStorage` to carry request context through asynchronous work. Browser applications use a different integration: see the [Vue Plugin guide](/docs/vue/plugin-vue/).

## Composing the application

`XenoAppBuilder` queues registrations and builds the application. The [App Builder guide](/docs/fundamentals/app-builder/) shows the current API, and the [CQRS overview](/docs/application/cqrs/overview/) explains how handlers and the mediator fit together.

Xeno.JS also includes shared utilities, Vue integration and a CLI. Choose the components that fit the application rather than assuming every runtime exposes the same integrations.
