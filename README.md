# sri-to-dist

[![Actions Status](https://github.com/Dintero/sri-to-dist/workflows/Release/badge.svg)](https://github.com/Dintero/sri-to-dist/actions)[![Actions Status](https://github.com/Dintero/sri-to-dist/workflows/CI/badge.svg)](https://github.com/Dintero/sri-to-dist/actions)[![npm latest version](https://img.shields.io/npm/v/@dintero/sri-to-dist/latest.svg)](https://www.npmjs.com/package/@dintero/sri-to-dist)

A tool to add subresource integrity (SRI) hashes to HTML files.

## Installation

```bash
npm install -g @dintero/sri-to-dist
# or
npx @dintero/sri-to-dist
```

## Usage

```bash
sri-to-dist -i input.html -o output.html
sri-to-dist --input input.html --output output.html --base-url https://example.com
```

### Options

- `-i, --input <file>`: Input HTML file (required)
- `-o, --output <file>`: Output HTML file (optional, defaults to stdout)
- `-b, --base-url <url>`: Base URL for resolving relative paths (optional)
- `-n, --no-remote <url>`: Optional flag, no remote sri files allowed
- `-v, --verify <url>`: Optional flag, verify that all sri resources from input have correct sha384 hashes

## License

MIT

## Security

Contact us at [security@dintero.com](mailto:security@dintero.com)

## Step 8: Build and test locally

```bash
npm install
npm run build
npm run test
npm link  # This makes your package available globally for testing
```

Now you can run:

```bash
sri-to-dist -i test.html
```

## Step 9: Publish to npm

```bash
npm login
npm publish
```

## Release

Releases are explicit: bump `version` in `package.json` on your branch
(feature branch or a dedicated one) and include it in the PR:

```sh
make bump-version              # patch, or BUMP=minor / BUMP=major
```

When merged to master, the release workflow (`make release`) publishes the package to npm and
creates the GitHub release/tag `v<version>` with generated release notes.
If the tag already exists, nothing is released.
