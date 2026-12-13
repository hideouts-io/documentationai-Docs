# Hideouts documentation workspace

Editable MDX documentation and navigation configuration for a Hideouts documentation site. This repository contains documentation content, not the application source or an installable Hideouts product.

> **Current state:** the checked-in pages are AI-generated starter content. Several pages explicitly contain sample descriptions and instructions to replace them. Treat them as drafts, not verified capability, authentication, API or release documentation.

## Contents

- [Start here](#start-here)
- [Content tour](#content-tour)
- [Editing and verification](#editing-and-verification)
- [Limits and privacy](#limits-and-privacy)
- [Contributing and licensing](#contributing-and-licensing)

## Start here

1. Read [the introduction](introduction.mdx) and [quickstart](quickstart.mdx) as draft copy.
2. Compare a proposed claim with the relevant application's current public README and release before publishing it.
3. Edit the appropriate MDX page and update [documentation.json](documentation.json) if navigation changes.
4. Review the rendered result in the documentation platform before publication. This checkout has no package manifest, local renderer or automated build/test command.

For current public projects and source links, use [hideouts.io](https://hideouts.io/). A documentation draft does not establish that a feature is implemented or released.

## Content tour

| Area | Source | Purpose |
| --- | --- | --- |
| Getting started | [Introduction](introduction.mdx), [Quickstart](quickstart.mdx) | Draft landing and first-use guidance |
| Core concepts | [Apps](apps.mdx), [Evidence capture](evidence-capture.mdx) | Draft product and evidence workflow explanations |
| Guides | [Authentication](authentication.mdx) | Draft authentication guidance; verify against the actual product |
| Support | [Help center](help-center.mdx) | Draft help navigation and support topics |
| Updates | [Changelog](changelog.mdx) | Draft release-history content; not an authoritative release record |
| Navigation | [Configuration](documentation.json) | Tabs, groups, page paths and brand colors |

The navigation configuration also refers to an OpenAPI path and help-center child pages. Verify that each target exists before exposing it as a working endpoint or guide. There is no application UI screenshot in this repository; an editorial documentation page is not runtime proof of an app.

## Editing and verification

Use an editor with MDX and JSON support. Preserve front matter and platform components such as `Image`, `Card` and `Callout`; plain Markdown preview may not render these components.

Before submitting a change:

- Parse `documentation.json` as JSON and check every configured page against the repository tree.
- Check relative links, headings, image descriptions and external destinations.
- Replace sample text with source-backed instructions, or keep the draft label visible.
- Review desktop, narrow-screen and keyboard navigation in the actual documentation renderer.
- Keep observed source behavior, released binaries and unverified examples clearly distinguished.

No local renderer or CI workflow is supplied here. Do not report a rendered-site check as passed until it has actually run in the intended platform.

## Limits and privacy

This content includes external image references. Confirm permission, availability and privacy implications before publishing or importing those images. Do not place credentials, private repository URLs, customer information or unreleased implementation details in documentation examples. Use authored synthetic data for walkthroughs.

Changing these files does not deploy an application, create an authentication service or establish the draft API endpoints. Publication is a separate reviewed platform operation.

## Contributing and licensing

Submit focused documentation changes with the source and release used to verify each product claim. For account-wide contribution expectations, see the [shared contribution guide](https://github.com/hideouts-io/.github/blob/main/CONTRIBUTING.md). Report sensitive security matters through the affected project's documented private channel.

No license file is present in this repository. Do not infer a reuse license from the fact that the repository is public.
