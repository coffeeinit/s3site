# s3site

Serve static websites from tar.gz archives in S3.
Sites are explicit. No bucket scan, no discovery mode.
Each declared hostname maps to one S3 object key.
Hot reload polls S3 and swaps sites in place.

## Install

```bash
go install github.com/coffeeinit/s3site/cmd/s3site@latest
```

Go 1.27.5 is the target toolchain.

## Use

Declare sites in JSON:

```json
{
  "sites": [
    { "hostname": "example.com" },
    { "hostname": "docs.example.com", "key": "sites/docs.tar.gz" }
  ]
}
```

A site with no `key` uses `<prefix><hostname>.tar.gz`.

```bash
s3site \
  -bucket static-assets \
  -prefix sites/ \
  -region us-east-1 \
  -sites-config /etc/s3site/sites.json \
  -control-socket /run/s3site/control.sock \
  -listen 127.0.0.1:9001 \
  -poll 10m
```

Credentials come from flags, env vars, or the IAM role.
Custom endpoints work with `-endpoint` (MinIO and similar).
Storage is memory by default. `-storage disk` uses disk.

Refresh one site through the local control socket:

```bash
s3site refresh -socket /run/s3site/control.sock example.com
```

## Test

```bash
go vet ./...
go test ./...
```

The integration test needs a live S3 endpoint.
Set `AWS_S3_ENDPOINT` to run it.

## Origin

Fork of s3site by rhnvrm (github.com/rhnvrm/s3site).
License: BSD-2-Clause per the original README. See `LICENSE`
and `NOTICE.md`. The source zip held no LICENSE file.
Verify the copyright holder before a public push.
CoffeeInit changes: see `NOTICE.md`.
