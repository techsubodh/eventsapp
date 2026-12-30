# Kubernetes IP Addresses and Amazon EKS: Crash Course

This document explains IP address management and traffic flow in Amazon EKS from the perspective of:

- the AWS VPC;
- Kubernetes Services;
- Pods;
- nodes;
- load balancers;
- ingress;
- DNS;
- ingress traffic;
- egress traffic;
- CIDRs;
- and network ownership.

The goal is to answer these questions:

1. What is a Kubernetes Cluster IP?
2. What is a Pod IP?
3. How does EKS assign Pod IPs?
4. Why does a Kubernetes Service have an IP that is not a real VPC address?
5. How does traffic enter a cluster?
6. How does traffic leave a cluster?
7. Who manages each address and routing layer?
8. How do CIDRs, DNS, security groups, route tables, NAT, ingress, and load balancers fit together?

---

## 1. The shortest mental model

There are several different kinds of IP addresses in an EKS system:

| Address/object | Example | Where it exists | What it represents |
|---|---|---|---|
| VPC CIDR | `10.0.0.0/16` | AWS VPC | Entire address space of the VPC |
| Subnet CIDR | `10.0.1.0/24` | AWS VPC subnet | Addresses AWS can assign to ENIs and other VPC resources |
| Node/private IP | `10.0.1.25` | EC2 node ENI | Address of a worker node interface |
| Pod IP | `10.0.1.143` | Pod network interface | Address assigned to a Pod by the CNI |
| Kubernetes Service ClusterIP | `172.20.10.15` | Kubernetes virtual IP | Stable virtual address for a Service |
| Kubernetes Service DNS name | `api.default.svc.cluster.local` | CoreDNS | DNS name resolving to a Service ClusterIP |
| Load balancer address | Public DNS name and AWS-managed IPs | AWS | Public or private entry point for traffic |
| NAT Gateway EIP | `198.51.100.20` | AWS NAT Gateway | Public source address for private-subnet Internet egress |
| API server endpoint | AWS-managed DNS/IP | EKS control-plane endpoint | Kubernetes API endpoint |

The important distinction is:

- A **Pod IP** is normally a real VPC-routable private IP in EKS.
- A **Service ClusterIP** is a virtual Kubernetes IP, not a VPC address.
- A **load balancer IP** is an AWS-managed address or DNS name in front of Kubernetes workloads.
- A **NAT Gateway Elastic IP** is a public address used for source NAT during Internet egress.

---

## 2. Full end-to-end architecture

```mermaid
flowchart TB

    User["Client / Browser / API consumer"]
    Route53["Route53 public DNS\napp.example.com"]
    Internet["Internet"]

    subgraph AWS["AWS account"]

        subgraph VPC["VPC: 10.0.0.0/16"]

            subgraph PublicSubnets["Public subnets"]
                ALB["AWS Application Load Balancer\npublic DNS + AWS-managed IPs\nlistener :443"]
                NAT["NAT Gateway\nElastic IP"]
                IGW["Internet Gateway"]
                VPCEndpoint["VPC endpoints\nS3 / ECR / STS / etc."]
            end

            subgraph PrivateSubnets["Private subnets: 10.0.1.0/24 and 10.0.2.0/24"]
                Node1["Worker node 1\nnode IP: 10.0.1.25\nnode ENI"]
                Node2["Worker node 2\nnode IP: 10.0.2.25\nnode ENI"]

                subgraph Node1Pods["Pods on node 1"]
                    PodA["Pod A\nPod IP: 10.0.1.143\ncontainer port 8080"]
                    PodB["Pod B\nPod IP: 10.0.1.144\ncontainer port 8080"]
                end

                subgraph Node2Pods["Pods on node 2"]
                    PodC["Pod C\nPod IP: 10.0.2.173\ncontainer port 8080"]
                end

                CoreDNS["CoreDNS\nKubernetes Service ClusterIP\n172.20.0.10"]
                ApiSvc["Kubernetes Service\napi.default.svc.cluster.local\nClusterIP: 172.20.10.15"]
                KubeProxy["kube-proxy / iptables or IPVS\nClusterIP DNAT rules"]
                EndpointSlice["EndpointSlice\nPod endpoints:\n10.0.1.143:8080\n10.0.2.173:8080"]
                IngressCtrl["Ingress controller / AWS Load Balancer Controller"]
                IngressRes["Kubernetes Ingress resource\nhost/path rules"]
                TGW["Transit Gateway or VPN/DX"]
            end

            subgraph RouteTables["Routing and filtering"]
                PublicRT["Public subnet route table\n0.0.0.0/0 -> Internet Gateway"]
                PrivateRT["Private subnet route table\n0.0.0.0/0 -> NAT Gateway"]
                SG["Security groups\nstateful"]
                NACL["Network ACLs\nstateless"]
                Routes["VPC routes\nTGW / VPN / peering / endpoints"]
            end
        end

        subgraph EKSManaged["AWS-managed EKS control plane"]
            APIServer["Kubernetes API server\nAWS-managed endpoint"]
            Etcd["etcd / control-plane state\nAWS-managed"]
            Controllers["Kubernetes controllers\nAWS-managed"]
            EKSEndpoint["EKS API endpoint\npublic and/or private DNS"]
        end

        subgraph AWSService["AWS services"]
            S3["S3"]
            ECR["ECR"]
            STS["STS"]
            CW["CloudWatch"]
        end
    end

    OnPrem["On-premises network"]
    External["External Internet services"]

    User -->|"DNS query app.example.com"| Route53
    Route53 -->|"public ALB DNS name"| User
    User -->|"HTTPS :443 to ALB public IP"| Internet
    Internet -->|"public ingress"| ALB

    ALB -->|"target group IP target\n10.0.1.143:8080 or 10.0.2.173:8080"| PodA
    ALB -->|"target group IP target"| PodC

    IngressRes -.->|"rules consumed by"| IngressCtrl
    IngressCtrl -.->|"provisions / configures"| ALB
    ALB -->|"host/path routing"| IngressRes

    PodA -->|"DNS query api.default.svc.cluster.local"| CoreDNS
    CoreDNS -->|"ClusterIP 172.20.10.15"| ApiSvc
    ApiSvc -->|"kube-proxy DNAT"| KubeProxy
    KubeProxy -->|"select endpoint"| EndpointSlice
    EndpointSlice -->|"DNAT to selected Pod IP:8080"| PodC

    PodA -->|"Internet destination\n0.0.0.0/0"| PrivateRT
    PrivateRT -->|"route"| NAT
    NAT -->|"source NAT\nPod IP -> NAT Elastic IP"| IGW
    IGW --> External

    PodA -->|"AWS service destination"| VPCEndpoint
    VPCEndpoint --> AWSService

    PodA -->|"on-prem destination"| TGW
    TGW --> OnPrem

    APIServer -->|"cluster control-plane traffic"| Node1
    APIServer -->|"cluster control-plane traffic"| Node2
    EKSEndpoint -->|"public/private endpoint DNS"| APIServer

    Node1 --- PodA
    Node1 --- PodB
    Node2 --- PodC
    Node1 --> SG
    Node2 --> SG
    PodA --> SG
    PodC --> SG
    SG --> NACL
    NACL --> Routes

    PublicRT --> IGW
    PrivateRT --> NAT
    PrivateRT --> TGW
    PrivateRT --> VPCEndpoint
```

### 2.1 Natural-language walkthrough of a customer request

The full diagram can be read as a sequence of separate address planes. A customer request does not move from one IP address to another in a single flat network. It moves through DNS, AWS load-balancer networking, VPC routing, Kubernetes Service networking, and Pod networking.

#### Example 1: A customer opens `https://app.example.com`

Assume the following addresses:

```text
Public hosted zone:
  app.example.com -> public ALB DNS name

ALB:
  public DNS name -> AWS-managed ALB addresses
  listener: HTTPS :443

Ingress:
  host: app.example.com
  path: /
  backend Service: app

Kubernetes Service app:
  ClusterIP: 172.20.10.15
  port: 80
  targetPort: 8080

EndpointSlice:
  10.0.1.143:8080
  10.0.2.173:8080

Pods:
  Pod A: 10.0.1.143
  Pod C: 10.0.2.173
```

The request flow is:

1. The customer's browser asks DNS for `app.example.com`.
2. Route53 public DNS answers with the public Application Load Balancer DNS name, not with a Pod IP.
3. The browser resolves that ALB DNS name to one of the AWS-managed ALB addresses. The ALB address can change, so the browser uses DNS rather than a hard-coded IP.
4. The browser sends HTTPS to the ALB on port 443.
5. The Internet routes the packet to the public ALB. The ALB security group allows HTTPS, and the public subnet/NACL rules allow the packet.
6. The ALB listener accepts HTTPS. The ALB host/path rule is derived from the Kubernetes Ingress resource and configured by AWS Load Balancer Controller.
7. The Ingress rule says that requests for `app.example.com/` should go to Kubernetes Service `app` on port 80.
8. The ALB target group contains real target addresses. In IP target mode, the targets are Pod IPs such as `10.0.1.143:8080` and `10.0.2.173:8080`. The target group does not contain the Service ClusterIP `172.20.10.15`.
9. The ALB selects one target, such as `10.0.2.173:8080`, and sends the packet directly to that Pod IP.
10. The packet arrives at Pod C's container port 8080. The Pod security group, node/network ACLs, and Kubernetes network policy must allow the load-balancer-to-Pod traffic.
11. The application inside Pod C processes the request and creates the HTTP response.
12. The response is sent from Pod C to the ALB. The ALB receives it and sends it back to the customer's browser.

The important point is that the customer never connects to the Kubernetes Service ClusterIP in this flow. The customer connects to the AWS load balancer. The ALB targets real Pod IPs. The Kubernetes Service ClusterIP is used when a client inside the cluster connects to the Service by DNS.

The response path is normally connection-tracked:

```text
Customer browser
  -> Route53 DNS
  -> ALB AWS-managed address
  -> Pod IP:8080
  -> application response
  -> ALB
  -> customer browser
```

The ALB does not need to send the request to `172.20.10.15`. The target group already knows the real Pod IP targets.

#### Example 2: Pod A calls Kubernetes Service `api`

Now suppose a web application in Pod A receives the customer's request. Pod A must call another internal application named `api`.

Assume:

```text
Pod A source IP: 10.0.1.143
Service api DNS name: api.default.svc.cluster.local
Service api ClusterIP: 172.20.10.15:80
EndpointSlice endpoints:
  10.0.1.144:8080
  10.0.2.173:8080
```

The internal call flow is:

1. Pod A's application asks DNS for `api.default.svc.cluster.local`.
2. The Pod's `/etc/resolv.conf` sends the DNS query to CoreDNS, normally through CoreDNS's ClusterIP, such as `172.20.0.10`.
3. CoreDNS sees that the name is a Kubernetes Service name and answers with the Service ClusterIP `172.20.10.15`.
4. Pod A sends TCP to `172.20.10.15:80`. The source remains `10.0.1.143`.
5. The packet reaches the node networking stack. `kube-proxy` has programmed rules for ClusterIP `172.20.10.15`.
6. `kube-proxy` reads the Service/EndpointSlice state and selects one backend endpoint. Suppose it selects `10.0.2.173:8080`.
7. `kube-proxy` performs DNAT: the virtual destination `172.20.10.15:80` becomes the real Pod destination `10.0.2.173:8080`.
8. The packet is routed through the VPC to Pod C. The source remains Pod A's IP `10.0.1.143`.
9. Pod C receives the request on container port 8080.
10. Pod C responds to source `10.0.1.143`. Connection tracking remembers the original ClusterIP connection and translates the response back to Pod A.

The internal request flow is therefore:

```text
Pod A
  -> CoreDNS
  -> Service DNS name resolves to ClusterIP 172.20.10.15
  -> kube-proxy DNAT
  -> selected real Pod IP 10.0.2.173:8080
  -> Pod C
```

The Service ClusterIP is virtual. It does not exist as an AWS ENI or VPC address. It works because the node's `kube-proxy` rules translate it to a real Pod IP.

The response path is:

```text
Pod C
  -> response source 10.0.2.173:8080
  -> destination Pod A 10.0.1.143
  -> connection tracking / reverse DNAT changes source to 172.20.10.15:80
  -> Pod A receives response
```

#### How the same request can also leave the cluster

After the customer request reaches Pod A, Pod A might need to call an external API. That is a separate outgoing path:

```text
Pod A 10.0.1.143
  -> private subnet route table
  -> 0.0.0.0/0 -> NAT Gateway
  -> NAT Gateway source NAT
  -> source becomes NAT Elastic IP
  -> Internet Gateway
  -> external API
```

The external API sees the NAT Gateway Elastic IP, not Pod A's private IP. The NAT Gateway remembers the connection and translates the response back to `10.0.1.143`.

If the external API is an AWS service such as S3, ECR, or STS, the preferred path is often a VPC endpoint. The Pod sends to the endpoint's private ENI address or gateway endpoint route, and the traffic stays on the AWS network. If no endpoint exists, the Pod may fall back to the NAT/Internet path.

#### How to assemble the whole call

The complete customer request can be assembled as:

```text
Customer
  -> Route53 DNS
  -> public ALB
  -> real Pod IP target
  -> application Pod
  -> CoreDNS
  -> Kubernetes Service ClusterIP
  -> kube-proxy DNAT
  -> second application Pod
  -> response back through the same request path
```

This is the key assembly rule:

- Route53 chooses the AWS load balancer DNS name.
- The ALB receives Internet traffic.
- The ALB target group contains real Pod IPs or node IPs.
- The Kubernetes Service ClusterIP is used only for internal Service access.
- `kube-proxy` translates the ClusterIP to a selected Pod IP.
- The Pod IP is a real VPC private address.
- NAT is used for private-subnet Internet egress.
- VPC endpoints are used for private AWS-service access.
- Route tables, security groups, NACLs, and Kubernetes network policy determine whether each packet is allowed.

The diagram intentionally separates:

- **AWS VPC routing**;
- **Kubernetes virtual Services**;
- **Pod IPs**;
- **load-balancer target addresses**;
- **control-plane traffic**;
- **Internet egress**;
- **AWS-service egress**;
- and **on-premises traffic**.

These are separate networking planes even though they interact.

---

## 2A. Focused component diagrams

The full diagram above is intentionally complete. The following diagrams isolate each networking plane so that it can be studied separately. They are not different architectures; they are different views of the same EKS system.

### 2A.1 AWS VPC routing

```mermaid
flowchart LR

    VPC["VPC CIDR: 10.0.0.0/16"]
    Public["Public subnet: 10.0.0.0/24"]
    Private["Private subnet: 10.0.1.0/24"]
    Node["Worker node ENI\n10.0.1.25"]
    Pod["Pod VPC CNI IP\n10.0.1.143"]
    ALB["ALB ENI / AWS-managed address"]
    NAT["NAT Gateway\nElastic IP"]
    IGW["Internet Gateway"]
    TGW["Transit Gateway"]
    Endpoint["VPC endpoint ENI\nsubnet private IP"]
    PublicRT["Public route table\n0.0.0.0/0 -> IGW"]
    PrivateRT["Private route table\n0.0.0.0/0 -> NAT\nother CIDR -> TGW"]
    SG["Security groups\nstateful"]
    NACL["Network ACLs\nstateless"]

    VPC --> Public
    VPC --> Private
    Public --> ALB
    Public --> NAT
    Private --> Node
    Node --> Pod
    Private --> Endpoint

    PublicRT --> IGW
    PrivateRT --> NAT
    PrivateRT --> TGW
    PrivateRT --> Endpoint

    Public --> PublicRT
    Private --> PrivateRT
    Node --> SG
    Pod --> SG
    ALB --> SG
    SG --> NACL
    NAT --> IGW
```

**Natural-language traffic:** A VPC route table decides the next hop for a packet. A private-subnet Pod that sends to the Internet uses the private route table, which sends `0.0.0.0/0` to the NAT Gateway. A Pod that sends to an on-premises CIDR uses a route to Transit Gateway, VPN, or Direct Connect. A Pod that sends to an AWS service can use a VPC endpoint route or, if no endpoint exists, the NAT path.

**Who assigns the IPs:** AWS account administrators define the VPC and subnet CIDRs. AWS assigns private addresses to ENIs, EC2 nodes, load balancer ENIs, NAT Gateway ENIs, and interface endpoint ENIs. The VPC CNI assigns normal EKS Pod IPs from a VPC subnet.

**Incoming impact:** An external client cannot directly reach a private Pod by using the Pod IP. The packet must enter through an exposed load balancer, VPN, Direct Connect, peering, or another approved network path. Route tables determine reachability, while security groups and NACLs determine permission.

**Outgoing impact:** The route table determines whether traffic exits through NAT, a VPC endpoint, Transit Gateway, VPN, Direct Connect, peering, or a local VPC destination. Security groups are stateful; NACLs are stateless and require return traffic rules.

**Who can access the component:** The VPC route tables and network filters are AWS control-plane objects. AWS account administrators manage them. Kubernetes workloads use them indirectly; Pods do not configure route tables or NACLs.

### 2A.2 Kubernetes virtual Services

```mermaid
flowchart LR

    Client["Pod A\nsource 10.0.1.143"]
    CoreDNS["CoreDNS\ncluster DNS 172.20.0.10"]
    DNSName["api.default.svc.cluster.local"]
    Service["Kubernetes Service api\nClusterIP 172.20.10.15:80"]
    APIServer["Kubernetes API server\nstores Service"]
    Proxy["kube-proxy on node\niptables / IPVS / nftables"]
    EndpointSlice["EndpointSlice\n10.0.1.143:8080\n10.0.2.173:8080"]
    PodB["Pod B\n10.0.1.143:8080"]
    PodC["Pod C\n10.0.2.173:8080"]

    Client -->|"DNS query"| DNSName
    DNSName --> CoreDNS
    CoreDNS -->|"answer: 172.20.10.15"| Client
    Client -->|"TCP 172.20.10.15:80"| Proxy
    APIServer -->|"Service + EndpointSlice state"| Proxy
    Service --> Proxy
    EndpointSlice --> Proxy
    Proxy -->|"DNAT selected endpoint"| PodB
    Proxy -->|"DNAT selected endpoint"| PodC
```

**Natural-language traffic:** A Pod normally uses the Service DNS name, for example `api.default.svc.cluster.local`. CoreDNS answers with the Service ClusterIP, such as `172.20.10.15`. The packet is sent to that virtual address. `kube-proxy` on the node sees the ClusterIP rule, chooses one EndpointSlice endpoint, and performs DNAT from the virtual ClusterIP and port to a real Pod IP and target port.

**Who assigns the IP:** Kubernetes assigns the Service ClusterIP from the Kubernetes Service CIDR. In EKS, the Service CIDR is separate from the VPC CIDR. The Kubernetes API server stores the Service. `kube-proxy` implements it on each node.

**Incoming impact:** A Service ClusterIP is a virtual destination for cluster clients. It is not a VPC address and cannot normally be reached directly by a machine outside the cluster. External traffic should enter through a load balancer, Ingress, `LoadBalancer` Service, NodePort, or another approved external path.

**Outgoing impact:** A Pod that accesses a Service uses the ClusterIP and gets DNAT to a selected Pod. The source remains the calling Pod IP. The destination changes to the selected backend Pod IP.

**Who can access the component:** Cluster Pods can resolve and access the Service according to DNS, network policy, security groups, and NACLs. External clients cannot normally reach the ClusterIP. Kubernetes administrators create Services and selectors; Kubernetes control-plane components assign the ClusterIP; node components implement the virtual IP.

### 2A.3 Pod IPs

```mermaid
flowchart LR

    Subnet["VPC subnet CIDR\n10.0.1.0/24"]
    ENI["Node ENI\nprimary 10.0.1.25"]
    CNI["Amazon VPC CNI"]
    PodA["Pod A\n10.0.1.143"]
    PodB["Pod B\n10.0.1.144"]
    PodC["Pod C on another node\n10.0.2.173"]
    Service["Service ClusterIP\n172.20.10.15"]
    KubeProxy["kube-proxy DNAT"]

    Subnet -->|"AWS assigns ENI address"| ENI
    Subnet -->|"CNI gets secondary IP/prefix"| CNI
    CNI -->|"assigns Pod IP"| PodA
    CNI -->|"assigns Pod IP"| PodB
    CNI -->|"assigns Pod IP"| PodC
    ENI --> CNI
    PodA -->|"direct VPC packet"| PodC
    PodA -->|"destination ClusterIP"| Service
    Service --> KubeProxy
    KubeProxy -->|"DNAT to Pod IP"| PodC
```

**Natural-language traffic:** In normal EKS VPC CNI IPv4 operation, the CNI gets addresses or prefixes from a VPC subnet and assigns them to Pods. A Pod can send directly to another Pod IP because the Pod IP is a real VPC private address. A Pod can also send to a Service ClusterIP; the node's `kube-proxy` translates the virtual destination to a selected real Pod IP.

**Who assigns the IP:** AWS assigns the subnet address pool. The Amazon VPC CNI requests secondary IP addresses or prefixes from the node ENI/subnet and assigns the resulting Pod IPs. With custom networking, the CNI uses a separate Pod subnet. With prefix delegation, it assigns Pod IPs from a delegated prefix.

**Incoming impact:** A Pod IP can be a direct target for AWS load balancer IP targets, for another Pod, or for approved VPC/on-premises traffic. It is not a stable application identity because the Pod can restart or move. A new Pod can receive a different IP.

**Outgoing impact:** The source IP of normal Pod traffic is the Pod IP. A Pod-to-Pod packet remains a Pod IP source/destination. A Pod-to-Service packet has a Pod IP source, but `kube-proxy` changes the virtual destination to a selected Pod IP.

**Who can access the component:** A Pod is accessible according to network policy, security groups, NACLs, route tables, and the target's listener/port. Kubernetes workloads should use Service DNS, not hard-coded Pod IPs.

### 2A.4 Load-balancer target addresses

```mermaid
flowchart LR

    Client["Client"]
    DNS["Route53 / load balancer DNS"]
    ALB["AWS ALB\nlistener :443"]
    TG["Target group"]
    IPMode["IP target mode"]
    InstanceMode["Instance target mode"]
    PodA["Pod A IP\n10.0.1.143:8080"]
    PodB["Pod B IP\n10.0.2.173:8080"]
    Node["Node IP\n10.0.2.25:31080"]
    Proxy["kube-proxy / NodePort"]
    PodC["Selected Pod\n10.0.2.173:8080"]

    Client -->|"DNS query"| DNS
    DNS -->|"ALB DNS -> AWS-managed IP"| Client
    Client -->|"HTTPS :443"| ALB
    ALB --> TG
    TG --> IPMode
    TG --> InstanceMode
    IPMode --> PodA
    IPMode --> PodB
    InstanceMode --> Node
    Node --> Proxy
    Proxy --> PodC
```

**Natural-language traffic:** A client resolves the load balancer DNS name and sends to the AWS-managed load balancer address. The load balancer listener receives the traffic, selects a target group, and forwards to a target. In IP target mode, the target is a real Pod IP and container port. In instance target mode, the target is a node IP and NodePort, and `kube-proxy` forwards to a selected Pod.

**Who assigns the IP:** AWS assigns load balancer DNS and AWS-managed addresses. AWS account administrators assign the VPC subnet CIDRs. The VPC CNI assigns Pod IPs. EC2 assigns node ENI IPs. AWS Load Balancer Controller creates/configures the load balancer and target group and registers targets.

**Incoming impact:** A public load balancer exposes a stable DNS name and AWS-managed addresses to Internet clients. A private load balancer exposes only private VPC addresses. The load balancer security group controls client access; the target security group controls load-balancer-to-Pod or load-balancer-to-node access.

**Outgoing impact:** The load balancer is an ingress component, but its target traffic is outbound from the load balancer ENI to a Pod or node target. The target group contains real target addresses. It does not contain the Kubernetes Service ClusterIP.

**Who can access the component:** Internet clients can access a public load balancer according to listener, DNS, security group, and network ACL rules. VPC/on-premises clients can access a private load balancer through approved routes. The AWS Load Balancer Controller manages the AWS resource; Kubernetes Ingress/Service objects provide the desired routing specification.

### 2A.5 EKS control-plane traffic

```mermaid
flowchart LR

    Admin["kubectl / CI"]
    Endpoint["EKS API endpoint DNS\npublic and/or private"]
    APIServer["AWS-managed Kubernetes API server"]
    Etcd["AWS-managed etcd"]
    Controllers["AWS-managed controllers"]
    ClusterSG["EKS cluster security group"]
    Node["Worker node\nkubelet"]
    CNI["VPC CNI"]
    Pod["Pod"]

    Admin -->|"HTTPS to API endpoint"| Endpoint
    Endpoint --> APIServer
    APIServer --> Etcd
    APIServer --> Controllers
    APIServer -->|"control-plane communication"| ClusterSG
    ClusterSG --> Node
    Node -->|"kubelet/watch/API traffic"| APIServer
    Node --> CNI
    CNI --> Pod
```

**Natural-language traffic:** `kubectl` or CI sends HTTPS to the EKS API endpoint. The endpoint resolves to AWS-managed API server addresses. The API server stores cluster state and sends control-plane instructions to nodes. Worker nodes run kubelet and communicate with the API server for watches, updates, and status.

**Who assigns the IP:** AWS assigns and manages the EKS API endpoint DNS and endpoint addresses. AWS account administrators choose public/private endpoint access. EC2 assigns worker-node ENI addresses. The VPC CNI assigns Pod IPs.

**Incoming impact:** A public endpoint allows approved Internet clients to reach the Kubernetes API, subject to endpoint access configuration and Kubernetes authentication/authorization. A private endpoint allows only networks that can route to the endpoint. The EKS cluster security group controls control-plane-to-node traffic.

**Outgoing impact:** Nodes and kubelet initiate or maintain API traffic to the EKS control plane. This is control-plane traffic, not application egress. It is not the same as a Pod sending to the Internet.

**Who can access the component:** Kubernetes authentication and RBAC decide which identities can call the API. Network routing, endpoint type, security groups, and endpoint access controls decide which networks can reach it. AWS manages the control plane; customers manage worker nodes and Kubernetes RBAC.

### 2A.6 Internet egress

```mermaid
flowchart LR

    Pod["Pod\nsource 10.0.1.143"]
    PrivateRT["Private subnet route table\n0.0.0.0/0 -> NAT"]
    NAT["NAT Gateway\npublic subnet"]
    EIP["NAT Elastic IP\n198.51.100.20"]
    IGW["Internet Gateway"]
    Internet["Internet"]
    External["External API\n203.0.113.50"]
    Return["Return packet"]

    Pod -->|"destination 203.0.113.50:443"| PrivateRT
    PrivateRT --> NAT
    NAT --> EIP
    EIP --> IGW
    IGW --> Internet
    Internet --> External
    External -->|"response to 198.51.100.20"| Return
    Return --> NAT
    NAT -->|"translate back to 10.0.1.143"| Pod
```

**Natural-language traffic:** A private-subnet Pod sends to an Internet destination. The private subnet route table sends `0.0.0.0/0` to a NAT Gateway. The NAT Gateway performs source NAT, replacing the Pod private source IP with the NAT Gateway Elastic IP. The packet goes through the Internet Gateway, and the external service sees the NAT Elastic IP.

**Who assigns the IP:** The Pod IP comes from the VPC CNI. AWS assigns the NAT Gateway's Elastic IP. The AWS account administrator chooses the NAT Gateway and route-table entry.

**Incoming impact:** A NAT Gateway does not expose a private Pod to unsolicited Internet inbound traffic. It is primarily for outbound Internet connections. An external service can respond to the NAT address because connection tracking remembers the original Pod connection.

**Outgoing impact:** Every Pod connection using that NAT Gateway may appear to the external service as the same NAT Elastic IP. The external service cannot see the original Pod IP. NAT capacity and connection limits can affect application behavior.

**Who can access the component:** Private-subnet Pods can use the NAT route according to route tables, security groups, and NACLs. Internet clients cannot initiate a connection to a private Pod through the NAT Gateway. AWS account administrators manage NAT and routes.

### 2A.7 AWS-service egress

```mermaid
flowchart LR

    Pod["Pod\n10.0.1.143"]
    RT["Private route table"]
    S3["S3 gateway endpoint\nprefix-list route"]
    S3Service["Amazon S3"]
    Interface["Interface endpoint ENI\n10.0.1.80"]
    ECR["Amazon ECR"]
    STS["AWS STS"]
    CW["CloudWatch"]
    NAT["NAT Gateway fallback"]
    Internet["Internet"]

    Pod -->|"S3 destination"| RT
    RT --> S3
    S3 --> S3Service
    Pod -->|"ECR / STS / CloudWatch"| Interface
    Interface --> ECR
    Interface --> STS
    Interface --> CW
    Pod -->|"no endpoint / fallback"| NAT
    NAT --> Internet
    Internet -->|"AWS service public endpoint"| ECR
```

**Natural-language traffic:** A Pod that accesses S3 can use a gateway endpoint. The route table sends S3 prefix-list destinations to the endpoint. A Pod that accesses ECR, STS, CloudWatch, or another supported service can use an interface endpoint. The endpoint has an ENI address in the subnet, and the Pod sends to that private endpoint address. If no endpoint exists, the traffic can fall back to NAT and the Internet.

**Who assigns the IP:** AWS assigns the interface endpoint ENI private IP from the chosen subnet. AWS account administrators choose the endpoint subnet and endpoint policy. The VPC CNI assigns the Pod IP.

**Incoming impact:** AWS service endpoint access is normally initiated by the Pod. Interface endpoint security groups control which sources can access the endpoint ENI. Endpoint policies control which AWS APIs/actions are allowed.

**Outgoing impact:** VPC endpoints keep AWS-service traffic on the AWS network and avoid Internet NAT for supported services. A gateway endpoint uses route-table prefix-list routing. An interface endpoint uses a private endpoint ENI.

**Who can access the component:** Pods and VPC resources with approved routes and security-group access can use endpoint ENIs. AWS endpoint policies and IAM policies determine which AWS service operations are allowed. AWS account administrators manage endpoint creation and network configuration.

### 2A.8 On-premises traffic

```mermaid
flowchart LR

    Pod["Pod\n10.0.1.143"]
    PrivateRT["Private route table\n192.168.0.0/16 -> TGW"]
    TGW["Transit Gateway"]
    VPN["VPN"]
    DX["Direct Connect"]
    OnPrem["On-premises network\n192.168.0.0/16"]
    FW["On-premises firewall"]
    Peer["Peered VPC"]

    Pod -->|"destination 192.168.10.25"| PrivateRT
    PrivateRT --> TGW
    TGW --> VPN
    TGW --> DX
    TGW --> Peer
    VPN --> OnPrem
    DX --> OnPrem
    OnPrem --> FW
    FW -->|"allowed return traffic"| Pod
```

**Natural-language traffic:** A Pod sends to an on-premises IP. The private subnet route table finds a route for the on-premises CIDR and sends the packet to Transit Gateway, VPN, or Direct Connect. The source remains the Pod IP. The on-premises firewall and router must know how to route back to the VPC/Pod CIDR.

**Who assigns the IP:** The VPC CNI assigns the Pod IP. AWS account administrators assign VPC/subnet CIDRs. On-premises administrators assign their CIDRs. AWS network administrators configure Transit Gateway, VPN, Direct Connect, route tables, and propagated routes.

**Incoming impact:** On-premises systems can initiate traffic to Pod IPs only when routes, security groups, NACLs, Kubernetes network policies, and on-premises firewalls allow it. If the on-premises CIDR overlaps the VPC/Pod CIDR, routing cannot reliably distinguish the networks.

**Outgoing impact:** Pod traffic to on-premises keeps the Pod IP as source. The on-premises router/firewall must have routes to the VPC CIDR and, with custom networking, the separate Pod subnet CIDR. A NAT path may hide the Pod IP, but normal routed traffic does not.

**Who can access the component:** Approved on-premises networks can access the VPC through Transit Gateway, VPN, or Direct Connect. AWS and on-premises network administrators jointly manage routes and firewall policy. Kubernetes workloads do not configure these routes.

---

## 3. Address planes in EKS

### 3.1 AWS VPC address plane

The VPC has a CIDR, for example:

```text
VPC:       10.0.0.0/16
public:    10.0.0.0/24
private A: 10.0.1.0/24
private B: 10.0.2.0/24
```

AWS assigns private IP addresses from subnet CIDRs to resources such as:

- EC2 worker-node ENIs;
- load balancer ENIs;
- NAT Gateway ENIs;
- interface endpoint ENIs;
- and, in normal EKS VPC CNI operation, Pod IPs.

The VPC route tables decide which next hop receives traffic.

### 3.2 Kubernetes Service address plane

The Kubernetes Service CIDR is a separate address range, for example:

```text
Kubernetes Service CIDR: 172.20.0.0/16
```

This range is configured for the Kubernetes cluster and must not overlap the VPC CIDR or other networks that need to be routed.

When a Service is created with:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 8080
```

Kubernetes assigns a stable virtual address such as:

```text
172.20.10.15
```

That address is the **ClusterIP**.

It is:

- not an EC2 ENI address;
- not a Pod IP;
- not a VPC-routable address;
- and not a load balancer address.

It is a virtual Kubernetes Service address implemented by networking rules on each node.

The Kubernetes API stores the Service and EndpointSlice objects. `kube-proxy` reads them and programs rules on the node so that traffic to the ClusterIP is translated to a selected Pod IP and target port.

### 3.3 Pod address plane

In normal EKS IPv4 VPC CNI operation, Pod IPs come from the VPC subnet CIDR:

```text
Node 1:
  node IP: 10.0.1.25
  Pod A:   10.0.1.143
  Pod B:   10.0.1.144

Node 2:
  node IP: 10.0.2.25
  Pod C:   10.0.2.173
```

The Pod IP is a real private VPC address assigned by the EKS VPC CNI.

The Pod IP is not:

- the node IP;
- the ClusterIP;
- a load balancer IP;
- or a NAT Gateway IP.

The Pod IP is the address used when a Kubernetes EndpointSlice points to a Pod.

### 3.4 Load balancer address plane

An AWS Application Load Balancer or Network Load Balancer has AWS-managed load-balancer nodes and addresses.

An ALB or NLB:

- receives traffic on a listener;
- selects a target group;
- selects a target;
- and forwards traffic to that target.

In ALB **IP target mode**, the target is a Pod IP:

```text
ALB target: 10.0.2.173:8080
```

In ALB **instance target mode**, the target is a node IP and NodePort:

```text
node IP: 10.0.2.25
NodePort: 31080
```

For Kubernetes `LoadBalancer` Services, AWS Load Balancer Controller can provision an NLB and target:

- Pod IPs directly in IP mode; or
- node IPs and NodePorts in instance mode.

The load balancer's public DNS name is resolved by Route53 or AWS-managed DNS to AWS-managed addresses. The public IPs can change, so clients should use the DNS name.

---

## 4. How EKS VPC CNI assigns Pod IPs

Amazon EKS normally uses the **Amazon VPC CNI**.

The CNI:

1. Runs on worker nodes.
2. Creates or attaches Elastic Network Interfaces.
3. Gets secondary private IP addresses or prefixes from the subnet.
4. Assigns addresses to Pods.
5. Configures Pod network interfaces and routes.
6. Updates the AWS ENI/address state.

### 4.1 Normal secondary-IP mode

With secondary private IP mode:

- the node has an ENI;
- the ENI has a primary private IP;
- the ENI can have secondary private IPs;
- the CNI assigns secondary private IPs to Pods.

Example:

```text
node ENI primary IP: 10.0.1.25
node ENI secondary IP: 10.0.1.143 -> Pod A
node ENI secondary IP: 10.0.1.144 -> Pod B
```

The Pod IP is an actual VPC private address. It can be routed inside the VPC.

### 4.2 Prefix delegation

With prefix delegation, the CNI assigns a `/28` IPv4 prefix to an ENI and assigns Pod IPs from that prefix.

Example:

```text
ENI prefix: 10.0.1.128/28
Pod A:      10.0.1.129
Pod B:      10.0.1.130
```

Prefix delegation improves address allocation density because an ENI can receive prefixes instead of only one secondary IP at a time.

### 4.3 Custom networking

With custom networking, Pods are assigned addresses from a separate subnet CIDR rather than the node subnet.

Example:

```text
node subnet:       10.0.1.0/24
Pod subnet:        10.1.0.0/16
Pod A IP:          10.1.4.25
```

Custom networking is useful when:

- the node subnet is running out of addresses;
- a separate Pod address pool is desired;
- or Pod IP allocation must be separated from node subnet allocation.

Custom networking does not make Pod IPs a Kubernetes Service CIDR. It changes which VPC subnet supplies the Pod addresses.

### 4.4 Security groups for Pods

Standard Pods use the node ENI and therefore generally inherit the node ENI security-group behavior.

Security groups for Pods allow a Pod to receive its own security group through a branch ENI.

The key points:

- a Pod security group is attached to a branch ENI;
- it gives Pods independent security-group rules;
- it does not change the Pod IP allocation model;
- and it does not make the Pod IP a ClusterIP.

---

## 5. Kubernetes Service ClusterIP implementation

Consider:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: default
spec:
  selector:
    app: api
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

Suppose Kubernetes assigns:

```text
ClusterIP: 172.20.10.15
```

Suppose EndpointSlice contains:

```text
10.0.1.143:8080
10.0.2.173:8080
```

The packet flow is:

```text
Pod A -> destination 172.20.10.15:80
  -> node kube-proxy rule
  -> select endpoint 10.0.2.173:8080
  -> DNAT destination 10.0.2.173:8080
  -> Pod C
```

`kube-proxy` is normally responsible for:

- installing ClusterIP rules;
- selecting a backend endpoint;
- performing DNAT;
- and handling Service load balancing.

The implementation may use:

- Linux iptables;
- IPVS;
- or newer nftables-based implementations depending on Kubernetes version and configuration.

The exact implementation is not important to the address model. The important part is that the ClusterIP is virtual and the node networking stack translates it to a real Pod endpoint.

### 5.1 Why a ClusterIP is not routable

The Service CIDR is not a VPC CIDR.

If a packet is sent from outside the node to `172.20.10.15`, the VPC router has no route for `172.20.0.0/16`. The packet will not naturally reach a Kubernetes Service.

The ClusterIP works because:

- the packet starts on a node;
- the node has `kube-proxy` rules;
- and the rules translate the virtual destination to a real Pod IP.

This is why external traffic normally enters through:

- an AWS load balancer;
- a Kubernetes Ingress;
- a `LoadBalancer` Service;
- a NodePort;
- or a carefully configured external network path.

### 5.2 Headless Services

A headless Service has:

```yaml
spec:
  clusterIP: None
```

It does not receive a normal ClusterIP.

DNS returns the Pod IPs directly. There is no virtual Service IP and no `kube-proxy` DNAT for that Service.

---

## 6. DNS

DNS is a separate but critical part of IP address management.

### 6.1 Kubernetes Service DNS

CoreDNS normally runs in the cluster and exposes a Kubernetes Service ClusterIP, commonly:

```text
172.20.0.10
```

For a Service named `api` in namespace `default`, Kubernetes DNS creates:

```text
api.default.svc.cluster.local
```

The DNS answer is normally:

```text
api.default.svc.cluster.local -> 172.20.10.15
```

The client then connects to `172.20.10.15:80`, and `kube-proxy` translates that virtual address to a Pod IP.

### 6.2 CoreDNS forwarding

For names that are not Kubernetes Service names, CoreDNS forwards the query to the VPC DNS resolver or another configured upstream resolver.

The flow is:

```text
Pod -> CoreDNS ClusterIP
  -> CoreDNS
  -> VPC DNS resolver / Route53 Resolver
  -> Route53 public/private hosted zone
  -> external DNS answer
```

The VPC DNS resolver is normally the VPC base address plus 2, for example:

```text
VPC 10.0.0.0/16 -> VPC DNS resolver 10.0.0.2
```

AWS also provides Route53 Resolver endpoints for inbound and outbound DNS forwarding.

### 6.3 External DNS

For:

```text
app.example.com
```

Route53 public hosted zone DNS normally returns the load balancer DNS name or AWS-managed address.

Example:

```text
app.example.com -> ALB DNS name
ALB DNS name -> AWS-managed ALB IP addresses
```

Clients should use the DNS name because load-balancer addresses can change.

### 6.4 DNS and IP changes

DNS TTL matters.

- Pod IPs can change when Pods restart or move.
- EndpointSlices change with Pod lifecycle.
- ClusterIPs are stable for the life of a Service.
- Load balancer DNS names are stable, but the underlying AWS-managed IP addresses can change.
- NAT Gateway Elastic IPs are stable until intentionally changed.

Kubernetes clients should use Service DNS names rather than hard-coded Pod IPs.

---

## 7. Incoming traffic

### 7.1 Internet to an ALB Ingress

The typical architecture is:

```text
client
  -> Route53 DNS
  -> Internet
  -> public Application Load Balancer
  -> target group
  -> Pod IP:container port
```

The Kubernetes object is:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app
spec:
  ingressClassName: alb
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app
                port:
                  number: 80
```

The AWS Load Balancer Controller reads the Ingress and provisions/configures an ALB.

The ALB listener receives HTTPS:

```text
client -> ALB :443
```

The ALB host/path rule sends traffic to a target group.

In IP target mode, the target group contains:

```text
10.0.1.143:8080
10.0.2.173:8080
```

The ALB sends traffic directly to Pod IPs.

In instance target mode, the target group contains:

```text
10.0.2.25:31080
```

The traffic goes to the node IP and NodePort, then kube-proxy sends it to a Pod.

### 7.2 Internet to a LoadBalancer Service

For:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: app
spec:
  type: LoadBalancer
  selector:
    app: app
  ports:
    - port: 80
      targetPort: 8080
```

AWS Load Balancer Controller can provision an NLB.

The flow is:

```text
client
  -> public NLB DNS name
  -> NLB listener :80
  -> target group
  -> Pod IP:8080 or node IP:NodePort
  -> Pod
```

The Kubernetes Service object remains a Kubernetes Service. The AWS load balancer is an AWS resource created by the controller.

### 7.3 Public versus private load balancer

Public load balancer:

- has public-facing AWS-managed addresses;
- is associated with public subnets;
- and is reachable from the Internet.

Private load balancer:

- has private VPC addresses;
- is associated with private subnets;
- and is reachable from approved VPC/on-premises networks.

The load balancer's scheme is controlled by annotations or controller configuration.

### 7.4 Ingress versus Service versus load balancer

These objects are related but not the same:

| Object | Responsibility |
|---|---|
| Kubernetes Ingress | Host/path routing rules |
| AWS Load Balancer Controller | Reads Ingress/Service and provisions AWS load balancer resources |
| AWS ALB/NLB | Receives traffic and forwards to targets |
| Kubernetes Service | Stable virtual ClusterIP and backend selection |
| EndpointSlice | Lists real Pod IP:port endpoints |
| kube-proxy | Implements ClusterIP DNAT rules |
| Pod | Runs the application |

An Ingress does not itself receive traffic. It is a Kubernetes routing specification.

An ALB does not itself run Kubernetes. It is an AWS resource.

The controller connects the Kubernetes specification to AWS infrastructure.

---

## 8. Outgoing traffic

### 8.1 Pod to another Pod in the same VPC

The source Pod sends directly to the destination Pod IP:

```text
Pod A 10.0.1.143 -> Pod C 10.0.2.173
```

The VPC routing and network filters decide whether the packet is allowed.

The source IP remains the source Pod IP. There is no NAT for normal Pod-to-Pod traffic.

### 8.2 Pod to a Kubernetes Service

The Pod sends to the ClusterIP:

```text
Pod A -> 172.20.10.15:80
```

The node's `kube-proxy` rule performs DNAT:

```text
172.20.10.15:80 -> 10.0.2.173:8080
```

The source Pod IP remains:

```text
10.0.1.143
```

The destination is changed to the selected Pod IP.

### 8.3 Pod to Internet

Typical private-subnet flow:

```text
Pod IP 10.0.1.143
  -> private subnet route table
  -> 0.0.0.0/0 -> NAT Gateway
  -> NAT Gateway source NAT
  -> source becomes NAT Elastic IP 198.51.100.20
  -> Internet Gateway
  -> external service
```

The external service sees:

```text
source IP: 198.51.100.20
```

It does not see the Pod IP.

The NAT Gateway performs source NAT for the connection. The return packet is translated back to the Pod IP.

The NAT Gateway is in a public subnet and has an Elastic IP.

The private subnet route table has:

```text
0.0.0.0/0 -> nat-...
```

The public subnet route table has:

```text
0.0.0.0/0 -> igw-...
```

### 8.4 Pod to AWS service

The preferred pattern is a VPC endpoint.

For S3:

```text
Pod -> S3 Gateway endpoint -> S3
```

For ECR, STS, CloudWatch, and many other services:

```text
Pod -> Interface endpoint ENI -> AWS service
```

The traffic stays within the AWS network when using a VPC endpoint.

If no endpoint exists, the Pod can use:

```text
Pod -> NAT Gateway -> Internet -> AWS service
```

That path is more expensive and exposes the traffic to Internet egress controls.

### 8.5 Pod to on-premises

Typical flow:

```text
Pod 10.0.1.143
  -> private subnet route table
  -> Transit Gateway or VPN/DX
  -> on-premises network
```

The source IP remains the Pod IP.

The on-premises firewall must:

- route to the Pod CIDR;
- allow the source Pod IP;
- and account for address overlap.

For a VPC with custom networking, on-premises routes may need to include the separate Pod subnet CIDR.

### 8.6 Pod to another VPC

Typical flow:

```text
Pod -> VPC route table
  -> Transit Gateway / peering
  -> destination VPC
```

For VPC peering, the source Pod IP remains the Pod IP.

The route tables and security groups/NACLs must allow the traffic.

The CIDRs must not overlap.

---

## 9. CIDR planning

### 9.1 The CIDRs that must be planned separately

| CIDR | Managed by | Purpose |
|---|---|---|
| VPC CIDR | AWS network administrator | Entire VPC address space |
| Public subnet CIDRs | AWS network administrator | Load balancers, NAT Gateways, public resources |
| Private subnet CIDRs | AWS network administrator | Nodes, Pods, private load balancers |
| Pod subnet CIDR, custom networking | AWS network administrator / CNI | Pod IP allocation |
| Kubernetes Service CIDR | EKS/Kubernetes cluster configuration | Virtual ClusterIPs |
| Kubernetes Pod CIDR in some Kubernetes distributions | Kubernetes/CNI | Pod network in non-EKS distributions |
| On-premises CIDRs | On-premises network administrator | VPN/DX/TGW routing |
| Other VPC CIDRs | AWS network administrator | Peering/TGW routing |

In EKS VPC CNI, the Pod IP pool normally comes from VPC subnet CIDRs. The Kubernetes Pod CIDR concept from other distributions does not directly mean the same thing.

### 9.2 Overlap rules

Avoid overlapping CIDRs between:

- the VPC;
- the Kubernetes Service CIDR;
- on-premises networks;
- peered VPCs;
- and Transit Gateway-connected networks.

The Kubernetes Service CIDR must not overlap the VPC CIDR or the networks that need to communicate with the cluster.

If a Service CIDR is `172.20.0.0/16`, avoid using that range in:

- the VPC;
- on-premises;
- or other routed networks.

### 9.3 IPv4 example

```text
VPC:                  10.0.0.0/16
public subnet A:      10.0.0.0/24
public subnet B:      10.0.3.0/24
private node subnet A:10.0.1.0/24
private node subnet B:10.0.2.0/24
Service CIDR:         172.20.0.0/16
on-premises:          192.168.0.0/16
other VPC:            10.1.0.0/16
```

These ranges do not overlap.

### 9.4 IPv6

EKS supports IPv6 clusters.

In IPv6 mode:

- the VPC has an IPv6 CIDR, normally a `/56`;
- subnets receive IPv6 `/64` ranges;
- Pods receive IPv6 addresses;
- Kubernetes Services receive IPv6 ClusterIPs;
- and the cluster uses IPv6 routing.

The basic topology is the same:

```text
IPv6 Pod -> IPv6 ClusterIP -> kube-proxy DNAT -> IPv6 Pod
```

Internet IPv6 egress uses an Egress-Only Internet Gateway rather than IPv4 NAT Gateway behavior.

IPv4/IPv6 dual-stack behavior depends on cluster configuration and CNI support. Do not assume dual-stack without verifying the EKS cluster configuration.

---

## 10. Security groups and Network ACLs

### 10.1 Security groups

Security groups are stateful.

They control:

- allowed source/destination;
- protocol;
- port;
- and whether return traffic is automatically allowed.

In EKS:

- worker nodes have node security groups;
- the EKS cluster security group controls control-plane-to-node traffic;
- load balancer security groups control client-to-load-balancer traffic;
- Pod security groups can be assigned through security groups for Pods;
- and interface endpoint security groups control endpoint traffic.

A Pod-to-Service packet must be allowed by:

- the source Pod security group;
- the destination Pod security group;
- and any node/network interface security group in the path.

For a public ALB:

```text
client -> ALB security group :443
ALB -> Pod security group :8080
```

The ALB security group must allow inbound HTTPS.

The Pod security group must allow inbound traffic from the ALB security group or ALB subnet ranges.

### 10.2 Network ACLs

Network ACLs are stateless.

They require explicit inbound and outbound rules.

NACLs apply to subnet traffic. They are often used for broad subnet-level controls.

For a Pod-to-Internet connection:

- the private subnet outbound NACL must allow the request;
- the public subnet NACL must allow NAT traffic;
- and return traffic must be explicitly allowed by the relevant NACL rules.

Security groups are stateful, but NACLs are not.

### 10.3 Cluster security group

EKS creates a cluster security group.

The cluster security group is used for control-plane-to-node communication.

It is separate from:

- the node security group;
- the Pod security group;
- and the load balancer security group.

The cluster security group is not the same as the Kubernetes Service CIDR.

---

## 11. EKS control plane and worker nodes

Amazon EKS manages the Kubernetes control plane:

- Kubernetes API server;
- etcd;
- controllers;
- scheduler;
- and control-plane availability.

The EKS control plane runs in an AWS-managed VPC.

The EKS API endpoint can be:

- public;
- private;
- or both.

The endpoint DNS name resolves to AWS-managed endpoint addresses.

The worker nodes run in the customer's VPC.

The worker node:

- has an EC2 ENI and private IP;
- runs kubelet;
- runs kube-proxy;
- runs the VPC CNI;
- and hosts Pods.

The control plane communicates with nodes and kubelet through EKS-managed networking and the cluster security group.

The control plane does not assign Pod IPs. The VPC CNI assigns Pod IPs.

The control plane does not implement a Service ClusterIP. `kube-proxy` on nodes implements the ClusterIP rules.

The control plane does not create an ALB. AWS Load Balancer Controller creates/configures the ALB.

---

## 12. Who manages what?

| Layer | Owner / manager | Responsibility |
|---|---|---|
| VPC CIDR | AWS account network administrator | Defines VPC address space |
| Subnet CIDRs | AWS account network administrator | Defines address pools and AZ placement |
| Route tables | AWS account network administrator | Defines next hops |
| Internet Gateway | AWS account network administrator / AWS | Provides VPC Internet routing |
| NAT Gateway | AWS account network administrator / AWS | Source NAT for private subnet Internet egress |
| VPC endpoints | AWS account network administrator / AWS | Private AWS service access |
| Transit Gateway/VPN/DX | AWS network administrator | On-premises and inter-VPC routing |
| Security groups | AWS account network administrator | Stateful filtering |
| Network ACLs | AWS account network administrator | Stateless subnet filtering |
| EKS control plane | AWS | Runs Kubernetes control-plane components |
| EKS API endpoint | AWS | Provides Kubernetes API endpoint |
| Worker nodes | Customer/AWS depending on node type | Runs kubelet and node networking |
| VPC CNI | Amazon / customer configuration | Assigns Pod IPs and configures Pod interfaces |
| Pod IP | VPC CNI | Assigns real VPC private address |
| Kubernetes Service CIDR | EKS cluster configuration | Defines virtual ClusterIP range |
| Kubernetes Service ClusterIP | Kubernetes API / kube-proxy | Stable virtual Service address |
| EndpointSlice | Kubernetes control plane | Stores real Pod IP:port endpoints |
| kube-proxy | Kubernetes node component | Programs ClusterIP DNAT rules |
| CoreDNS | Kubernetes add-on | Resolves Kubernetes Service names |
| Route53 | AWS | Public/private DNS zones and records |
| Ingress resource | Kubernetes user/admin | Defines host/path routing rules |
| AWS Load Balancer Controller | Customer add-on | Creates/configures AWS ALB/NLB |
| ALB/NLB | AWS | Receives and forwards load-balanced traffic |
| Target group | AWS Load Balancer Controller / AWS | Lists load balancer targets |
| Pod | Kubernetes workload | Runs application process |

---

## 13. End-to-end ingress example

Assume:

```text
VPC:             10.0.0.0/16
private subnet:  10.0.1.0/24
Service CIDR:    172.20.0.0/16
Pod A:           10.0.1.143
Pod B:           10.0.2.173
Service ClusterIP: 172.20.10.15
ALB DNS:         app-123.us-east-1.elb.amazonaws.com
Route53 record:  app.example.com -> ALB DNS
```

The packet flow:

```text
1. Client queries app.example.com.
2. Route53 returns the ALB DNS name.
3. Client resolves the ALB DNS name to AWS-managed ALB IPs.
4. Client sends HTTPS to the ALB.
5. ALB listener accepts :443.
6. ALB host/path rule selects the target group.
7. Target group contains Pod A or Pod B IP:8080.
8. ALB sends the packet to the selected Pod IP.
9. Pod receives the packet on container port 8080.
```

The ALB does not send traffic to `172.20.10.15`.

The ALB target group contains real Pod IPs or node IPs.

The Kubernetes Service ClusterIP is used when a Pod or another client connects to the Service inside the cluster.

---

## 14. End-to-end Service example

Assume:

```text
Pod A:             10.0.1.143
Pod C:             10.0.2.173
Service api:       172.20.10.15:80
EndpointSlice:     10.0.1.143:8080
                   10.0.2.173:8080
```

Pod A sends:

```text
destination: 172.20.10.15:80
source:      10.0.1.143
```

The node's kube-proxy rule:

```text
select endpoint 10.0.2.173:8080
DNAT 172.20.10.15:80 -> 10.0.2.173:8080
```

The packet becomes:

```text
source:      10.0.1.143
destination: 10.0.2.173:8080
```

Pod C receives it.

The return packet is translated back through the connection tracking state.

The source Pod IP remains `10.0.1.143`.

The ClusterIP is only virtual.

---

## 15. End-to-end Internet egress example

Assume:

```text
Pod A:             10.0.1.143
private subnet:    10.0.1.0/24
NAT Gateway EIP:   198.51.100.20
external API:      203.0.113.50
```

The packet flow:

```text
1. Pod A sends to 203.0.113.50:443.
2. Private subnet route table sends 0.0.0.0/0 to NAT Gateway.
3. NAT Gateway performs source NAT.
4. Source becomes 198.51.100.20.
5. NAT Gateway sends traffic to Internet Gateway.
6. External API sees 198.51.100.20.
7. Return traffic goes to 198.51.100.20.
8. NAT Gateway translates the destination back to 10.0.1.143.
9. Pod A receives the response.
```

The external API does not see `10.0.1.143`.

The NAT Gateway owns the public source address.

---

## 16. Debugging IP topology

### 16.1 Identify the address type

Ask:

1. Is it a VPC private IP?
2. Is it a Kubernetes Service ClusterIP?
3. Is it a load balancer address?
4. Is it a NAT Elastic IP?
5. Is it a public DNS name?
6. Is it an IPv4 or IPv6 address?

### 16.2 Check the path

For ingress:

```text
Route53 record
  -> load balancer DNS
  -> load balancer listener
  -> target group
  -> target IP
  -> Pod/container port
```

For Service:

```text
Service DNS name
  -> ClusterIP
  -> kube-proxy DNAT
  -> EndpointSlice Pod IP
  -> container port
```

For egress:

```text
Pod IP
  -> route table
  -> NAT/VPC endpoint/TGW/VPN
  -> destination
```

### 16.3 Useful checks

Inside a Pod:

```bash
ip addr
ip route
cat /etc/resolv.conf
nslookup api.default.svc.cluster.local
curl -v http://api.default.svc.cluster.local
```

On a node:

```bash
ip addr
ip route
sudo iptables -t nat -L -n
sudo ipvsadm -Ln
```

In Kubernetes:

```bash
kubectl get svc -A
kubectl get endpointslice -A
kubectl get pods -A -o wide
kubectl describe svc api
kubectl describe endpointslice -l kubernetes.io/service-name=api
kubectl get ingress -A
kubectl describe ingress app
```

AWS:

```bash
aws eks describe-cluster --name <cluster> --query 'cluster.{endpoint: endpoint,clusterIpv4Cidr: kubernetesNetworkConfig.serviceIpv4Cidr,vpc:vpcConfig}'
aws ec2 describe-route-tables
aws ec2 describe-network-acls
aws ec2 describe-security-groups
aws elbv2 describe-load-balancers
aws elbv2 describe-target-health --target-group-arn <arn>
```

The exact `aws eks describe-cluster` output fields depend on AWS CLI version and cluster configuration.

---

## 17. Common misconceptions

### "The Service ClusterIP is a Pod IP"

False. A ClusterIP is virtual. A Pod IP is real.

### "The Pod IP is the node IP"

False. A node has an ENI and node IP. A Pod has a separate IP assigned by the CNI.

### "The ALB sends traffic to the ClusterIP"

Normally false. An ALB target group contains Pod IPs or node IPs.

### "The Kubernetes Service CIDR is the Pod CIDR"

False. The Service CIDR defines virtual ClusterIPs. Pod IPs come from VPC subnets or custom Pod subnets.

### "A Pod IP is always a VPC-routable address"

In normal EKS VPC CNI IPv4 operation, yes. In other CNI configurations or overlay networking, it may not be VPC-routable. EKS VPC CNI Pod IPs are normally VPC addresses.

### "A NAT Gateway changes the destination"

False. A NAT Gateway normally performs source NAT for Internet egress. It changes the source to the NAT Elastic IP.

### "Route53 assigns the Pod IP"

False. Route53 resolves names. The VPC CNI assigns Pod IPs.

### "The EKS control plane is inside the customer's VPC"

The EKS control plane is AWS-managed. EKS uses AWS-managed control-plane infrastructure and endpoint ENIs/networking connected to the customer's VPC. Worker nodes run in the customer's VPC.

### "Ingress is an AWS load balancer"

An Ingress is a Kubernetes API object. AWS Load Balancer Controller reads it and creates/configures an AWS load balancer.

---

## 18. Recommended architecture pattern

A typical production EKS pattern is:

```text
Internet
  -> Route53
  -> public ALB
  -> private subnet target group
  -> Pod IP:container port

Private subnet worker nodes
  -> VPC CNI
  -> Pod IP from subnet/custom Pod subnet

Pod
  -> CoreDNS
  -> Kubernetes Service ClusterIP
  -> kube-proxy DNAT
  -> selected Pod IP

Pod
  -> private subnet route table
  -> NAT Gateway
  -> Internet

Pod
  -> VPC endpoint
  -> AWS service

Pod
  -> Transit Gateway/VPN/DX
  -> on-premises
```

Recommended planning:

1. Define non-overlapping VPC, Service, on-premises, and other VPC CIDRs.
2. Put nodes and Pods in private subnets.
3. Put public load balancers in public subnets.
4. Put NAT Gateways in public subnets.
5. Use private subnet route tables to route Internet egress to NAT.
6. Use VPC endpoints for AWS services where practical.
7. Use Route53 for public/private DNS.
8. Use CoreDNS for Kubernetes Service DNS.
9. Use AWS Load Balancer Controller for ALB/NLB provisioning.
10. Use IP target mode where direct Pod targets are desired.
11. Use security groups and NACLs for defense in depth.
12. Monitor NAT Gateway, load balancer, and VPC endpoint capacity.
13. Avoid hard-coded Pod IPs.
14. Use Kubernetes Service DNS names for internal Service access.

---

## 19. Final mental model

Think of EKS networking as four separate planes:

1. **AWS VPC plane**
   - VPC/subnet CIDRs;
   - node IPs;
   - Pod IPs;
   - route tables;
   - NAT;
   - TGW/VPN;
   - security groups;
   - NACLs.

2. **Kubernetes virtual Service plane**
   - Service CIDR;
   - ClusterIP;
   - EndpointSlice;
   - kube-proxy;
   - DNAT.

3. **AWS load-balancer plane**
   - Route53;
   - ALB/NLB;
   - target groups;
   - Pod IP targets or node IP/NodePort targets.

4. **DNS plane**
   - CoreDNS;
   - VPC DNS resolver;
   - Route53 Resolver;
   - public/private hosted zones.

The key rule is:

> Pod IPs are real VPC addresses. Service ClusterIPs are virtual Kubernetes addresses. Load balancers are AWS-managed entry points. NAT Gateways provide public source addresses for private-subnet Internet egress.

That distinction explains most EKS IP-address behavior.