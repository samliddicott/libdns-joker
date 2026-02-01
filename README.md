# libdns-joker

A **libdns provider** for the [Joker.com](https://joker.com) DNS API, enabling **DNS-01 ACME challenges** via Joker-managed domains.

This library implements the [`libdns`](https://github.com/libdns/libdns) interfaces and can be used by any libdns-compatible client (including Caddy).

---

## Features

- ✅ DNS-01 support for Joker.com
- ✅ Supports **API token authentication** (recommended)
- ✅ Supports **username/password authentication** (legacy)
- ✅ Configurable API endpoint (useful for testing/proxies)
- ✅ TXT record normalization
- ✅ Context-aware HTTP requests (clean shutdowns, cancellations)
- ✅ Batched RRset replacement per label/type to avoid data loss

---

## Requirements

- **Go 1.25+**
- A Joker.com account with DNS management enabled

---

## Usage (Go)

```go
import (
	"context"

	"github.com/libdns/libdns"
	"github.com/samliddicott/libdns-joker"
)

func main() {
	provider := joker.Provider{
		APIToken: "your_token_here",
	}

	_, _ = provider.AppendRecords(context.Background(), "example.com", []libdns.Record{
		{
			Type: "TXT",
			Name: "_acme-challenge",
			Value: "token",
			TTL: 300,
		},
	})
}
```

---

## Configuration

### API token (recommended)

```go
provider := joker.Provider{
	APIToken: "your_token_here",
}
```

### Username/password (legacy)

```go
provider := joker.Provider{
	Username: "your_username",
	Password: "your_password",
}
```

### Optional: Custom API endpoint

```go
provider := joker.Provider{
	APIToken: "your_token_here",
	Endpoint: "https://svc.joker.com/nic/replace",
}
```

If omitted, the endpoint defaults to:

```
https://svc.joker.com/nic/replace
```

---

## License

Apache-2.0 License

---

## Disclaimer

This project is **not affiliated with or endorsed by Joker.com**.
