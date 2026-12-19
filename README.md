# Convexio Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for Convexio Windows CLI tools.

## Setup

```powershell
scoop bucket add convexio https://github.com/convexio/scoop-bucket
```

## Available Tools

| Tool | Install Command | Project |
| --- | --- | --- |
| `stratactl` | `scoop install convexio/stratactl` | [Strataplane](https://strataplane.com) telemetry control plane CLI |
| `seponio` | `scoop install convexio/seponio` | [Seponio](https://www.seponio.com) fleet backup & data vault CLI |
| `excubioctl` | `scoop install convexio/excubioctl` | [Excubio](https://www.excubio.com) event correlation & on-call control plane CLI |
| `obsigio` | `scoop install convexio/obsigio` | [Obsigio](https://www.obsigio.com) enterprise agentic control plane CLI |

All Windows binaries are statically linked and Authenticode-signed via Azure Trusted Signing.
