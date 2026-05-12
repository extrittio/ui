# Extrittio UI

Reusable frontend packages for Extrittio-style operations applications.

This repository owns the `@extrittio/*` UI package workspace:

| Package                      | Purpose                                                                    |
| ---------------------------- | -------------------------------------------------------------------------- |
| `@extrittio/app-shell`       | Application chrome, sidebar, top navbar, and error boundary.               |
| `@extrittio/command-palette` | Reusable command palette frame and keyboard handling.                      |
| `@extrittio/data-client`     | Backend-agnostic Axios client factory with token and unauthorized hooks.   |
| `@extrittio/interactions`    | Keyboard, focus-region, roving-focus, form-navigation, and shortcut hooks. |
| `@extrittio/navigation`      | Shared navigation, badge, project, and user types.                         |
| `@extrittio/theme`           | Theme provider and dark theme CSS custom properties.                       |
| `@extrittio/ui`              | Toolbar, status LED, search, filter pill, and empty-state primitives.      |

## Development

```bash
npm install
npm run build
npm run lint
npm run format:check
```

The packages build typed ESM output into each `packages/*/dist` directory. Generated `dist` folders are not committed.

## Release

Packages publish to GitHub Packages under the `@extrittio` scope.

```bash
npm run pack:packages
npm run publish:packages
```

The preferred release path is the GitHub Actions workflow in `.github/workflows/release.yml`, triggered by `ui-v*` tags or manual dispatch.

Consumer apps need:

```ini
@extrittio:registry=https://npm.pkg.github.com
```

See `docs/reusable-ui-github-packages.md` for the full consumer and publishing flow.
