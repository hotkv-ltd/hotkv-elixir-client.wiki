This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-elixir-client#readme). The README is the full guide and is always the most current.

## Requirements

* Elixir 1.14 or newer (CI runs 1.14.5 on OTP 25.3 and 1.16.2 on OTP 26.2).
* OTP 25 or newer for TLS with the operating system's CA store. On OTP 24,
  give `tls_opts: [ca_file: ...]` explicitly.
* A HotKV server (the SDK is verified against HotKV v0.3.0).

## Install

Add `hotkv` to your `mix.exs` dependencies:

```elixir
def deps do
  [
    {:hotkv, "~> 1.0"}
  ]
end
```

This package has zero runtime dependencies.

## Quick start

```elixir
{:ok, conn} = HotKV.start_link(url: "hotkv://127.0.0.1:6379")

{:ok, "OK"} = HotKV.command(conn, ["SET", "greeting", "hello"])
{:ok, "hello"} = HotKV.command(conn, ["GET", "greeting"])

# Typed wrapper modules build the raw command for you and normalize the
# reply (RESP2 and RESP3 shapes are both handled transparently):
{:ok, "hello"} = HotKV.Strings.get(conn, "greeting")
{:ok, "OK"} = HotKV.Strings.set(conn, "greeting", "hi", ex: 60)
```

Under a supervisor, registered under a name:

```elixir
children = [
  {HotKV, url: "hotkv://127.0.0.1:6379", name: MyApp.HotKV}
]

HotKV.Strings.get(MyApp.HotKV, "greeting")
```
