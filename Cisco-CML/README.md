# Cisco Modeling Labs | DNS over UDP and TCP

**Status: proposed lab · No results recorded**

Can a client resolve a small DNS answer and still fail on a larger one? I want to demonstrate why a successful lookup is not enough to validate a firewall policy.

## Test network

```text
Client                    Policy device                 Lab DNS server
192.0.2.10/24 ───── 192.0.2.1 | 198.51.100.1 ───── 198.51.100.53/24
```

Use an isolated topology with the policy device as each host's gateway. Use a client with dig and an authoritative server for example.test. Prepare a small A record and a TXT record set large enough to exceed a 512-byte UDP response. Keep the zone, routing and client constant.

## Predictions

| Test | Both transports allowed | Only UDP 53 allowed |
| --- | --- | --- |
| Small A query over UDP | Answer | Answer |
| Forced TCP query | Answer | No successful TCP exchange |
| Large TXT query with a 512-byte UDP limit | Truncation, then successful TCP retry | Truncation, then failed TCP retry |

```sh
dig @198.51.100.53 small.example.test. A +notcp +ignore
dig @198.51.100.53 small.example.test. A +tcp
dig @198.51.100.53 large.example.test. TXT +bufsize=512
```

1. Save the baseline policy. Run all three queries with both transports allowed. If the large reply is not truncated, adjust the test data before proceeding.
2. Change only the lab client's TCP 53 access to the lab server. Repeat the queries. Capture the UDP response flags, TCP attempt and policy counters.
3. Restore the baseline policy and repeat. Confirm that the large answer returns again.

**What would disprove my explanation?** If the client never receives a truncated response or never attempts TCP, a timeout alone cannot establish that TCP filtering caused this failure.

## Run log

For each run, record date, CML version, actual topology, policy change, expected versus actual behavior, sanitized packet evidence and rollback check. Add a conclusion only after comparing the three runs.

[DNS study notes](../ccna-renewal/dns.md) · [Design and setup notes](../ccna-renewal/design.md) · [Journal](../README.md)
