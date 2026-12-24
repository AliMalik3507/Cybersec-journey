# Troubleshooting SSH over direct Ethernet

## From a missing route to a successful login

Getting from `Network is unreachable` to `Permission denied (publickey)` was progress. The second error told me the SSH server was answering.

### What this lab covers

**Learning Objectives**
- Separate an Ethernet link problem from a routing or authentication problem
- Verify the identities of the SSH server and the connecting user
- Confirm which machine and account a remote session is using

### What I checked

I connected a Windows workstation directly to a physical Kali Linux machine. The Ethernet interface showed `LOWER_UP`, but `ip -br addr` showed no IPv4 address on it. The IPv4 routing table was empty.

```bash
ip link show eth0
ip -br addr
ip route
nmcli device status
```

NetworkManager reported that the profile didn't match the interface. I corrected the interface name and the address prefix, then activated a temporary profile on the same link-local subnet as Windows. The two machines could communicate without a default gateway.

Windows received four ping replies. SSH still rejected the login.

### How I fixed the login

I checked the server's host key fingerprint against the Kali console. The SSH service was running and the account had an SSH directory, but there was no `authorized_keys` file.

I generated a dedicated Ed25519 key pair on Windows and transferred only the public key. When the file didn't appear under `/media`, I checked `lsblk`. The USB partition was present but unmounted. I mounted it read-only and compared the public key fingerprint with the Windows original.

I appended the verified key to the account's `authorized_keys` file, set the permissions and checked the installed fingerprint.

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
ssh-keygen -lf ~/.ssh/authorized_keys
```

**Result** — I signed in from Windows with the dedicated key and confirmed the account and machine with `whoami` and `hostname`. I still need to test the network configuration across a reboot.

### Key takeaways

- **Physical link:** The adapter can detect a cable even when the machine has no usable IPv4 route.
- **Server identity:** The host key helps me verify which machine I'm connecting to.
- **User authentication:** The server uses the authorized public key to verify a signature from my client. The private key stays on Windows.

### Why it matters

If someone reports that a server is down, I want the exact error first. Once I saw the public-key rejection, I stopped changing network settings and checked the account. That let me restore access while keeping key-based authentication in place.
