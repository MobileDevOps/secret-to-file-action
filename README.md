![Secret to File: use secret files in your GitHub Actions workflow](docs/social.png)

# Secret to File

[![CI](https://github.com/MobileDevOps/secret-to-file-action/actions/workflows/ci.yml/badge.svg)](https://github.com/MobileDevOps/secret-to-file-action/actions/workflows/ci.yml)
[![GitHub Marketplace](https://img.shields.io/badge/marketplace-secret--to--file-purple?logo=github)](https://github.com/marketplace/actions/secret-to-file)
[![Release](https://img.shields.io/github/v/release/MobileDevOps/secret-to-file-action)](https://github.com/MobileDevOps/secret-to-file-action/releases)
[![License: MIT](https://img.shields.io/github/license/MobileDevOps/secret-to-file-action)](LICENSE)

Builds often need files that don't belong in the repository, such as certificates, key stores or license files. GitHub secrets can only store text, not files. This action solves that: you store the file as a base64 encoded secret, and the action writes it back to a file during the job.

## How it works

1. You encode the file with base64 and save the text as a GitHub secret.
2. The action decodes the secret and creates the file in your job.
3. Your build steps use the file.
4. At the end of the job, the action deletes the file, also if the build failed.

## Encode a file

macOS:

```bash
base64 -i <file> -o <file>.base64
```

Linux:

```bash
base64 <file> > <file>.base64
```

## Usage

[Create a secret](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets), for example `FILE_CONTENT`, and paste the base64 text as its value:

![Form to create a secret in the GitHub settings](./docs/create-secret.png)

Then use the action in your workflow:

```yaml
on: [push]

jobs:
  main:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v7
      - name: Secret to File
        id: secret
        uses: MobileDevOps/secret-to-file-action@v2
        with:
          base64-encoded-secret: ${{ secrets.FILE_CONTENT }}
          filename: "hello-world.sh"
          is-executable: true
          working-directory: "./a/b/c"
      - run: ./a/b/c/hello-world.sh
      # the absolute path of the created file is also available as an output:
      - run: echo "${{ steps.secret.outputs.file-path }}"
```

## Inputs

| Input                   | Required | Default | Description                                                    |
| ----------------------- | -------- | ------- | -------------------------------------------------------------- |
| `base64-encoded-secret` | yes      | –       | Base64 encoded content for the file                            |
| `filename`              | yes      | –       | Name of the file for the content (may contain sub-directories) |
| `is-executable`         | no       | `false` | Marks the created file as executable (`chmod 755`)             |
| `working-directory`     | no       | `.`     | Folder path for the created file (created if it doesn't exist) |

## Outputs

| Output      | Description                       |
| ----------- | --------------------------------- |
| `file-path` | Absolute path of the created file |

## Notes

- Requires a runner with Node.js 24 action support (any current GitHub-hosted runner).
- The input is validated: empty or invalid base64 fails the step with a clear error instead of writing a broken file.
- `filename` must resolve to a path inside `working-directory` — values like `../escape.txt` are rejected. The `working-directory` itself is not restricted (absolute paths like `/tmp/build` are fine), since it is chosen explicitly by you.

- GitHub limits a secret to 48 KB. Base64 makes a file about a third larger, so the file can have up to about 36 KB.

## Update from v1 to v2

The inputs are the same, so you only change `@v1` to `@v2`. Two things are stricter in v2: invalid base64 and a `filename` outside of `working-directory` now fail the step. `v1` runs on the outdated Node.js 16 and gets no updates.

## Contributing

Contributions are welcome. Please read the [contributing guide](.github/CONTRIBUTING.md) and the [code of conduct](.github/CODE_OF_CONDUCT.md) first. For help, see [SUPPORT](.github/SUPPORT.md).

## License

[MIT](LICENSE)
