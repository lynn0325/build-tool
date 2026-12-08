# build-tool

A small, harmless GitHub Action that writes a **build info file** (commit hash and build time)
into a web source folder.

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `target-dir` | no | `.` | Web source folder where the build info file is written. |
| `file-name`  | no | `build-info.json` | Name of the file to write. |

## Outputs

| Name | Description |
|------|-------------|
| `info-file` | Path to the build info file that was written. |

## Usage

```yaml
- uses: lynn0325/build-tool@v1
  with:
    target-dir: ./public
```

This writes `./public/build-info.json` containing the commit SHA, build time and ref.
