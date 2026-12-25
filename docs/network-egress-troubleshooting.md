# Network Egress Debugging Checklist

When a private virtual machine or container times out trying to reach an API, package mirror, or cloud endpoint, avoid guessing firewall rules at random. Walk through the traffic path layer by layer.

## 1. Verify Local Resolution & Socket State

Start directly on the Linux host to separate DNS failures from routing or TLS errors:

```bash
# Confirm DNS resolution returns expected private or public IPs
dig +short api.example.com

# Test TCP reachability with a short timeout
nc -zv -w 3 api.example.com 443

# Inspect the local routing table for the active default gateway
ip route show
```

## 2. Check Subnet & Perimeter Controls

1. **Stateful security groups / host firewalls:** Confirm outbound rules allow TCP 443 (or the required destination port) toward the target CIDR or prefix list.
2. **Stateless Network ACLs:** Remember that stateless ACLs require explicit rules for both outbound traffic and ephemeral return ports (`1024-65535`).
3. **Route table targets:** Private subnets require a valid route to a NAT Gateway, Firewall Endpoint, or Private Endpoint/VPC Endpoint rather than pointing directly to an Internet Gateway.

## 3. Inspect Transit & Proxy Layers

- If traffic routes through a centralized inspection firewall (such as a Next-Generation Firewall or cloud network firewall), verify both the security policy rule and SSL/TLS inspection certificate trust on the host.
- Check environment variables (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`) to confirm internal metadata or private endpoints are not accidentally forwarded through an external proxy.
- Capture a brief packet trace (`tcpdump -ni any port 443`) to confirm whether SYN packets leave the interface without receiving a SYN-ACK.
