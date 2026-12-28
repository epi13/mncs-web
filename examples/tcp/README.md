# One HTTP exchange over loopback TCP

Use the Unix Gen-10 compiler with the TCP exchange patch. From the Web
repository root, set `MNCS` to its executable and run the server in one
terminal.

```sh
"$MNCS" run-app examples/tcp/server.json --library src \
  --library ../mncs-stdlib/library --step-budget 32000000 \
  --grant-tcp-listen 127.0.0.1:0
```

Wait for `mncs tcp_listen ready 127.0.0.1:PORT` on stderr. In another
terminal set `PORT` to that number and run the client within 30 seconds.

```sh
"$MNCS" run-app examples/tcp/client.json --library src \
  --library ../mncs-stdlib/library --step-budget 32000000 \
  --grant-tcp-connect "127.0.0.1:$PORT" </dev/null
```

The client sends a health request and closes its write half. The server
passes up to 1024 request bytes into `web.app.v1.serve_bytes`. The client
prints the complete HTTP response ending in `{"status":"ok"}`. Each process
handles one connection. A peer must half-close after its message. Clients
that wait for a response without sending EOF will time out.

The compiler regression `bootstrap/gen10/check_tcp_exchange.py` accepts
the CLI path, Web root and Stdlib root. It checks exact wire bytes for
health, a user route and a missing route, plus oversized input and grant
refusals. Only bind in a trusted local environment. A loopback connection
does not authenticate the peer.

With the TCP-enabled compiler installed as `mncs-gen10`, the equivalent
launcher commands are `bin/mncs-web tcp-server --grant-tcp-listen 127.0.0.1:0`
and `bin/mncs-web tcp-client --grant-tcp-connect "127.0.0.1:$PORT"`.
The caller supplies both grants explicitly.
