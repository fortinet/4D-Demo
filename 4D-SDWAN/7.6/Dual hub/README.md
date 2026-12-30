# SD-WAN Dual Hub

This directory contains configuration to enable SD-WAN for two Hubs and two spokes using Dynamic BGP on Loopback with ADVPN 2.0.

In addition to the configuration files, there are topology diagrams provided in .png format, and .drawio format should you wish to edit or build upon the given topology.

# FortiOS version requirements

The IPsec tunnels in these configurations use Post-Quantum Cryptography (PQC) key exchange with ML-KEM-768 (`set addke1 ml-kem-768`).

- FortiOS 7.6.1 or later and IKEv2 are required on both the hubs and the branches.
- Some 7.6 builds only accept the numeric ID for this setting. If `ml-kem-768` is rejected, use `set addke1 36` instead. Run `set addke1 ?` to list the values your build supports.
- The PQC settings must match on both ends of each tunnel, so update the hubs and branches together.

# Topology

### Underlay
This diagram provides the physical ports used by the topologies, as well as some key IP addresses and networks.
![Dual hub branch underlay](./DH_SD_Underlay_76.png?raw=true "Underlay") 

### IPsec Overlay
This is the first step of the overlay to indicate the various IPSec VPN tunnels that are established over the underlay. The diagram associates the tunnel paths with the naming convention.
![Dual hub branch overlay IPsec](./DH_SD_IPSec_76.png?raw=true "IPsec Overlay") 

### BGP Overlay
This topology builds on the IPSec overlay topology to indicate how BGP settings on the hub and branch devices are selected.
![Dual hub branch overlay BGP](./DH_SD_bgp_76.png?raw=true "BGP Overlay") 
