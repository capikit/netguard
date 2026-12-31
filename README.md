# netguard

The way out to addresses that people choose.

A program that calls an address somebody typed can be made to call itself, its private network or the metadata of the cloud. `netguard` checks the address that a name resolves to, at the moment of the connection, so a name that changes in between does not pass.

```go
err := netguard.Configure(netguard.Config{
	Allow:  []string{"10.0.0.5"},   // what the server's settings open
	Served: netguard.Each(80, 443), // this server's own ports that anyone may reach
})

d := netguard.Dialer(10 * time.Second) // a *net.Dialer
```

`IsBlocked` says whether an error is a refusal. The refusal names the setting that opens the address.

[AGENTS.md](AGENTS.md) says how it is changed. The licence is [Apache-2.0](LICENSE).
