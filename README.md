# ratelimiter

A thread-safe, in-memory rate limiter for Go. Each client gets its own
sliding window: a request is allowed when fewer than `requests` were
allowed in the last `duration`.

## Use it

```bash
go get github.com/iguigova/ratelimiter
```

```go
rl := ratelimiter.NewRateLimiter() // 100 requests per minute per client by default
rl.SetRateLimit("client1", 5, time.Second)

if rl.Allow("client1") {
    // serve the request
}
```

`NewRateLimiterWithDefaults(requests, duration)` sets the limit a client
gets before `SetRateLimit` is called for it. A negative limit or a
non-positive duration denies every request. `cmd/example` runs three
clients with different limits side by side.

## How it works

- A client's window is a slice of `int64` Unix-nanosecond timestamps, in
  ascending order. Expired timestamps are dropped by re-slicing past them,
  so nothing is copied on the hot path.
- Two levels of locking: a read-write lock guards only the client map,
  and each client has its own mutex. Requests from different clients do
  not contend.
- A new client is created under a double-checked write lock.

## Edges

- The client map is never pruned: a client stays in memory once seen.
- The limits live in one process's memory. Two instances of a service each
  keep their own windows, and a restart forgets them.

## Stats

`NewStatsKeeper()` returns a thread-safe collector of allowed and denied
counts per client, with `Cleanup(maxAge)` to drop stale entries.

```go
stats := ratelimiter.NewStatsKeeper()
stats.RecordAllow("client1")
if s, ok := stats.GetClientStats("client1"); ok {
    fmt.Println(s.Allowed, s.Denied)
}
```

## Tests and benchmarks

```bash
go test -race ./...
go test -run '^$' -bench . -benchmem
```

Measured with Go 1.27.3 on an Intel i7-11850H:

| Benchmark | ns/op | B/op |
|---|---:|---:|
| RateLimiter | 56.1 | 0 |
| RateLimiterConcurrent | 146.7 | 0 |
| RateLimiterMultipleClients | 82.2 | 0 |
| RateLimiterMemoryAllocation | 55.1 | 0 |
| RateLimiterHighContention | 106.9 | 40 |
| RateLimiterMixedWorkload | 97.8 | 40 |
| StatsKeeperRecordAllow | 50.6 | 0 |
| StatsKeeperRecordAllowParallel | 69.9 | 0 |
| StatsKeeperGetClientStats | 15.3 | 0 |
| StatsKeeperGetGlobalStats | 76.1 | 0 |

## Licence

MIT. See [LICENSE](LICENSE).
