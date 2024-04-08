
# DNS: Creates the nessecary DNS, DHCP, and TFTP configurations to PXE boot clients

     DNS_DIR = '/etc'
     DNS_FILE = 'dnsmasq.conf'

# FTP: configuring and handling the vsftpd service

     Directory specified by user config.

# Kernel: this rule will overwrite sysctl.conf parameter assignment,
        file will need to be created beforehand.
    
        SYSCTL_FILE = "/etc/sysctl.d/99-ip-forwarding-rule.conf

# NAT: Manages the IPtables settings to allow the host system to perform NAT, IPv4 Assumed default
     IPV4_DIR = "/etc/iptables/rules.v4"

# NetPlan: Generates a Ubuntu netplan for the internal interface
         NETPLAN_DIR = '/etc/netplan'
         NETPLAN_FILE = '99-genisys.yaml'

# OS:  This module handles the downloading of OS files necessary for PXE booting a client machine.

    - vmlinuz (Kernel) & initrd/initramfs (Initial Ram Disk)
    - pxelinux.cfg
    - pxelinux.0 or GRUB (Depends on OS/Version)
    - Directory is network/tftp

# Preseed: Generates a Preseed file to be served over the network to a booting Debian system

       - network/tftp

# Script: moves either all scripts in the scripts directory
        defined in the configuration file, or only moves the specified scripts 
        if the move-all option is set to false into the correct FTP directory.

	- network/ftp

# syslinux: Generates the pxelinux.cfg files for the PXE version of SYSLINUX to boot

	-network/tftp