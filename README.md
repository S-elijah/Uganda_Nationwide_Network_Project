# Uganda Nationwide Network Prototype

![Uganda nationwide network topology in Cisco Packet Tracer](images/01-topology.png)

A Cisco Packet Tracer learning project exploring how a central network could connect regional networks in Uganda, provide access to a shared web server, and use an edge firewall to regulate traffic from a simulated external network.

> **Project status:** A small lab prototype, not a real nationwide network or internet service. The design currently models Kampala, Mbarara and Gulu; it does not represent actual infrastructure or coverage across Uganda.

## Contents

- [Project goals](#project-goals)
- [Topology](#topology)
- [Devices and roles](#devices-and-roles)
- [Addressing plan](#addressing-plan)
- [How it works](#how-it-works)
- [Tests and current results](#tests-and-current-results)
- [Getting started](#getting-started)
- [Screenshots to add](#screenshots-to-add)
- [Security and publishing precautions](#security-and-publishing-precautions)
- [Limitations](#limitations)
- [Potential value for Uganda](#potential-value-for-uganda)
- [Possible improvements](#possible-improvements)

## Project goals

1. Connect three regional local area networks (LANs) to a central core over a simulated shared backbone.
2. Use OSPF to exchange internal routes and DHCP to provide addresses to regional devices.
3. Provide regional devices with access to one internal web server.
4. Restrict router command-line administration to a designated management PC using SSH and access control lists (ACLs).
5. Explore how an ASA firewall handles unsolicited traffic arriving from a simulated external network.
6. Practise testing, troubleshooting and documenting a network in Packet Tracer.

## Topology

```text
                                      SIMULATED EXTERNAL NETWORK
                                    External-Web-Server
                                         203.0.113.10
                                               |
                                      ASA 5505 firewall
                                  outside: 203.0.113.1
                                  inside:  192.168.1.1
                                               |
                                  CORE: 192.168.1.2
                                               |
                                      CORE
                                  /          \
                          BACKBONE-SW        SERVER-SW
                         /     |     \            |
                    KAMPALA  MBARARA  GULU   Internal web server
                       |        |       |        198.18.0.10
                   Kampala   Mbarara   Gulu
                     LAN       LAN      LAN
                  10.10.0.0 10.20.0.0 10.30.0.0
                     /24       /24      /24
```

The diagram is conceptual: it shows roles and traffic paths, not a geographic map or every cable. The external server is a **test device**, not a real internet connection. The internal web server is a separate device.

## Devices and roles

| Device | Role |
|---|---|
| CORE router | Connects the regional backbone, internal server LAN and ASA inside network. |
| KAMPALA router | Connects the Kampala LAN to the backbone and provides regional DHCP. |
| MBARARA router | Connects the Mbarara LAN to the backbone and provides regional DHCP. |
| GULU router | Connects the Gulu LAN to the backbone and provides regional DHCP. |
| BACKBONE-SW | Connects the four routers over a shared simulated backbone. |
| SERVER-SW | Connects the internal web server to CORE. |
| KAMPALA-SW, MBARARA-SW, GULU-SW | Connect PCs within each regional LAN. |
| ASA 5505 | Separates the CORE-facing inside network from the simulated external network. |
| Internal web server | Hosts the test website at `198.18.0.10`. |
| External-Web-Server | Simulates a device on an external network and can originate test requests. |
| Regional PCs | Test DHCP, connectivity and access to the internal web server. Kampala PC2 is the designated management PC. |

The original build guide suggested four Cisco 2911 routers, five Cisco 2960 switches and six PC-PT devices (two per region). Check the final `.pkt` file before stating exact models or counts in the repository; your actual devices may differ.

## Addressing plan

All networks below use a `/24` subnet mask (`255.255.255.0`). Addresses are for this isolated lab.

| Segment | Network | Key addresses |
|---|---|---|
| Shared backbone | `10.255.0.0/24` | CORE `10.255.0.1`; KAMPALA `10.255.0.11`; MBARARA `10.255.0.21`; GULU `10.255.0.31` |
| Kampala LAN | `10.10.0.0/24` | Gateway `10.10.0.1`; management PC2 `10.10.0.22` |
| Mbarara LAN | `10.20.0.0/24` | Gateway `10.20.0.1` |
| Gulu LAN | `10.30.0.0/24` | Gateway `10.30.0.1` |
| Internal server LAN | `198.18.0.0/24` | CORE `198.18.0.1`; web server `198.18.0.10` |
| CORE–ASA inside link | `192.168.1.0/24` | CORE `192.168.1.2`; ASA inside `192.168.1.1` |
| Simulated external LAN | `203.0.113.0/24` | ASA outside `203.0.113.1`; external server `203.0.113.10` |

`198.18.0.0/24` is used here for lab testing; `203.0.113.0/24` is reserved for documentation. Neither is a public internet service in this project.

## How it works

### Internal connectivity

The CORE and regional routers share a backbone switch. OSPF area 0 exchanges routes for the regional networks and the internal server LAN. Regional routers provide DHCP addresses to customer PCs. Kampala PC2 uses the static address `10.10.0.22`, which should be excluded from the Kampala DHCP pool.

A PC can request `http://198.18.0.10`. Its regional router forwards traffic across the backbone to CORE, which forwards it to the internal server LAN. This is **simulated internal web access**, not browsing the public internet. The server uses HTTP for the lab, so it is not an example of encrypted web traffic.

### Router management

Each router uses SSH version 2 for remote CLI access. Standard ACL 10 is applied to its VTY lines to permit management from Kampala PC2 (`10.10.0.22`). A successful SSH login from the management PC and a refused SSH attempt from a non-management PC were observed in the lab. Ordinary ping reaching a router does not mean SSH management is allowed.

The VTY ACL restricts **router management access**, not all traffic passing through the network. Verify the running and saved configuration of each router before relying on it.

### Simulated external edge

CORE connects to the ASA inside interface; the simulated external server connects to the ASA outside interface. The observed ASA configuration labels inside as security level 100 and outside as security level 0. No `access-group` lines were visible in the provided running configuration, and no explicit access list was shown at that check. ASA normally blocks unsolicited connections from lower-security to higher-security interfaces by default; Packet Tracer behaviour should be tested rather than assumed.

The ASA has routes to the three regional LANs and the internal server LAN through CORE (`192.168.1.2`). CORE has a route to the external test network through the ASA (`192.168.1.1`). A route identifies a path; it is not a firewall permission. No additional route was added on Kampala to enable customer access to the external network as part of this objective.

The ASA can filter traffic **only when that traffic crosses it**. It does not protect a bypass link or all traffic between devices within the internal network.

## Tests and current results

| Test | Observed result | What it shows or does not show |
|---|---|---|
| Regional PC → internal web server | Kampala, Mbarara and Gulu PCs loaded `http://198.18.0.10`; Kampala was checked again after the ASA route was added. | Internal web access worked in those tests; it is not a real internet test. |
| Management PC → router SSH | SSH from Kampala PC2 to CORE and each regional router succeeded after the VTY restrictions were configured. | The authorised lab management path worked. |
| Non-management PC → router SSH | Tested non-management PCs could ping relevant routers but their SSH attempts were refused. | VTY restrictions worked for the tested sources; ping and SSH are different services. |
| External server → internal web server | The web request timed out. In Simulation mode, a red cross appeared at the firewall. | This is consistent with a blocked request. **The packet details and drop reason were not captured**, so the exact cause is not yet confirmed. |

For the final firewall evidence, open the red-cross event in Simulation mode and record its packet type and OSI Model/drop reason. If available in your Packet Tracer version, use supported diagnostics or counters as additional evidence. A timeout alone can also result from routing, addressing, service or simulation issues.

## Getting started

1. Install Cisco Packet Tracer and open the project `.pkt` file once it has been added to this repository. The README itself does not contain the completed Packet Tracer project.
2. Inspect the topology and interface status. Allow time for the simulated links and routing to settle.
3. Check the regional PCs' addressing and the internal server's HTTP service.
4. On a regional PC, open **Desktop → Web Browser** and visit `http://198.18.0.10`.
5. To inspect the edge test, use **Simulation** mode and request that same address from **External-Web-Server**. Use **Capture/Forward** and inspect any dropped event.
6. Before changing anything, work on a copy and verify that the commands and interfaces match your Packet Tracer version and device configuration.
7. After verifying changes, save device configurations where supported and save the `.pkt` project separately. Saving one is not a substitute for checking the other.

This README records the observed design. It is not a complete configuration script; check the actual project file for the current configuration and model support.

## Screenshots to add

Take clear screenshots of your own Packet Tracer project and place them in an `images/` folder. These filenames are suggestions; no images are included by this README. Capture only safe, non-sensitive information.

| Suggested filename | Screenshot | What it should show |
|---|---|---|
| `01-topology.png` | Complete topology | Device labels, regional LANs, backbone, CORE, internal server, ASA and external server. |
| `02-addressing.png` | Addressing example | An IP configuration window, such as the management PC, with its lab IP, mask and gateway. |
| `03-ospf-routes.png` | Routing | A router's OSPF neighbour or route output, showing regional/internal networks. |
| `04-dhcp.png` | DHCP | A regional PC's automatically assigned lab IP, mask and gateway. |
| `05-internal-web.png` | Internal web test | A regional PC loading `http://198.18.0.10`. |
| `06-ssh-authorised.png` | Authorised SSH | A successful management-PC session, with credentials and sensitive output hidden. |
| `07-ssh-denied.png` | Restricted SSH | A non-management PC's refused SSH attempt, with credentials hidden. |
| `08-asa-interfaces.png` | ASA interfaces | The inside/outside names, security levels and lab IPs; avoid unrelated configuration and secrets. |
| `09-asa-routes.png` | ASA routes | Routes to the regional and internal server networks. |
| `10-external-test.png` | External test | External server's timeout and/or Simulation event list showing where the packet stopped. |
| `11-asa-drop-details.png` | Drop reason | The red-cross event's packet type and OSI Model/drop explanation, if available. |

After adding the files, you can embed selected screenshots in this README, for example:

```markdown
![Complete Packet Tracer topology](images/01-topology.png)
```

Only add image links once the matching files have actually been uploaded, to avoid broken images.

## Security and publishing precautions

- **Do not publish passwords, private keys, API keys or real personal data.** Do not type credentials into screenshots. Crop or redact any sensitive output.
- A lab password appeared in an earlier screenshot. Replace it locally with a unique lab credential; do not reuse a real account password. Do not share the old or new password.
- Inspect the `.pkt` file, router configurations and images before uploading. The project may contain saved device credentials or key material even if the README does not. Use non-sensitive lab-only credentials and remove or replace sensitive material before sharing; a file can retain saved configuration.
- Do not publish real subscriber details, production IP addressing, access credentials or private infrastructure diagrams. The addresses shown here are lab examples.
- Keep a private backup before making changes. Save the final project and test it again after reopening it.
- Use the lab only on systems you own or are authorised to test. Filtering policy for a real service should account for privacy, transparency, lawful process and access to information.
- A firewall, SSH and an ACL do not make a network completely secure. Test permitted as well as blocked traffic, and review policies regularly.

## Limitations

- Three simulated regional networks are not nationwide coverage. No capacity, throughput, coverage, availability or resilience claims have been measured.
- This is not a working ISP, a real external internet connection, or a production security assessment.
- There is one shared backbone segment, one CORE, one internal server and one edge ASA in this design. Their failure would affect service; redundancy and automatic failover are not demonstrated.
- The lab does not demonstrate a national filtering system, deep packet inspection, DNS/content filtering, comprehensive monitoring, DDoS protection or protection from internal threats.
- Unsolicited inbound access is the focus. Outbound internet access, NAT, stateful return traffic and public service publishing have not been fully designed or validated here.
- An external timeout and a red cross alone do not prove the precise drop reason. The ASA event details remain to be recorded.
- Only the traffic tested and the routes and configurations actually verified can be claimed to work. Device commands and security features differ by Packet Tracer version.
- No satellite link, real backhaul, customer billing, subscriber management, speed tiers, quality-of-service enforcement or real-world deployment is implemented.

## Potential value for Uganda

This prototype can be useful as a **learning and planning model**. It provides a way to practise linking regional networks, sharing a central service and testing a simple network boundary before investing in physical equipment. The example regions make it easier to discuss how future connectivity might support people and organisations in different parts of Uganda.

Any real benefit would depend on a separate, evidence-based design: local needs and affordability, power and backhaul, coverage, resilient infrastructure, security, privacy, accessibility, operating costs and applicable Ugandan regulatory requirements. This lab does not establish that a nationwide service is feasible or that it would improve access on its own.

## Possible improvements

- Record the ASA drop reason and verify the external and internal tests again after saving and reopening the project.
- Add documented, narrowly scoped rules only if they are needed for a defined policy and are supported by the simulated ASA; re-test after every change.
- Model redundant links, additional regions and a second core in a separate phase; test failure and recovery instead of assuming failover works.
- Explore monitoring and logging, more granular segmentation and secure service publishing within Packet Tracer's limits.
- Study real deployment requirements, including licensing, connectivity, operating costs, resilience and independent security review, before treating the design as a production proposal.
