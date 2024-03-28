# Terminology

The Genisys application deals with a system of machines. Throughout this document, the "host" is defined as the device with the Genisys application installed on it while the "client" is any machine designated to be managed by the host. Any other devices will be referred to by their role in the network (ie. DNS server, DHCP server, etc.). When operating as a NAT (described below), the "LAN" interface refers to the network interface of the host to which the clients connect while the "WAN" interface refers to any other network interface of the host which has internet access.

# LAN Service Requirements

On the LAN interface of the host, Genisys configures DNS, DHCP, TFTP, FTP, and an HTTP(s) server. For integration with existing network infrastructure, configuration options are available to disable the DNS and DHCP services, but this mode of operation is not regularly tested by the core contribution team. The expected mode of operation is for the host to operate as a Network Address Translation (or NAT) gateway. This isolates the vulnerable boot process (TFTP operates over clear text) from the broader network. Each of the above services bind only to the LAN interface.

# WAN Service Requirements

On the WAN interface, Genisys configures a NodeJS server for user interaction. The NodeJS server and the internal HTTP server that listens for client startup notifications communicate through a MongoDB instance. The MongoDB instance can be located anywhere that the Genisys host can contact (LAN, WAN or Localhost) as both NodeJS and the HTTP server initiate new network requests to connect to the MongoDB instance. The system is only tested using a MongoDB instance on Localhost. See the article on Environment variables for more information on configuring Genisys for communication with MongoDB.

# Network Diagram

Below is a diagram showing an example network configuration for Genisys.

![Diagram showing a Genisys host seperating a LAN network with 4 machines connected to DNS, DHCP, TFTP, FTP, and HTTP services from a WAN network connected to the internet](assets/Network Diagram.svg)
