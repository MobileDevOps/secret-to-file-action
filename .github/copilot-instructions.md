# Copilot Instructions

## Project overview

GitHub Action that writes a base64 encoded secret to a file and deletes the file at the end of the job.

## Tech stack

- TypeScript on the Node.js runtime set in `action.yml`
- `@actions/core` is the only runtime dependency
- esbuild bundles `src/main.ts` and `src/post.ts` to `dist/`

## Conventions

- `src/main.ts` creates the file, `src/post.ts` deletes it. Logic without side effects belongs in `src/secret-file.ts`
- Run `npm run build` after every change in `src/` and commit `dist/`. Never edit `dist/` by hand
- Never log the content of the secret
- Inputs, outputs and their defaults are public API
- Keep `@types/node` and `.nvmrc` on the Node.js version of `action.yml`

## Testing

- Unit tests with Vitest in `tests`
- Run all checks with: `npm run all`
- `.github/workflows/ci.yml` also runs the action itself on macOS and Linux
