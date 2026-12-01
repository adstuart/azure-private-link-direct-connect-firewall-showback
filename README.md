# Scenario 3: Private Link Service Direct Connect + Azure Firewall

**Same source IP, different policies on one firewall.** Two isolated Azure VNets with overlapping address ranges each used a separate Private Link Service (PLS) Direct Connect to reach the same Azure Firewall explicit proxy. Firewall used distinct PLS NAT pools to apply and log per-spoke policy. No Application Gateway, customer-deployed load balancer, or relay was needed.

## Architecture overview

```mermaid
flowchart LR
    subgraph A["Isolated VNet A"]
        CA["Client A"] --> EA["Private Endpoint A"]
    end
    subgraph B["Isolated VNet B: same address range"]
        CB["Client B: same source IP"] --> EB["Private Endpoint B"]
    end
    subgraph HUB["Shared hub"]
        PA["Direct Connect PLS A<br/>Dedicated NAT pool A"]
        PB["Direct Connect PLS B<br/>Dedicated NAT pool B"]
        FW["Azure Firewall Standard<br/>Explicit proxy"]
        PA -->|"Targets the firewall private IP"| FW
        PB -->|"Targets the same private IP"| FW
    end
    EA -->|"Approved connection A"| PA
    EB -->|"Approved connection B"| PB
    FW -->|"Per-spoke hostname allowlists"| WEB["Internet"]
```

The spokes were not peered. Workloads used HTTP CONNECT through their local Private Endpoint. The Direct Connect target is an IP, not a port restriction; the test used workload network security groups to limit access to the proxy port.

## From VNet to Firewall policy and logs

```mermaid
flowchart TB
    A["VNet A / approved endpoint A"] --> PA["PLS A translates the source into NAT pool A"]
    B["VNet B / approved endpoint B"] --> PB["PLS B translates the source into NAT pool B"]
    PA -->|"NAT pool A + destination hostname"| FW["Firewall selects the matching rule"]
    PB -->|"NAT pool B + destination hostname"| FW
    FW -.-> FL["Firewall log: translated source, destination, rule and action"]
```

Map the logged source IP to the PLS NAT pool, then map the approved endpoint to its VNet. This identifies the spoke when the service is dedicated to that spoke. If several spokes share a service, they also share its NAT pool identity. Firewall does not see the original workload IP or LinkID.

## Observed results

| Origin | `example.com` through the proxy | `example.org` through the proxy | Direct HTTPS |
|---|---|---|---|
| VNet A | Allowed | Denied | Blocked |
| VNet B | Denied | Allowed | Blocked |

Both allowed requests returned a certificate-verified HTTP 200 from the origin. All eight Firewall decisions, including named and default denies, logged a source IP from the expected NAT pool.

**Preview result, not a production recommendation.** Direct Connect is available in selected regions and requires at least two NAT IP configurations per service. The documentation requires a static destination, but the test worked against an Azure Firewall private IP that is dynamically allocated and can change on reallocation. Microsoft does not document this target combination as supported. Confirm support and validate how the design behaves if the destination IP changes before using it in production.

## Published retail pricing

[Azure lists](https://azure.microsoft.com/en-us/pricing/details/private-link/) **$0.675/hour per Direct Connect service** and **$0.01/hour per standard private endpoint**. At 730 hours, one service and one endpoint per spoke cost **$500.05/month per spoke**, before Private Link data processing, Firewall and internet egress. This is public USD retail pricing, not a quote. The [preview](https://learn.microsoft.com/en-us/azure/private-link/configure-private-link-service-direct-connect#limitations) caps Direct Connect at 10 services per region per subscription and does not list UK South.

References: [Direct Connect preview requirements](https://learn.microsoft.com/en-us/azure/private-link/configure-private-link-service-direct-connect#key-requirements), [Private Link Service NAT and approvals](https://learn.microsoft.com/en-us/azure/private-link/private-link-service-overview), and [Azure Firewall private IP lifecycle](https://learn.microsoft.com/en-us/troubleshoot/azure/firewall/firewall-known-issues#azure-firewall-standard-known-issues).
