# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Hindcast masks treat a work published on the cut date as future, and an undated seed no longer disables the date filter.

### Changed

- State the license: proprietary, all rights reserved. Earlier versions named no license.
- Pin guardrails 1.15.0, github-scaffold 1.12.0, and methodologies 1.11.1.
- One uv workspace and one lockfile at the repository root.
- Retire the local TypeScript proposal. The org node pack covers JavaScript and TypeScript.
