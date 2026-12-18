# ZTNA demonstration configuration for FortiOS 7.6 (4-D)

4-D Demo configurations complement the other three Ds: Define, Design, and Deploy. Use this sample configuration as a template for your own ZTNA solution, or as a reference during your deployment.

Before you start, review the 7.6 guides in the [4-D resource hub](https://docs.fortinet.com/4d-resources/ZTA):

- **Define:** [ZTNA Concept Guide](https://docs.fortinet.com/document/fortigate/7.6.0/ztna-concept-guide/126213)
- **Design:** [ZTNA Architecture Guide](https://docs.fortinet.com/document/fortigate/7.6.0/ztna-architecture/800134)
- **Deploy:** [ZTNA Deployment Guide](https://docs.fortinet.com/document/fortigate/7.6.3/ztna-deployment/813800/deployment-overview)

For more ZTNA documentation, see the [ZTNA solution hub](https://docs.fortinet.com/ztna/7.6).

# Overview

**Zero Trust Network Access (ZTNA)** gives users remote access to protected resources based on the identity of the device, its security posture, and user authentication. To do this, FortiClient, FortiClient EMS, and the FortiGate share information about each endpoint.

Required:
- FortiGate running FortiOS 7.6
- FortiClient EMS 7.4.1 or later
- FortiClient 7.4

Optional:
- FortiAnalyzer
- FortiAuthenticator

FortiAnalyzer and FortiAuthenticator are recommended in larger deployments that need centralized logging, monitoring, reporting, and authentication.

## Topology

The configuration uses the IP addresses in this diagram. Remote endpoints connect through port3, and the protected servers are behind port2.

![ZTNA demo topology](./ZTNA_topology_76.png?raw=true "ZTNA demo topology")

# How to

The web server, authentication, and policy settings are based on the [ZTNA Deployment Guide](https://docs.fortinet.com/document/fortigate/7.6.3/ztna-deployment/47505/deployment-procedures), which has step-by-step procedures. For RDP and SSH access, see the [ZTNA TCP forwarding access proxy example](https://docs.fortinet.com/document/fortigate/7.6.6/administration-guide/101256/ztna-tcp-forwarding-access-proxy-example) in the FortiOS Administration Guide.

1. Download the sample configuration, [ZTNA-demo-config.txt](./ZTNA-demo-config.txt).
2. Change the names, addresses, ports, and other values to match your environment. Replace placeholders such as `<password>` and `<CA certificate>`.
3. Make sure the server certificate that the configuration refers to, `ztna-wildcard`, exists on the FortiGate.
4. Work through the sections in order. Paste the configuration blocks into the FortiGate CLI, and complete the FortiClient EMS steps in the EMS GUI.
5. Use the debug commands in each section to check your work. The file includes sample output and what to look for.

The sections are as follows.

### 1. Configuring FortiClient EMS Fabric connector
- Connect the FortiGate to FortiClient EMS
- Verify the connection

### 2. Verify Tags are synchronized
- On FortiClient EMS, create the two security posture tags named in the configuration file. For the steps, see [Configuring EMS Security Posture tags](https://docs.fortinet.com/document/fortigate/7.6.3/ztna-deployment/224675/configuring-ems-security-posture-tags), which uses different tag names
- Verify that the tags are synchronized to the FortiGate

### 3. Configure a ZTNA Server to map to web servers using HTTPS access proxy
- Define the VIP and the HTTPS access proxy
- Map the access proxy to Web server 1 and Web server 2

### 4. Configure a ZTNA TCP forwarding access proxy for RDP and SSH
- Define a second VIP and the TCP forwarding access proxy
- Map RDP to the EMS server and SSH to the FortiAnalyzer

### 5. Configure the Authentication Scheme and Policy for user authentication
- Define the LDAP connection to the Windows AD server, which shares an address with FortiClient EMS in this example
- Define the user group that is allowed access
- Define the authentication method and the traffic that it applies to

### 6. Configure ZTNA policies to control access
- Define simple ZTNA policies that allow or deny access based on the user group and security posture tags

### 7. Configure ZTNA destinations on FortiClient EMS for TCP forwarding
- Add the RDP and SSH destinations that FortiClient EMS pushes to the endpoints

### 8. Connecting to ZTNA access proxy
- Connect from a registered endpoint
- Verify access with debug commands and logs

# Disclaimers

This configuration covers a basic ZTNA deployment on *FortiOS 7.6*, *FortiClient EMS 7.4*, and *FortiClient 7.4*. The sample output comes from a lab running *FortiOS 7.6.9* and *FortiClient EMS 7.4.9*. The start of the configuration file lists where the lab differs from this demo. The configuration may work on other releases, but test it before you deploy it.

For further design considerations, review the [ZTNA Architecture Guide](https://docs.fortinet.com/document/fortigate/7.6.0/ztna-architecture/800134) and the [Design considerations](https://docs.fortinet.com/document/fortigate/7.6.3/ztna-deployment/919452/design-considerations) in the ZTNA Deployment Guide. Design decisions may include:

- How to make FortiClient EMS reachable so that local and remote endpoints can register
- How to install FortiClient on the endpoints
- Which services to provide through the HTTPS access proxy, and which through the TCP forwarding access proxy
- Which authentication method to use
- Which users and user groups can access which resources
- IP addressing for public and private resources
- How to migrate from VPN-based remote access to ZTNA
