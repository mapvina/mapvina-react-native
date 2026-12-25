<p align="center">
  <a href="https://mapvina.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://avatars.githubusercontent.com/u/282217237?s=400&u=edd583b269cdb491b5775bdf10978cde217b841e&v=4">
      <source media="(prefers-color-scheme: light)" srcset="https://avatars.githubusercontent.com/u/282217237?s=400&u=edd583b269cdb491b5775bdf10978cde217b841e&v=4">
      <img alt="MapVina Logo" src="https://avatars.githubusercontent.com/u/282217237?s=400&u=edd583b269cdb491b5775bdf10978cde217b841e&v=4" width="200">
    </picture>
  </a>
</p>

# MapVina React Native

> **Verification 04/10/2026 — PUBLIC ANDROID INTEGRATION BLOCKED.**
> main source `1.0.1`; npm latest `@mapvina-com/mapvina-react-native@1.0.2`.
> See [verified setup, evidence and limitations](docs/verification/2026-10-04/README.md) before following older examples.
> No new SDK was published by this documentation update.

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](/LICENSE.md)
[![Version](https://img.shields.io/npm/v/@mapvina-com/mapvina-react-native)](https://www.npmjs.com/package/@mapvina-com/mapvina-react-native)
[![Actions](https://img.shields.io/github/actions/workflow/status/mapvina/mapvina-react-native/release.yml?label=Actions&branch=main)](https://github.com/mapvina/mapvina-react-native/actions/workflows/release.yml?query=branch:main)

_React Native library for creating maps
with [MapVina Native for Android & iOS](https://github.com/mapvina/mapvina-native)._

This project originated as a fork of [rnmapbox](https://github.com/rnmapbox/maps), a community-maintained
React Native library for building maps with the Mapbox iOS and Android mobile SDKs. The original library
supported both Mapbox and MapVina for some time, but as the MapVina and Mapbox SDKs have
diverged, it has become necessary to separate the projects into specific wrappers by underlying renderer.

<p align="center">
    <img src="/docs/static/screenshots/index/device-android.png"
         alt="Indoor Building Map Android"
         height="320"
          />
    <img src="/docs/static/screenshots/index/device-ios.png"
         alt="Indoor Building Map iOS"
         height="320"
          />
</p>

## Installation

```bash
npm install @mapvina-com/mapvina-react-native
```

> [!NOTE]
> The npm scope is `@mapvina-com` (with a dash), not `@mapvina`.

## Documentation

- [React Native integration guide](https://github.com/mapvina/mapvina-document-reactnative) (Vietnamese) — verified setup, evidence and limitations
- [MapVina API services documentation](https://docs.mapvina.com)

## Contributing & Development

Read the [CONTRIBUTING](/CONTRIBUTING.md) guide in order to get familiar with how we do things around here and
set up your local development environment.

## Getting Help

- **Have a bug to report?** [Open an issue](https://github.com/mapvina/mapvina-react-native/issues). If possible, include the library version, a full log, and a project that shows the issue.
- **Have a feature request?** [Open an issue](https://github.com/mapvina/mapvina-react-native/issues/new). Tell us what the feature should do and why you want the feature.
