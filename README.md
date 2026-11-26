# proxy

Go package for fetching and rotating proxy lists.

`Manager` adds proxies, health-tests them, ranks the good ones and hands out a working proxy plus HTTP client via `GetGoodProxy`. Unhealthy proxies are punished, banned after repeated failures and eventually forgiven. Optional auto-testing and auto-refresh keep the pool current.

## Install

```bash
go get github.com/chneau/proxy/v2
```

## Test

```bash
go test ./...
```

The exported API is in `proxy.go`; supporting parsers live under `pkg/`.

## License

MIT
