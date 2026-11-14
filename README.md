[README_Bank_Branch_Network 1.md]

# Bank Branch Network -- Cisco Packet Tracer Project

A multi-branch enterprise network designed and simulated in **Cisco
Packet Tracer**. The project models a bank with a Head Office (HQ), a
DMZ, a protected internal server zone, and three branches: **Chennai,
Bangalore, and Mumbai**.

[Bank Branch Network topology]
<img width="1300" height="606" alt="BANK NETWORK WITH 3 BRANCH" src="https://github.com/user-attachments/assets/04e252a8-f121-4cdf-bb30-cc4b1b88ffad" />


## 1. Project Overview

The network is designed to demonstrate secure communication between a
bank's head office and its branches while maintaining segmentation,
availability, and controlled access to services.

### Project objectives

-   Provide redundant internet connectivity through two ISPs.
-   Connect three branches to HQ using redundant paths.
-   Separate Staff, ATM, and Guest traffic using VLANs.
-   Place public-facing Web and Mail services in a DMZ.
-   Keep internal Application and Backup servers in a separate server
    zone.
-   Demonstrate routing, gateway, and link redundancy.
-   Apply ACLs to restrict access between network zones.

## 2. Network Sites and Components

  -----------------------------------------------------------------------
  Site / Zone                         Main components
  ----------------------------------- -----------------------------------
  Internet / Provider                 Cloud-PT, ISP-1, ISP-2

  Head Office core                    Core-RTR1, Core-RTR2, MLS1, MLS2

  HQ DMZ                              Switch4, Web Server, Mail Server

  HQ server zone                      Switch5, App Server, Backup Server

  Chennai branch                      Br1-Router, Switch1, PC1--PC3,
                                      Access Point1, Laptop1--Laptop2

  Bangalore branch                    Br2-Router, Switch2, PC4--PC6,
                                      Access Point2, Laptop3--Laptop4

  Mumbai branch                       Br3-Router, Switch3, PC7--PC9,
                                      Access Point3, Laptop5--Laptop6
  -----------------------------------------------------------------------

**Device models used:** Cisco 2911 routers, 3560-24PS multilayer
switches, 2960-24TT access switches, Cloud-PT, Server-PT, PC-PT,
Laptop-PT, and AccessPoint-PT.

## 3. Key Technologies Implemented

  -----------------------------------------------------------------------
  Technology                          Purpose in this project
  ----------------------------------- -----------------------------------
  VLANs and 802.1Q trunking           Segment Staff, ATM, Guest, DMZ, and
                                      server traffic

  Router-on-a-stick                   Inter-VLAN routing at each branch

  DHCP                                Automatic IP assignment for branch
                                      clients

  OSPF (Area 0)                       Dynamic routing between core and
                                      branch devices

  Dual ISP                            Primary and backup internet paths

  NAT / PAT                           Translate internal addresses for
                                      ISP connectivity

  HSRP                                Provide redundant default gateways
                                      for HQ VLANs 100 and 200

  EtherChannel                        Bundle three physical links between
                                      MLS1 and MLS2

  Extended ACLs                       Restrict guest, DMZ, and
                                      internet-edge traffic

  Frame Relay                         Simulate the provider connection
                                      between the two ISPs

  Wireless LAN                        Connect branch laptops through
                                      access points
  -----------------------------------------------------------------------

## 4. VLAN and IP Addressing Plan

### Branch VLANs

    VLAN Name      Purpose
  ------ --------- ---------------------------------------
      10 STAFF     Staff PCs and branch wireless clients
      20 ATM       ATM network segment
      30 GUEST     Guest network segment
     100 DMZ       HQ Web and Mail servers
     200 SERVERS   HQ App and Backup servers

### Branch subnets

  Branch      Staff (VLAN 10)   ATM (VLAN 20)     Guest (VLAN 30)
  ----------- ----------------- ----------------- -----------------
  Chennai     `10.20.10.0/24`   `10.20.20.0/24`   `10.20.30.0/24`
  Bangalore   `10.30.10.0/24`   `10.30.20.0/24`   `10.30.30.0/24`
  Mumbai      `10.40.10.0/24`   `10.40.20.0/24`   `10.40.30.0/24`

### HQ server networks

              VLAN Network           Virtual gateway
  ---------------- ----------------- -----------------
        100 -- DMZ `10.10.10.0/24`   `10.10.10.1`
    200 -- SERVERS `10.10.30.0/24`   `10.10.30.1`

### Static server addresses

  Server          IP address         Default gateway
  --------------- ------------------ -----------------
  Web Server      `10.10.10.10/24`   `10.10.10.1`
  Mail Server     `10.10.10.11/24`   `10.10.10.1`
  App Server      `10.10.30.11/24`   `10.10.30.1`
  Backup Server   `10.10.30.12/24`   `10.10.30.1`

Branch PCs and wireless laptops are DHCP clients. Each branch router
provides DHCP pools for its Staff, ATM, and Guest VLANs.

## 5. Network Design and Traffic Flow

1.  Branch clients connect to their local access switch. The switch
    assigns wired endpoints to the appropriate VLAN.
2.  The branch router uses 802.1Q subinterfaces to route between the
    branch VLANs and provides DHCP.
3.  Each branch router has two routed uplinks: one to MLS1 and another
    to MLS2.
4.  OSPF Area 0 advertises internal routes between branches and HQ.
5.  MLS1 and MLS2 are connected through a three-link EtherChannel trunk
    carrying VLANs 100 and 200.
6.  HSRP provides virtual default gateways for the DMZ and server VLANs.
    MLS1 is preferred for VLAN 100; MLS2 is preferred for VLAN 200.
7.  Core-RTR1 uses ISP-1 as the preferred internet path. Core-RTR2 and
    ISP-2 provide the backup path.
8.  PAT translates internal addresses when traffic exits through the
    ISP-facing interfaces.

## 6. Security Policy

The lab uses extended ACLs to demonstrate traffic restrictions:

-   **GUEST-IN:** Guest clients are allowed to obtain DHCP addresses but
    are denied access to internal `10.0.0.0/8` networks.
-   **DMZ-IN:** Restricts DMZ-initiated connections into the internal
    bank network.
-   **SERVER-OUT:** Blocks Guest and DMZ access to the server zone while
    permitting the traffic described in the project configuration.
-   **ISP-IN:** Filters inbound traffic at the ISP-facing interfaces.

ACLs should be applied after basic connectivity has been configured and
tested, then the connectivity tests should be repeated.

## 7. Verification and Testing

The project document defines the following checks. These are **test
procedures and expected outcomes**; mark them as passed in your lab
notes only after running them in Packet Tracer.

### Infrastructure checks

  -----------------------------------------------------------------------------
  Command                       Device                  Expected check
  ----------------------------- ----------------------- -----------------------
  `show frame-relay pvc`        ISP-1                   Frame Relay PVC is
                                                        ACTIVE

  `show etherchannel summary`   MLS1                    Port-channel1 is up and
                                                        member links are
                                                        bundled

  `show standby brief`          MLS1 / MLS2             Correct active HSRP
                                                        switch for each VLAN

  `show ip ospf neighbor`       MLS1 / routers          Expected OSPF
                                                        adjacencies are present

  `show ip route ospf`          Branch router           OSPF-learned routes are
                                                        installed

  `show ip dhcp binding`        Branch routers          Client leases are
                                                        listed

  `show ip nat translations`    Core router             PAT entries appear
                                                        after outbound traffic
  -----------------------------------------------------------------------------

### End-to-end checks

  -----------------------------------------------------------------------
  Test                    Source                  Expected result
  ----------------------- ----------------------- -----------------------
  Ping `10.10.10.10`      Staff PC at a branch    Success

  Ping `8.8.8.8`          Staff, ATM, and Guest   Success
                          clients                 

  Ping `10.10.30.11`      Staff or ATM client     Success

  Ping `10.10.30.11`      Guest client            Blocked by server-zone
                                                  policy

  Ping a Staff address    Guest client            Blocked by guest policy
  from Guest                                      

  Browse                  Staff PC                Web page loads
  `http://10.10.10.10`                            

  Send and receive email  Staff PCs in different  Mail delivery succeeds
                          branches                

  Ping between branch     Wireless clients        Success
  laptops                                         
  -----------------------------------------------------------------------

### Failover exercises

1.  **ISP failover:** Shut down Core-RTR1's ISP-facing interface and
    test access to `8.8.8.8` from a branch client. Restore the interface
    with `no shutdown`.
2.  **EtherChannel member failure:** Disconnect one of the three MLS
    inter-switch links and check that connectivity to HQ zones
    continues.
3.  **HSRP gateway failover:** Shut down MLS1's VLAN 100 SVI and verify
    that MLS2 becomes Active.
4.  **Branch uplink failure:** Shut down one branch-facing MLS1 port and
    verify that the branch can continue reaching HQ through MLS2 after
    OSPF reconverges.

## 8. Skills Demonstrated

-   Cisco IOS router and switch configuration
-   VLAN creation and access/trunk port configuration
-   Router-on-a-stick inter-VLAN routing
-   DHCP configuration and client addressing
-   OSPF dynamic routing
-   NAT and PAT
-   HSRP gateway redundancy
-   EtherChannel link aggregation
-   Extended ACL design and application
-   Frame Relay WAN simulation
-   Server service configuration
-   Wireless access point and laptop connectivity
-   Network troubleshooting and failover testing

## 9. Limitations and Future Improvements

This is an educational Packet Tracer simulation, not a production-ready
banking network. The project document identifies these possible
improvements:

-   Deploy dedicated stateful firewalls and intrusion prevention at the
    perimeter, DMZ, and server zone.
-   Dual-home both server switches to both core switches to remove
    single points of failure.
-   Replace the simulated Frame Relay WAN with encrypted IPsec VPN or an
    appropriately secured MPLS service.
-   Use SSH, centralized AAA with TACACS+ or RADIUS, role-based
    accounts, banners, and centralized logging for device
    administration.
-   Add port security, DHCP snooping, Dynamic ARP Inspection, BPDU
    Guard, and disable unused switch ports.
-   Upgrade wireless security to WPA2/WPA3-Enterprise with 802.1X and a
    separate guest SSID.
-   Add OSPF and HSRP authentication and filter route advertisements.
-   Introduce a secondary data centre or disaster-recovery site with
    replicated services.
-   Add centralized monitoring with Syslog, SNMP, NetFlow, and
    NTP-synchronized logs.

## Repository Contents

``` text
bank-branch-network/
├── README.md
└── assets/
    └── bank-branch-network-topology.png
```

## Disclaimer

This project is created for learning and demonstration using Cisco
Packet Tracer. It is not a certified banking security architecture and
must not be deployed in a real financial environment without
professional redesign, security assessment, and compliance review.
oading README_Bank_Branch_Network 1.md…]()
