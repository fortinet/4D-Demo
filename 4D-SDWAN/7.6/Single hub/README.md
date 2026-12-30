# SD-WAN Single Hub

This directory contains configuration to enable SD-WAN for a Hub and 2 spokes. Additionally, 4 extensions to SD-WAN are included to optinally enhance your SD-WAN deployment.

In addition to the configuration files, there are topology diagrams provided in .png format, and .drawio format should you wish to edit or build upon the given topology.

# FortiOS version requirements

The IPsec tunnels in these configurations use Post-Quantum Cryptography (PQC) key exchange with ML-KEM-768 (`set addke1 ml-kem-768`).

- FortiOS 7.6.1 or later and IKEv2 are required on both the hubs and the branches.
- Some 7.6 builds only accept the numeric ID for this setting. If `ml-kem-768` is rejected, use `set addke1 36` instead. Run `set addke1 ?` to list the values your build supports.
- The PQC settings must match on both ends of each tunnel, so update the hubs and branches together.

# Topology

### Underlay
This diagram provides the physical ports used by the topologies, as well as some key IP addresses and networks.
![Single hub branch underlay](./SD_underlay.png?raw=true "Underlay") 

### IPsec Overlay
This is the first step of the overlay to indicate the various IPSec VPN tunnels that are established over the underlay. The diagram associates the tunnel paths with the naming convention.
![Single hub branch overlay IPsec](./SD_overlay_ipsec.png?raw=true "IPsec Overlay") 

### BGP Overlay
This topology builds on the IPSec overlay topology to indicate how BGP settings on the hub and branch devices are selected.
![Single hub branch overlay BGP](./SD_overlay_BGP.png?raw=true "BGP Overlay") 