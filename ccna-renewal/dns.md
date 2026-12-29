# DNS: guilty until proven innocent?

**Notebook.** Check caching, interception, aliases and transport before blaming the application. A firewall rule for UDP port 53 alone could explain intermittent resolution failures.

## Follow one lookup

Suppose a client asks for the A record of `portal.example.test.`. Its resolver may already have an answer. Otherwise, it can follow a delegation to an authoritative server. The answer might be a CNAME pointing to `web.example.test.`, which in turn has an A record. An alias loop never reaches that final address.

- **Glue** supplies an address with a delegation so the resolver can reach a nameserver whose name would otherwise depend on the delegated zone itself.
- **TTL** tells a cache how long it may reuse an answer. Clearing the client cache does not clear an upstream resolver.
- **MX** identifies mail exchangers. **PTR** maps an address back to a name. Reverse DNS is one signal in mail checks, not proof that a sender is legitimate.

## Practice: read the evidence

Example queries for an isolated lab DNS server, not recorded output:

```sh
dig @192.0.2.53 portal.example.test. A
dig @192.0.2.53 portal.example.test. A +tcp
dig @192.0.2.53 example.test. NS
dig @192.0.2.53 example.test. MX
dig @192.0.2.53 -x 192.0.2.10
```

On Windows, inspect the local cache with `ipconfig /displaydns` before considering `ipconfig /flushdns`. In dig, keep the full response while troubleshooting: check the server, status, flags, answer and query time. A timeout is different from receiving NXDOMAIN.

**Why intermittent?** Small replies may fit in UDP. A truncated reply (TC flag) can prompt a TCP retry. If that path is blocked, the initial exchange can succeed while resolution fails. A forced TCP query tests reachability; it does not prove a natural retry occurred.

[Proposed CML experiment](../Cisco-CML/README.md) · [IETF RFC 7766](https://datatracker.ietf.org/doc/html/rfc7766)
