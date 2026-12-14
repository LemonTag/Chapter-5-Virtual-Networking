# Chapter-5-Virtual-Networking


## Scenario
I investigated the Azure virtual network, subnet security rules, routing configuration, private endpoint, and DNS records to determine how the workload reaches the storage account without using its public endpoint.


## Environment
THE ENVIRONMENT
- Platform: Microsoft Azure
- Environment: Live multi-user Azure training tenant
- Services: Azure Function App, Azure Storage Account, Microsoft Entra ID
- Tools: Azure Portal
- Access level: Reader access


## Investigation
1. THE VNET – Where does the traffic start?
I started by opening the virtual network (vnet-lab-chap5) and looking at its subnet configuration.

I found that the workload runs inside snet-workload. The subnet provides the private address range assigned to the workload.

This tells me where the traffic originates before investigating what happens when it leaves the subnet.

<img width="1892" height="714" alt="Screenshot 2026-12-04 182003" src="https://github.com/user-attachments/assets/ee03d492-8d38-4cfb-b372-b304140c92e1" />

2. THE NSG – What traffic is allowed?
Next, I checked the Network Security Group (NSG) attached to the workload subnet.

I reviewed its inbound and outbound security rules to understand what traffic is permitted or denied. I found a rule involving the source IP address 203.0.113.50.

An important distinction is that an NSG acts like a traffic filter. It checks traffic against rules based on things like source IP, destination IP, port, and protocol.

The NSG determines whether traffic is allowed, but it does not decide where the traffic travels next.

<img width="1518" height="512" alt="Screenshot 2026-12-04 182343" src="https://github.com/user-attachments/assets/9b4aefc2-7b8c-403f-8a5f-3f4caf72c705" />


3. THE ROUTE – Where does outbound traffic go?
I then opened the route table (rt-lab-workload) associated with the workload subnet.

I found that the route table sends traffic through a network virtual appliance. This means outbound traffic is generally directed through that appliance for inspection or filtering.

However, I discovered something important: traffic destined for the private endpoint does not follow the general forced-tunnel route.

Azure uses the longest prefix match when choosing between applicable routes. A more specific route, such as a /32 route for one IP address, takes priority over a less specific route.

This explains why the private endpoint can be reached without sending that traffic through the network appliance.

<img width="686" height="386" alt="Screenshot 2026-12-07 181345" src="https://github.com/user-attachments/assets/f46adc3b-b1e3-49dd-9086-57bcc75f6707" />

4. THE PRIVATE ENDPOINT – How does storage become reachable?
Next, I investigated the storage account and its networking configuration.

I found that public network access was disabled. Normally, this would prevent connections through the storage account's public endpoint.

However, the storage account has a private endpoint connected to the virtual network.

A private endpoint creates a private IP address inside the VNet that provides a connection to the Azure service through Azure Private Link.

This means the workload can communicate with the storage account using its private endpoint instead of relying on its public IP address.

<img width="946" height="437" alt="Screenshot 2026-12-07 182736" src="https://github.com/user-attachments/assets/7d4b3b06-58bc-40fa-8ad1-250edf90ccb2" />


<img width="834" height="409" alt="Screenshot 2026-12-07 183407" src="https://github.com/user-attachments/assets/c8b2b629-31e2-4789-843c-d125226d64c9" />

5. THE NAME – How does the application find the private IP?
Finally, I investigated DNS (Domain Name System).

I opened the private DNS zone and checked its DNS records.

I found that the storage account's name resolves to the private IP address associated with its private endpoint.

This is the final piece of the investigation. The application can request the storage account using its normal hostname, and DNS directs it to the private endpoint's IP address.

The application does not need to know or manually enter the private IP address.ket. 

<img width="879" height="427" alt="Screenshot 2026-12-07 184059" src="https://github.com/user-attachments/assets/238530d9-7919-4001-b1d8-af09c4d39fb9" />

Ticket resolution
The application reaches the customer-data storage account through a private endpoint inside the Azure virtual network.

The workload starts in snet-workload and uses DNS to resolve the storage account's hostname to the private endpoint's IP address. The NSG evaluates the traffic, and the route table's more specific private endpoint route takes priority over the general forced-tunnel route.

As a result, traffic reaches the storage account through Azure Private Link without using its public endpoint or passing through the network virtual appliance.

This explains why the application can reach the storage account even though public network access is disabled.



WHAT I WOULD FLAG

Although the connection works as configured, I would flag one thing for the network team.

The private endpoint traffic bypasses the network virtual appliance. I would confirm whether this is intentional and whether the organization has another method of monitoring and inspecting that traffic.



WHAT BROKE / WHAT SURPRISED ME
The most difficult part of this investigation was understanding how all five components worked together.

Initially, I struggled to understand how the VNet, NSG, route table, private endpoint, and DNS were connected.

What surprised me most was how DNS could resolve the storage account's normal hostname to a private IP address. I initially thought the application would need to know the private endpoint's IP address directly.

I also learned that having a route through a network appliance does not necessarily mean all traffic must pass through it. More specific routes can take priority.


PIM AND DEPLOYMENT RISKS

There are two different security concerns worth understanding here.

What happens if an organization does not use PIM?

Without Privileged Identity Management, organizations may leave users with permanent privileged access to Azure resources.

For example, an intern could retain Contributor or Owner permissions longer than necessary. If their account were compromised, an attacker could potentially use those permissions to make unauthorized changes.

PIM helps reduce this risk by allowing eligible users to activate privileged roles when needed, often with approval and time limits.

Importantly, PIM does not control network routes or DNS. Those are separate networking configurations.

What if interns or senior engineers deploy resources without reviewing them?

Careless deployments can introduce security risks, including:
- Incorrect route tables that send traffic through unexpected paths.
- NSG rules that allow more traffic than necessary.
- Private endpoints without the correct DNS configuration.
- Storage accounts accidentally exposed to public networks.
- Resources deployed with excessive permissions.
I would recommend reviewing network configurations before deployment and using Azure Policy to enforce organizational standards.

WHAT I LEARNED
1. VNet: A virtual network provides the private network where Azure resources communicate.
2. NSG: A Network Security Group filters traffic based on security rules.
3. Routing: Azure uses the longest prefix match to determine which route takes priority.
4. Private endpoints and DNS: Private endpoints provide private connectivity to Azure services, while DNS helps applications find their private IP addresses.
5. What I would do differently: I would draw the network path before investigating each component. This would help me understand how the five hops connect instead of treating them as separate configurations.


THE VNET: Where does the traffic start? Which subnet, which slice of address space?
The traffic starts inside the snet-workload subnet, which is part of the vnet-lab-chap5 virtual network.

THE NSG: What is the filter at the subnet edge allowing in and what is it denying?
The Network Security Group (NSG) checks traffic against security rules. I found a rule involving the IP address 203.0.113.50.


THE ROUTE: Where does the route table send outbound packets and why does some traffic ignore it?
The route table sends general outbound traffic through the network virtual appliance.

THE PRIVATE ENDPOINT: How does a PaaS service with public access disabled become reachable from inside the VNet?
The storage account has a private endpoint that provides a private IP address inside the VNet.


THE NAME: How did the app find the private address?
DNS (Domain Name System) translates the storage account's hostname into an IP address.

WHAT I WOULD FLAG: One or two lines. Even a correctly configured path has something worth noting: is the network team aware storage traffic bypasses inspection? Is that intended? A good analyst questions risky configurations they find and report back, not necessarily just an answer to their original question.

I would flag that traffic going to the private endpoint bypasses the network virtual appliance and its inspection. I would ask the network team whether this is intentional and confirm that other security controls are monitoring the storage traffic.
