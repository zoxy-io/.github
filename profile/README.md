A reverse proxy, a load generator, and the Zig libraries they are built on.

### [zoxy](https://github.com/zoxy-io/zoxy)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zoxy-io/.github/main/profile/engine-dark.svg">
    <img width="660" alt="An animated isometric drawing of zoxy's engine: requests pass an accept gate, hold a pool slot while they ride the ring around one core, and go out to four origins; as load rises the pool fills and the gate sheds the overflow with a 503." src="https://raw.githubusercontent.com/zoxy-io/.github/main/profile/engine-light.svg">
  </picture>
</p>

A zero-allocation reverse proxy and load balancer. All memory is reserved at
startup, the serving path never allocates, and under overload it sheds the
newest work instead of falling over.

[zoxy.io](https://zoxy.io) · [Documentation](https://zoxy.io/docs/) ·
[Configuration reference](https://zoxy.io/config/) ·
[Benchmark against haproxy, nginx, pingora and envoy](https://zoxy.io/bench/) ·
[![Discord](https://img.shields.io/discord/1530882611159760956)](https://discord.gg/BGbb7VtYA)

### [zrk](https://github.com/zoxy-io/zrk)

A constant-throughput HTTP load generator: a rewrite of wrk2 that paces every
send in nanoseconds and corrects for coordinated omission, over HTTP/1.1,
HTTP/2 or HTTP/3.

[zoxy.io/zrk](https://zoxy.io/zrk/)

```sh
brew install zoxy-io/tap/zoxy
brew install zoxy-io/tap/zrk
```

### Libraries

| | | Used by |
|---|---|---|
| [zev](https://github.com/zoxy-io/zev) | Single-threaded event loop (io_uring, kqueue), zero-allocation after init, with a deterministic simulator for tests | zoxy |
| [hparse](https://github.com/zoxy-io/hparse) | Streaming SIMD HTTP parser, zero-allocation | zoxy, zurl |
| [hpack](https://github.com/zoxy-io/hpack) | HPACK (RFC 7541) header compression for HTTP/2, and the primitives HTTP/3 borrows | h2, h3 |
| [h2](https://github.com/zoxy-io/h2) | HTTP/2 frame codec and field validation, zero-allocation | zoxy, zrk |
| [h3](https://github.com/zoxy-io/h3) | QUIC and HTTP/3, zero-allocation, with no socket or TLS engine of its own | zrk |
| [zssl](https://github.com/zoxy-io/zssl) | Sans-I/O TLS 1.3 over libcrypto primitives | zoxy, zrk |
| [zurl](https://github.com/zoxy-io/zurl) | `std.Io`-native HTTP client | zrk |

[benchmark](https://github.com/zoxy-io/benchmark) is the harness behind
[zoxy.io/bench](https://zoxy.io/bench/): every proxy gets the same open-loop
load ramp until it stops keeping up.
