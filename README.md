# Dellivery NDR Rescue

## Setup

```bash
npm install
```

This also installs the Git hooks.

## Commit messages

Commits follow [Conventional Commits](https://www.conventionalcommits.org), checked by a Husky `commit-msg` hook running commitlint:

```
<type>(<optional scope>): <description>
```

Allowed types: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.

Example: `feat(tms): retry writes with the same idempotency key`
