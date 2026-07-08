# Shared Composite Actions

This repo contains composite GitHub Actions used by repos in `gbr-test-org`.

## Available Actions

### `setup-node/`
Sets up Node.js with caching and authentication. Internally uses `install-deps/`.

### `setup-python/`
Sets up Python with pip caching.

### `install-deps/`
Installs project dependencies (used internally by `setup-node/`).

### `lint/`
Runs linting for Node.js or Python projects.
