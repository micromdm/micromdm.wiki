# Contributing
For now, reference the contributing [README](https://github.com/micromdm/micromdm/blob/master/CONTRIBUTING.md).

# Troubleshooting
This section will assist in troubleshooting issues that arise with your environment or Go tooling in the course of building micromdm.

## Common Errors

### Incorrect Go Version
```
$ go build
# github.com/micromdm/micromdm
./serve.go:232: unknown "net/http".Server field 'ReadHeaderTimeout' in struct literal
./serve.go:233: unknown "net/http".Server field 'IdleTimeout' in struct literal
./serve.go:275: srvURL.Hostname undefined (type *url.URL has no field or method Hostname)
./serve.go:333: undefined: tls.X25519
./serve.go:339: undefined: tls.TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305
./serve.go:340: undefined: tls.TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305
```

**FIX:** Install Go `1.8` from the [Go downloads page](https://golang.org/dl/).