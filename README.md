

## Question 1

**Scenario:**  
You are briefing junior admins at BrightBank about Azure RBAC concepts. Help them match each concept to its definition to reinforce their understanding.

**Items and Choices:**

- **Security Principal** → User, group, or service principal requesting access  
- **Role Definition** → Collection of permissions (allowed actions)  
- **Scope** → Defines the boundary of access such as subscription or resource group  
- **Role Assignment** → Attaching a role definition to a principal at a scope

**Correct Answer:**  
Security Principal → User, group, or service principal requesting access  
Role Definition → Collection of permissions (allowed actions)  
Scope → Defines the boundary of access such as subscription or resource group  
Role Assignment → Attaching a role definition to a principal at a scope

**Score:** ✅ 1 out of 1

---

## Question 2

**Scenario:**  
You are the lead cloud architect at GlobalPharma, tasked with cost optimization. The CFO asks how billing information can be logically rolled up for departments like R&D, Sales, and HR.

**Choices:**

- Resource Groups  
- Resource Tagging  
- Azure Policy  
- Azure Blueprints

**Response:** Resource Tagging  
**Feedback:** Correct. Tags (name-value pairs) provide metadata that helps in billing rollups per department or project.  
**Correct Answer:** Resource Tagging  
**Score:** ✅ 1 out of 1

---

## Question 3

**Scenario:**  
You are a cloud engineer at MediLink Health, tasked with setting up a patient portal. The portal needs to be accessed securely from the internet, and traffic must be distributed evenly across multiple Azure VMs.

**Choices:**

- Internal Load Balancer  
- Public Load Balancer  
- Azure Bastion  
- Network Security Group

**Response:** Public Load Balancer  
**Feedback:** Correct. It distributes traffic from the internet to backend VMs using a public IP.  
**Correct Answer:** Public Load Balancer  
**Score:** ✅ 1 out of 1

---

## Question 4

**Scenario:**  
Your architecture team at BrightBank Ltd. wants to evaluate Azure Container Apps. Which benefits are true for this service? (Choose 2)

**Choices:**

- Provides full control over Kubernetes master nodes  
- Handles OS upgrades, scaling, and failover automatically  
- Requires manual networking setup for all containers  
- Enables microservices orchestration without cluster management  
- Only supports Linux containers

**Responses:**

- Handles OS upgrades, scaling, and failover automatically  
  - ✅ Feedback: Correct. Container Apps manage OS, scaling, and failover.  
- Enables microservices orchestration without cluster management  
  - ✅ Feedback: Correct. Orchestrates containers without requiring cluster expertise.

**Correct Answers:**  
Handles OS upgrades, scaling, and failover automatically  
Enables microservices orchestration without cluster management  
**Score:** ✅ 1 out of 1

---

## Question 5

**Scenario:**  
You are securing access to an Azure Storage account for BrightBank Ltd. The company wants VMs in a specific subnet to access the storage service privately over the Azure backbone, not the public internet.

**Choices:**

- Service Endpoint  
- VPN Gateway  
- Application Gateway  
- ExpressRoute

**Response:** Service Endpoint  
**Feedback:** Correct. Service Endpoints provide subnet-based private access to Azure services over the Azure backbone.  
**Correct Answer:** Service Endpoint  
**Score:** ✅ 1 out of 1

---

## Question 6

**Scenario:**  
You are a cloud administrator at TechLogix Corp. Your team is expanding operations into a new Azure region. They need to connect an existing VNet in East US with a new VNet in West Europe using Azure’s backbone, without exposing traffic to the internet.

**Choices:**

- Site-to-Site VPN  
- VNet Peering (Global)  
- Private Endpoint  
- ExpressRoute

**Response:** VNet Peering (Global)  
**Feedback:** Correct. Global VNet Peering allows seamless, private connectivity between VNets across regions.  
**Correct Answer:** VNet Peering (Global)  
**Score:** ✅ 1 out of 1

---

## Question 7

**Scenario:**  
You are a cloud engineer at MediHealth Systems. The DevOps team wants to automate VM operations using the Azure CLI. They ask you which command will restart a virtual machine named `MyVm` in a resource group called `MyResourceGroup`.

**Choices:**

- `az resource restart -g MyResourceGroup -n MyVm`  
- `az vm restart -g MyResourceGroup -n MyVm`  
- `az vm start -g MyResourceGroup -n MyVm`  
- `az group restart -n MyResourceGroup -n MyVm`

**Response:** `az vm restart -g MyResourceGroup -n MyVm`  
**Feedback:** Correct. This command restarts the VM in the specified resource group.  
**Correct Answer:** `az vm restart -g MyResourceGroup -n MyVm`  
**Score:** ✅ 1 out of 1

---

## Question 8

**Scenario:**  
You are deploying an app at MediLink Health that requires custom domains, SSL certificates, and daily backups.

**Which App Service Plan tiers support these requirements? (Choose 2)**

**Choices:**

- Free  
- Shared  
- Standard  
- Premium  
- Isolated

**Responses:**

- Standard  
  - ✅ Feedback: Correct. Includes custom domains, SSL, and backup options.  
- Premium  
  - ✅ Feedback: Correct. Expands features, performance, and advanced scaling.

**Correct Answers:** Standard, Premium  
**Score:** ✅ 1 out of 1

---

## Question 9

**Scenario:**  
As part of monitoring at FinSecure Ltd., the operations team wants to check if packets are allowed or denied when reaching a VM in Azure. They plan to use Network Watcher – IP Flow Verify.

**Statement:**  
Network Watcher’s IP Flow Verify can determine whether traffic is allowed or denied to or from a VM.

**Choices:**

- True  
- False

**Response:** True  
**Feedback:** Correct. IP Flow Verify checks against NSG and UDR rules to confirm packet flow status.  
**Correct Answer:** True  
**Score:** ✅ 1 out of 1

---

## Question 10

**Scenario:**  
At HealthSync Hospital, the IT security team wants to deploy self-service password reset (SSPR) for doctors and nurses. They must determine what options are configurable for authentication.

**Which of the following can be chosen as authentication methods for SSPR? (Choose 2)**

**Choices:**

- Email  
- Phone call  
- Hardware token  
- Username and password re-entry

**Responses:**

- Email  
  - ✅ Feedback: Correct. Email verification is a supported SSPR method.  
- Phone call  
  - ✅ Feedback: Correct. Phone call/text message verification is supported.

**Correct Answers:** Email, Phone call  
**Score:** ✅ 1 out of 1

## Question 11

**Scenario:**  
You are designing Autoscale rules for VM Scale Sets at FinBank Ltd. The system must dynamically adapt to demand spikes during peak trading hours.

**Choices:**

- Minimum, maximum, and default number of VM instances  
- Protocol awareness and traffic inspection  
- Scale-in and scale-out parameters  
- Manual approval before scaling each instance  
- Managed disks support

**Responses:**

- Minimum, maximum, and default number of VM instances  
  - ✅ Feedback: Correct. Autoscale requires defined thresholds for instance count.  
- Scale-in and scale-out parameters  
  - ✅ Feedback: Correct. Scale-in/out parameters define how scaling reacts to metrics.

**Correct Answers:**  
Minimum, maximum, and default number of VM instances, Scale-in and scale-out parameters, Managed disks support  
**Score:** ☑️ 0.67 out of 1

---

## Question 12

**Scenario:**  
At MediTech Global, the team is setting up DNS delegation. Match the DNS concept with its description.

**Matches:**

- DNS Zone → Hosts the DNS records for a specific domain  
- NS Records → Used when delegating a domain to Azure DNS by updating registrar  
- Alias Record → Points subdomains or resources dynamically within Azure  
- Custom Domain Verification → Proves ownership of a domain added to Azure DNS

**Correct Answers:**  
DNS Zone → Hosts the DNS records for a specific domain  
NS Records → Used when delegating a domain to Azure DNS by updating registrar  
Alias Record → Points subdomains or resources dynamically within Azure  
Custom Domain Verification → Proves ownership of a domain added to Azure DNS  
**Score:** ✅ 1 out of 1

---

## Question 13

**Scenario:**  
Your team, at ShopSphere Ltd., is reviewing App Service deployment slot features. Match each slot-related capability with its purpose.

**Responses:**

- Staging Slot → Used for validating changes before pushing to production  
- Auto Swap → Keeps configurations unique between slots (e.g., connection strings)  
- Slot-Specific Settings → Ensures a smooth, zero-downtime switch to production  
- Custom Domain Mapping → Redirects default app URL to a branded domain

**Correct Answers:**  
Staging Slot → Used for validating changes before pushing to production  
Auto Swap → Ensures a smooth, zero-downtime switch to production  
Slot-Specific Settings → Keeps configurations unique between slots (e.g., connection strings)  
Custom Domain Mapping → Redirects default app URL to a branded domain  
**Score:** ☑️ 0.5 out of 1

---

## Question 14

**Scenario:**  
You are an IT administrator at FinSecure Ltd., tasked with creating new user accounts. The HR department wants to ensure that each employee’s account is used for both authentication and authorization in Azure services.

**Choices:**

- A Microsoft Entra ID User Account  
- A Security Group membership  
- An Administrative Unit assignment  
- A Microsoft 365 license

**Response:** A Microsoft Entra ID User Account  
**Feedback:** Correct. Every employee must first have a Microsoft Entra ID account for authentication and authorization.  
**Correct Answer:** A Microsoft Entra ID User Account  
**Score:** ✅ 1 out of 1

---

## Question 15

**Scenario:**  
You are advising BrightTech Ltd. on connecting to Azure VMs. Match each connection method with its description.

**Matches:**

- RDP → GUI session for Windows VMs via TCP 3389  
- WinRM → Command-line session for Windows-based VMs  
- SSH → Secure, encrypted logins for Linux-based VMs  
- Bastion → Browser-based secure RDP/SSH over SSL

**Correct Answers:**  
RDP → GUI session for Windows VMs via TCP 3389  
WinRM → Command-line session for Windows-based VMs  
SSH → Secure, encrypted logins for Linux-based VMs  
Bastion → Browser-based secure RDP/SSH over SSL  
**Score:** ✅ 1 out of 1

---

## Question 16

**Scenario:**  
The IT team, at AgriTech Solutions, wants to use Azure Spot Instances to cut costs. They are guaranteed to run continuously once started.

**Choices:**

- True  
- False

**Response:** False  
**Feedback:** Correct. They are low-cost but not guaranteed to run continuously.  
**Correct Answer:** False  
**Score:** ✅ 1 out of 1

---

## Question 17

**Scenario:**  
You are modernizing deployments at GlobalPharma. A team member suggests moving from JSON ARM templates to Bicep for simplicity.

**Choices:**

- Provides a more compact and human-readable syntax  
- Removes the need for Azure CLI and PowerShell  
- Replaces the need for resource locks  
- Automatically enforces Azure Policies

**Response:** Provides a more compact and human-readable syntax  
**Feedback:** Correct. Bicep simplifies the syntax, making templates shorter and more readable.  
**Correct Answer:** Provides a more compact and human-readable syntax  
**Score:** ✅ 1 out of 1

---

## Question 18

**Scenario:**  
You are onboarding at FinSecure Ltd. and need to explain the Azure resource hierarchy to a new admin. Match the hierarchy levels with their purpose.

**Responses:**

- Management Group → Container for related resources of many types and regions  
- Subscription → Logical unit of Azure services linked to billing and identity  
- Resource Group → Provides scope above subscriptions for policy and budget inheritance  
- Resource → Individual service instance such as a VM or storage account

**Correct Answers:**  
Management Group → Provides scope above subscriptions for policy and budget inheritance  
Subscription → Logical unit of Azure services linked to billing and identity  
Resource Group → Container for related resources of many types and regions  
Resource → Individual service instance such as a VM or storage account  
**Score:** ☑️ 0.5 out of 1

---

## Question 19

**Scenario:**  
You have joined EduTech University as a Cloud Admin. You are explaining to junior admins the different group types and membership options in Microsoft Entra ID.

**Matches:**

- Security Group → Grants permissions for apps/resources in Azure  
- Microsoft 365 Group → Used to assign access to resources like SharePoint, Teams  
- Assigned Membership → Admin manually adds/removes users  
- Dynamic User Membership → Automatically adds members based on user attributes  
- Dynamic Device Membership → Automatically adds members based on device attributes

**Correct Answers:**  
Security Group → Grants permissions for apps/resources in Azure  
Microsoft 365 Group → Used to assign access to resources like SharePoint, Teams  
Assigned Membership → Admin manually adds/removes users  
Dynamic User Membership → Automatically adds members based on user attributes  
Dynamic Device Membership → Automatically adds members based on device attributes  
**Score:** ✅ 1 out of 1

---

## Question 20

**Scenario:**  
At GlobalPharma, a security architect claims: “With VNet Peering, the IP address ranges of the two VNets can overlap, as Azure will automatically translate them.”

**Choices:**

- True  
- False

**Response:** False  
**Feedback:** Correct. VNets must have unique, non-overlapping IP ranges to peer successfully.  
**Correct Answer:** False  
**Score:** ✅ 1 out of 1

---

## Question 21

**Scenario:**  
At EduSmart University, the IT team is mapping Application Gateway components to their respective roles to handle requests for multiple departments’ portals.

**Matches:**

- Listener → Accepts requests on specific ports and protocols  
- Backend Pool → Associates incoming traffic to backend targets  
- Routing Rules → Defines how requests are routed (basic or path-based)  
- Web Application Firewall (WAF) → Applies security filtering to incoming HTTP/S traffic  
- Health Probe → Validates the availability of backend servers

**Correct Answers:**  
Listener → Accepts requests on specific ports and protocols  
Backend Pool → Associates incoming traffic to backend targets  
Routing Rules → Defines how requests are routed (basic or path-based)  
Web Application Firewall (WAF) → Applies security filtering to incoming HTTP/S traffic  
Health Probe → Validates the availability of backend servers  
**Score:** ✅ 1 out of 1

---

## Question 22

**Scenario:**  
The IT team, at EduSmart University, configures SAS tokens for student access. A junior admin claims: A Shared Access Signature (SAS) provides permanent access to storage resources until revoked.

**Choices:**

- True  
- False

**Response:** False  
**Feedback:** Correct. SAS grants delegated, temporary access with start/end times and permissions.  
**Correct Answer:** False  
**Score:** ✅ 1 out of 1

---

## Question 23

**Scenario:**  
The IT director, at EduTech University, wants to implement Azure Policy to ensure compliance with governance standards.

**Choices:**

- Enforces compliance at scale  
- Provides real-time packet inspection  
- Supports remediation of non-compliant resources  
- Automatically applies reserved instance discounts

**Responses:**

- Enforces compliance at scale  
  - ✅ Feedback: Azure Policy enforces rules consistently at scale.  
- Supports remediation of non-compliant resources  
  - ✅ Feedback: Policies can remediate non-compliant resources.

**Correct Answers:**  
Enforces compliance at scale, Supports remediation of non-compliant resources  
**Score:** ✅ 1 out of 1

---

## Question 24

**Scenario:**  
You are an IT administrator at CloudRetail Corp. tasked with creating a new subscription for the marketing team. The finance manager asks who can actually create Azure subscriptions.

**Choices:**

- Any user with a Microsoft account  
- Only identities in Microsoft Entra ID or a trusted directory  
- Any external user invited as a guest in Entra ID  
- Any user assigned the Reader role in Azure

**Response:** Only identities in Microsoft Entra ID or a trusted directory  
**Feedback:** Correct. Only identities in Microsoft Entra ID, or directories trusted by Entra ID, can create a subscription.  
**Correct Answer:** Only identities in Microsoft Entra ID or a trusted directory  
**Score:** ✅ 1 out of 1

---

## Question 25

**Scenario:**  
You are a cloud engineer at RetailOne Corp, tasked with deploying VMs for an e-commerce platform. To comply with local regulations and minimize latency, management insists that VMs be deployed in a region close to customers in Germany.

**Choices:**

- Choose the cheapest available Azure region  
- Choose a region geographically close to users  
- Choose a region with the highest VM SKU availability  
- Choose a region where support staff are located

**Response:** Choose a region geographically close to users  
**Feedback:** Correct. Deploying VMs close to users reduces latency and ensures compliance with data residency regulations.  
**Correct Answer:** Choose a region geographically close to users  
**Score:** ✅ 1 out of 1

---

## Question 26

**Scenario:**  
The operations team, at PayCloud Systems, claims: Storage Service Encryption (SSE) is optional and must be manually enabled for each storage account.

**Choices:**

- True  
- False

**Response:** False  
**Feedback:** Correct. SSE is always on, encrypting data at rest automatically with AES-256.  
**Correct Answer:** False  
**Score:** ✅ 1 out of 1

---

## Question 27

**Scenario:**  
The IT security team, at BrightBank Ltd., wants to apply best practices when generating SAS tokens.

**Choices:**

- Always use HTTPS when generating or distributing SAS  
- Use long-term expiration dates for convenience  
- Reference stored access policies where possible  
- Share storage account keys with SAS for redundancy

**Responses:**

- Always use HTTPS when generating or distributing SAS  
  - ✅ Feedback: HTTPS ensures secure transmission of SAS tokens.  
- Reference stored access policies where possible  
  - ✅ Feedback: Stored access policies centralize SAS management.

**Correct Answers:**  
Always use HTTPS when generating or distributing SAS, Reference stored access policies where possible  
**Score:** ✅ 1 out of 1

---

## Question 28

**Scenario:**  
Your company, CloudRetail Corp., is adopting Bicep for deployments. They want to know what additional capabilities Bicep provides.

**Choices:**

- Provide smaller modules that can be referenced in main templates  
- Automatically detect resource dependencies  
- Replace Azure Monitor alerts  
- Eliminate the need for JSON ARM templates

**Responses:**

- Provide smaller modules that can be referenced in main templates  
  - ✅ Feedback: Bicep supports modularity by referencing smaller files.  
- Automatically detect resource dependencies  
  - ✅ Feedback: Bicep automatically detects resource dependencies.

**Correct Answers:**  
Provide smaller modules that can be referenced in main templates, Automatically detect resource dependencies  
**Score:** ✅ 1 out of 1

---

## Question 29

**Scenario:**  
You are working at EduSmart University, and a colleague states: App Service backups can be configured for Free and Shared plans.

**Choices:**

- True  
- False

**Response:** False  
**Feedback:** Correct. Only Standard and above support scheduled or manual backups.  
**Correct Answer:** False  
**Score:** ✅ 1 out of 1

---

## Question 30

**Scenario:**  
A helpdesk admin, at CloudRetail Corp., accidentally deletes a user account. The manager panics, thinking the account is lost forever.

**Statement:**  
“In Microsoft Entra ID, a deleted user account can be restored within 30 days.”

**Choices:**

- True  
- False

**Response:** True  
**Feedback:** Correct. Deleted Entra ID users can be restored for up to 30 days (soft delete).  
**Correct Answer:** True  
**Score:** ✅ 1 out of 1

## Question 31

**Scenario:**  
At GlobalPharma, the IT lead suggests using Azure Private DNS zones to replace their custom DNS servers.

**Statement:**  
Private DNS zones in Azure can provide name resolution across VNets and eliminate the need for custom DNS solutions.

**Choices:**  
- True  
- False

**Response:** True  
**Feedback:** Correct. Private DNS zones allow custom domain names and resolution across VNets.  
**Correct Answer:** True  
**Score:** ✅ 1 out of 1

---

## Question 32

**Scenario:**  
At ShopSphere Ltd., you’re configuring an internal accounting application where traffic must stay inside the company’s private network and never be exposed to the internet.

**Choices:**  
- Cross-premises traffic via VPN  
- Internet-facing web applications  
- Multi-tier applications inside a VNet  
- Line-of-business apps within the VNet

**Responses:**  
- Multi-tier applications inside a VNet  
  - ✅ Feedback: Useful for distributing traffic across tiers (e.g., web to app tier).  
- Line-of-business apps within the VNet  
  - ✅ Feedback: Internal LBs are ideal for internal-only business systems.

**Correct Answers:**  
Cross-premises traffic via VPN, Multi-tier applications inside a VNet, Line-of-business apps within the VNet  
**Score:** ☑️ 0.67 out of 1

---

## Question 33

**Scenario:**  
At CloudRetail Corp., you’re planning to use Private Link for sensitive workloads.

**Choices:**  
- Ensures traffic never leaves the Microsoft backbone  
- Enables peered VNets and on-premises networks to access resources privately  
- Replaces the need for service endpoints completely  
- Restricts exposure in case of a network security incident

**Responses:**  
- Ensures traffic never leaves the Microsoft backbone  
  - ✅ Feedback: Private Link traffic stays on Microsoft’s backbone network.  
- Restricts exposure in case of a network security incident  
  - ✅ Feedback: If a breach occurs, only the mapped resource is exposed.

**Correct Answers:**  
Ensures traffic never leaves the Microsoft backbone, Enables peered VNets and on-premises networks to access resources privately, Restricts exposure in case of a network security incident  
**Score:** ☑️ 0.67 out of 1

---

## Question 34

**Scenario:**  
At TechNova, a manager claims that Reader role assignments can modify resources in a subscription.

**Statement:**  
“Azure RBAC Reader role grants modification rights on resources.”

**Choices:**  
- True  
- False

**Response:** False  
**Feedback:** Correct. Only roles like Contributor or Owner can modify resources. Reader grants view permissions only.  
**Correct Answer:** False  
**Score:** ✅ 1 out of 1

---

## Question 35

**Scenario:**  
You are tasked with configuring Azure VMs for a hospital management solution. The CIO at HealthLink Systems wants both resilience and high uptime.

**Choices:**  
- Place two or more VMs in an Availability Set  
- Use Availability Zones in the same region  
- Use unmanaged disks  
- Configure a Load Balancer with the Availability Set  
- Deploy a single large VM instance

**Responses:**  
- Place two or more VMs in an Availability Set  
  - ✅ Feedback: Availability Sets provide redundancy across update and fault domains.  
- Configure a Load Balancer with the Availability Set  
  - ✅ Feedback: Load balancer ensures traffic distribution across VMs in the set.

**Correct Answers:**  
Place two or more VMs in an Availability Set, Use Availability Zones in the same region, Configure a Load Balancer with the Availability Set  
**Score:** ☑️ 0.67 out of 1

---

## Question 36

**Scenario:**  
At BrightBank, a new admin configures an NSG at the subnet level and assumes that rules will override NIC-level rules.

**Statement:**  
“NSG rules applied at the subnet level override rules applied at the NIC level.”

**Choices:**  
- True  
- False

**Response:** False  
**Feedback:** Correct. For traffic to be allowed, both subnet and NIC must have a matching allow rule.  
**Correct Answer:** False  
**Score:** ✅ 1 out of 1

---

## Question 37

**Scenario:**  
You are working at CloudRetail Corp. to configure Azure DNS for hosting domains.

**Choices:**  
- When a new tenant is created, it comes with a default domain in the form domainname.onmicrosoft.com.  
- You can add a custom domain but do not need to verify it.  
- DNS zones host DNS records for a domain.  
- You can only add A records; other record types are not supported.

**Responses:**  
- When a new tenant is created, it comes with a default domain in the form domainname.onmicrosoft.com.  
  - ✅ Feedback: New tenants get a default onmicrosoft.com domain.  
- DNS zones host DNS records for a domain.  
  - ✅ Feedback: DNS zones host the DNS records.

**Correct Answers:**  
When a new tenant is created, it comes with a default domain in the form domainname.onmicrosoft.com., DNS zones host DNS records for a domain.  
**Score:** ✅ 1 out of 1

---

## Question 38

**Scenario:**  
Researchers at Contoso Global Pharma need to store frequently accessed clinical trial files, while archival data should go into a cheaper long-term tier.

**Choices:**  
- Hot Tier  
- Cool Tier  
- Cold Tier  
- Archive Tier

**Response:** Archive Tier  
**Feedback:** Correct. Archive tier is for long-term retention (≥180 days) with retrieval latency.  
**Correct Answer:** Archive Tier  
**Score:** ✅ 1 out of 1

---

## Question 39

**Scenario:**  
You are asked to review Azure Storage options. Match the storage type to its use case.

**Responses:**  
- Azure Blob Storage → NoSQL store for structured, non-relational datasets  
- Azure Table Storage → Reliable messaging between application components  
- Azure Queue Storage → Massively scalable object storage for unstructured data  
- Azure File Storage → Managed SMB file shares for lift-and-shift applications

**Correct Answers:**  
Azure Blob Storage → Massively scalable object storage for unstructured data  
Azure Table Storage → NoSQL store for structured, non-relational datasets  
Azure Queue Storage → Reliable messaging between application components  
Azure File Storage → Managed SMB file shares for lift-and-shift applications  
**Score:** ☑️ 0.25 out of 1

---

## Question 40

**Scenario:**  
At MediLink Health, your compliance officer asks how to protect data in case of hardware, zone, or regional failures.

**Choices:**  
- LRS (Locally Redundant Storage)  
- ZRS (Zone-Redundant Storage)  
- GRS (Geo-Redundant Storage)  
- RA-GZRS (Read-Access Geo-Zone-Redundant Storage)

**Responses:**  
- GRS (Geo-Redundant Storage)  
  - ✅ Feedback: GRS replicates data asynchronously to a secondary region.  
- RA-GZRS (Read-Access Geo-Zone-Redundant Storage)  
  - ✅ Feedback: RA-GZRS adds read access to a secondary region, providing highest durability.

**Correct Answers:**  
GRS (Geo-Redundant Storage), RA-GZRS (Read-Access Geo-Zone-Redundant Storage)  
**Score:** ✅ 1 out of 1

## Question 41

**Scenario:**  
At GlobalPharma, IT is comparing Microsoft Entra ID P1 vs P2 licenses to decide which plan to adopt for their global workforce.

**Choices:**  
- Identity Protection (risk-based conditional access)  
- Self-service password reset  
- Privileged Identity Management (PIM)  
- Multi-factor authentication

**Responses:**  
- Identity Protection (risk-based conditional access)  
  - ✅ Feedback: Advanced risk detection is available in P2.  
- Privileged Identity Management (PIM)  
  - ✅ Feedback: Just-in-time access control is a P2 feature.

**Correct Answers:**  
Identity Protection (risk-based conditional access), Privileged Identity Management (PIM)  
**Score:** ✅ 1 out of 1

---

## Question 42

**Scenario:**  
You join EcoEnergy Corp. where your team is configuring IP addresses for workloads.

**Matches:**  
- Private IP Address → Used within a VNet or hybrid network connections  
- Public IP Address → Used for internet-facing communication, like Azure public services  
- Static IP Address → Manually selected and remains fixed within subnet’s range  
- Dynamic IP Address → Automatically assigned by Azure from available addresses

**Correct Answers:**  
Private IP Address → Used within a VNet or hybrid network connections  
Public IP Address → Used for internet-facing communication, like Azure public services  
Static IP Address → Manually selected and remains fixed within subnet’s range  
Dynamic IP Address → Automatically assigned by Azure from available addresses  
**Score:** ✅ 1 out of 1

---

## Question 43

**Scenario:**  
You are a cloud engineer at FinBank Ltd., deploying a customer-facing web app. The team wants automatic scaling based on CPU usage to ensure high availability during peak hours.

**Choices:**  
- Scale Up with more CPU and memory  
- Scale Out with autoscale rules  
- Add deployment slots  
- Use a free App Service Plan

**Response:** Scale Out with autoscale rules  
**Feedback:** Correct. Scale Out with autoscale ensures the number of VM instances increases/decreases dynamically based on metrics.  
**Correct Answer:** Scale Out with autoscale rules  
**Score:** ✅ 1 out of 1

---

## Question 44

**Scenario:**  
You join EduTech University as a cloud solutions architect. A junior asks you to explain key sections of a JSON ARM template.

**Responses:**  
- Parameters → Defines Azure services and components to deploy  
- Variables → Stores values you want to reuse throughout the template  
- Resources → Allows configurable input values during deployment  
- Outputs → Returns values after deployment for use elsewhere

**Correct Answers:**  
Parameters → Allows configurable input values during deployment  
Variables → Stores values you want to reuse throughout the template  
Resources → Defines Azure services and components to deploy  
Outputs → Returns values after deployment for use elsewhere  
**Score:** ☑️ 0.5 out of 1

---

## Question 45

**Scenario:**  
At BrightBank, the DevOps team is defining ARM templates. A developer suggests parameters are hard-coded values and cannot be changed at runtime.

**Statement:**  
Parameters in ARM templates are always fixed values and cannot be customized during deployment.

**Choices:**  
- True  
- False

**Response:** False  
**Feedback:** Correct. Parameters are specifically designed to allow flexibility by passing values at deployment time.  
**Correct Answer:** False  
**Score:** ✅ 1 out of 1

---

## Question 46

**Scenario:**  
At EcoEnergy Solutions, an admin applied a resource lock at the subscription level to protect critical workloads. A developer insists resources inside the subscription can still be deleted by owners.

**Statement:**  
“Resource locks at the subscription level prevent deletion of any resource within that subscription.”

**Choices:**  
- True  
- False

**Response:** True  
**Feedback:** Correct. Locks applied at a higher scope (subscription) inherit down to all resource groups and resources, preventing deletion.  
**Correct Answer:** True  
**Score:** ✅ 1 out of 1

---

## Question 47

**Scenario:**  
A fintech company, PayCloud Systems, wants to redirect client traffic based on different URL paths (e.g., /loans to one backend pool and /cards to another) using Application Gateway.

**Choices:**  
- Path-based routing  
- Multi-site routing  
- Round-robin routing  
- Global redirection

**Response:** Path-based routing  
**Feedback:** Correct. Routes traffic based on URL paths to different backend pools.  
**Correct Answer:** Path-based routing  
**Score:** ✅ 1 out of 1

---

## Question 48

**Scenario:**  
You are a network administrator at FinSecure Ltd. tasked with deploying a secure application in Azure. The team wants to logically represent their own network and extend it securely to Azure.

**Choices:**  
- Subnet  
- Virtual Network  
- Application Security Group  
- Public IP Address

**Response:** Virtual Network  
**Feedback:** Correct. A Virtual Network (VNet) is the logical representation of your private network in Azure.  
**Correct Answer:** Virtual Network  
**Score:** ✅ 1 out of 1

---

## Question 49

**Scenario:**  
At GlobalPharma, the IT team is designing subnets within a VNet. They want to ensure security and easier management.

**Choices:**  
- Provide logical divisions within a virtual network  
- Can have overlapping address ranges with other subnets in the same VNet  
- Improve security and performance management  
- Can be renamed or nested inside each other

**Responses:**  
- Provide logical divisions within a virtual network  
  - ✅ Feedback: Subnets divide a VNet into logical segments.  
- Improve security and performance management  
  - ✅ Feedback: Subnets help improve security and performance management.

**Correct Answers:**  
Provide logical divisions within a virtual network, Improve security and performance management  
**Score:** ✅ 1 out of 1

---

## Question 50

**Scenario:**  
You are helping FinSecure Ltd. choose between scaling methods for App Services.

**Responses:**  
- Scale Up → Increase/decrease number of VM instances automatically  
- Scale Out → Horizontal scaling across instances  
- Manual Scaling → Add more CPU, memory, or storage to the plan  
- Autoscale → Requires admin to change number of instances manually

**Correct Answers:**  
Scale Up → Add more CPU, memory, or storage to the plan  
Scale Out → Horizontal scaling across instances  
Manual Scaling → Requires admin to change number of instances manually  
Autoscale → Increase/decrease number of VM instances automatically  
**Score:** ☑️ 0.25 out of 1

## Question 51

**Scenario:**  
The dev team at Contoso Global Pharma wants to deploy containerized microservices quickly without managing virtual machines or Kubernetes clusters.

**Choices:**  
- Azure Virtual Machines  
- Azure Kubernetes Service (AKS)  
- Azure Container Instances (ACI)  
- Azure Functions

**Response:** Azure Container Instances (ACI)  
**Feedback:** Correct. ACI runs containers directly as a PaaS with no VM overhead.  
**Correct Answer:** Azure Container Instances (ACI)  
**Score:** ✅ 1 out of 1

---

## Question 52

**Scenario:**  
At MediTech Global, the operations team is planning Azure region deployment. They want to ensure resilience and compliance with local regulations.

**Choices:**  
- Data residency requirements  
- Pairing of regions for high availability  
- Default subscription quota per region  
- Tagging strategy for resources

**Responses:**  
- Data residency requirements  
  - ✅ Feedback: Region choice ensures compliance with data residency laws.  
- Pairing of regions for high availability  
  - ✅ Feedback: Most regions are paired to provide high availability and disaster recovery.

**Correct Answers:**  
Data residency requirements, Pairing of regions for high availability  
**Score:** ✅ 1 out of 1

---

## Question 53

**Scenario:**  
You are a storage administrator at CloudRetail Ltd., where the analytics team needs a massively scalable store for unstructured text and binary data, including images and video files.

**Choices:**  
- Azure Files  
- Azure Tables  
- Azure Blob Storage  
- Azure Queues

**Response:** Azure Blob Storage  
**Feedback:** Correct. Blob Storage is the best option for scalable, unstructured text and binary data.  
**Correct Answer:** Azure Blob Storage  
**Score:** ✅ 1 out of 1

---

## Question 54

**Scenario:**  
You are planning maintenance strategies for VMs at TechWave Ltd.

**Matches:**  
- Planned Maintenance → No action required from the user  
- Unplanned Hardware Maintenance → Automatically migrate (heal) the VM  
- Unexpected Downtime → Live migration initiated

**Correct Answers:**  
Planned Maintenance → No action required from the user  
Unplanned Hardware Maintenance → Live migration initiated  
Unexpected Downtime → Automatically migrate (heal) the VM  
**Score:** ☑️ 0.33 out of 1

---

## Question 55

**Scenario:**  
You are part of the cloud infrastructure team at FinSecure Ltd. To reduce errors, the team is considering using ARM templates instead of manual configuration.

**Choices:**  
- Reduce manual, error-prone, repetitive tasks  
- Provide packet inspection for security compliance  
- Express complex deployments as code  
- Replace Azure AD for identity management

**Responses:**  
- Reduce manual, error-prone, repetitive tasks  
  - ✅ Feedback: Templates automate repetitive tasks, minimizing human error.  
- Express complex deployments as code  
  - ✅ Feedback: Templates express infrastructure requirements and orchestration as code.

**Correct Answers:**  
Reduce manual, error-prone, repetitive tasks, Express complex deployments as code  
**Score:** ✅ 1 out of 1

---

## Question 56

**Scenario:**  
At FinSecure Ltd., you are designing a hub-and-spoke network model. To avoid deploying multiple VPN gateways, you want spokes to reuse the hub’s gateway.

**Choices:**  
- Enable Gateway Transit on the hub VNet  
- Enable Use Remote Gateway on the spoke VNet  
- Configure overlapping IP ranges  
- Add a Private Link in each spoke VNet

**Responses:**  
- Enable Gateway Transit on the hub VNet  
  - ✅ Feedback: Gateway Transit allows the hub to share its gateway.  
- Enable Use Remote Gateway on the spoke VNet  
  - ✅ Feedback: Spokes must be configured with “Use Remote Gateway” to use the hub’s gateway.

**Correct Answers:**  
Enable Gateway Transit on the hub VNet, Enable Use Remote Gateway on the spoke VNet  
**Score:** ✅ 1 out of 1

---

## Question 57

**Scenario:**  
You are working with EduTech University to review Azure routing.

**Responses:**  
- System Routes → Default Azure-created rules that handle traffic within VNets, across subnets, and to the internet  
- User-Defined Routes (UDRs) → Custom rules that let you control traffic flow by specifying next-hop targets  
- Service Chaining → Provides private connectivity to Azure services without exposing traffic to the internet  
- Private Link → Directs traffic from a VNet through a virtual appliance or gateway using user-defined routes

**Correct Answers:**  
System Routes → Default Azure-created rules that handle traffic within VNets, across subnets, and to the internet  
User-Defined Routes (UDRs) → Custom rules that let you control traffic flow by specifying next-hop targets  
Service Chaining → Directs traffic from a VNet through a virtual appliance or gateway using user-defined routes  
Private Link → Provides private connectivity to Azure services without exposing traffic to the internet  
**Score:** ☑️ 0.5 out of 1

---

## Question 58

**Scenario:**  
At EduTech University, the IT team wants to group virtual machines logically (e.g., web servers and app servers) to simplify rule management.

**Choices:**  
- Virtual Network  
- Network Security Group  
- Application Security Group  
- Azure Firewall

**Response:** Application Security Group  
**Feedback:** Correct. Application Security Groups (ASGs) group VMs logically for traffic control.  
**Correct Answer:** Application Security Group  
**Score:** ✅ 1 out of 1

---

## Question 59

**Scenario:**  
Your company, TechNova, recently purchased Microsoft 365 services. The IT admin must assign licenses so employees can access tools like Teams, Exchange Online, and OneDrive.

**Choices:**  
- Group membership type  
- Usage location  
- Federation settings  
- Administrative unit scope

**Response:** Usage location  
**Feedback:** Correct. The user’s usage location must be set before assigning licenses, as availability depends on region.  
**Correct Answer:** Usage location  
**Score:** ✅ 1 out of 1

---

## Question 60

**Scenario:**  
Your manager at GreenEnergy Corp is debating whether to scale up a single powerful VM or scale out with multiple smaller VMs. They want flexibility and automation.

**Choices:**  
- Vertical Scaling  
- Horizontal Scaling  
- Availability Sets  
- Manual Resizing

**Response:** Horizontal Scaling  
**Feedback:** Correct. Horizontal scaling (scale in/out) allows automated scaling across multiple VMs.  
**Correct Answer:** Horizontal Scaling  
**Score:** ✅ 1 out of 1
---
