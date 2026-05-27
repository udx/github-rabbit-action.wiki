# Rabbit Automation Action

Rabbit Automation Action is the public GitHub Marketplace entry point for deploying approved R2A infrastructure modules from GitHub Actions.

This wiki is the public module reference for the Marketplace action. It is generated from the private R2A module catalog, but only files committed under a module's `public/` directory are published here. That keeps implementation details, client-specific examples, and private defaults out of the public docs.

Current channel: `dev preview`.

## Supported Modules

- [AWS CloudFront Distribution](dev/modules/aws-cloudfront-distribution/readme) - Creates an AWS CloudFront distribution for a Rabbit-backed service.

## Source Policy

Public wiki pages are copied from `cd/terraform/modules/**/public/`. Module implementation files, defaults, and private examples stay in the R2A repository unless explicitly mirrored into a public file.
