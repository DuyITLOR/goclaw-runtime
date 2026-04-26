# GoClaw Runtime Image

Repo này dùng GitHub Actions để build image GoClaw public từ source upstream:

```text
https://github.com/nextlevelbuilder/goclaw.git
```

Workflow sẽ publish image:

```text
ghcr.io/duyitlor/goclaw-runtime:latest
```

## Backend Env

Sau khi workflow chạy thành công và package public, dùng:

```env
GOCLAW_IMAGE="ghcr.io/duyitlor/goclaw-runtime:latest"
```

## Local Source

Folder `source/` nếu có chỉ để debug local, không commit vào repo này.

## Publish

Push lên branch `main`, hoặc vào GitHub Actions chạy manual workflow:

```text
Publish GoClaw Runtime
```
