At this point, we should have a functional Nano and RPI4, but we need to configure the networks of each device so that they can communicate with one another. Additionally, we should configure a laptop to use for tethered and bench operations. This laptop is referred to as the OCU (operational command unit) from this point forward. 

Our Nano and RPI are connected directly via their Ethernet ports.  This makes connections between them relatively straightforward. However, Nautilus does not currently have space for an Ethernet switch, meaning that the connection to the OCU is managed through one computer using a USB-Ethernet adaptor. In our case, we use the RPI.  So essentially, we have to manage the connection between the RPI and Nano, the RPI and OCU, and forwarding between the Nano and OCU via the RPI. 

<img src="images/Network Diagram.jpg" alt=""/>

The IPs current in use are as follows:

* OCU (external): 192.168.2.1
* RPI (internal): 192.168.2.2
* Nano (internal): 192.168.2.3

We use the 192.168.2 subnet for internal addresses.


## Configure and Test Network
The following sections have instructions for each device to configure their network setup.

To test, ping the RPI and Nano from one another, and ping them both from the OCU. Once this has been confirmed, ssh between all machines. Consider setting up ssh keys to reduce the amount of password typing you'll have to do.  Please do your testing with Ethernet cables that are known to be working, and do this testing **before** putting the Nano or RPI in the robot. Make sure that your network setup is working before trying to assemble, having a broken network setup and trying to debug with devices in the robot is annoying. 


## Configuring the RPI's Network

### hosts
Our hosts file looks very similar to that of the OCU, we just need to define things as before, in `/etc/hosts`

    127.0.0.1 localhost
    127.0.1.1 rpi

    192.168.210.44 Nano jetson
    192.168.150.14 ocu katla

 In our case, the OCU's hostname is [katla](https://en.wikipedia.org/wiki/Catla). Change it to whatever you're using.

### 50-cloud-init.yaml
Our RPI image is Ubuntu 18.04, so we need to use netplan. To define our netplan interfaces, we put the following text in the `/etc/netplan/50-cloud-init.yaml` file.

    network:
      version: 2
      renderer: networkd
      ethernets:
        eth-int:
         dhcp4: no
         addresses: [192.168.210.43/24]
    #     gateway4: 192.168.210.43
         nameservers:
           addresses: [8.8.8.8,8.8.4.4]
        eth-ext:
          dhcp4: no
          addresses: [192.168.150.43/24]
          gateway4: 192.168.150.14
          nameservers:
            addresses: [8.8.8.8,8.8.8.4]

To check the file, run `sudo netplan try`. If there are no issues, run `sudo netplan apply`

### routing

For the RPI, we need to make sure that our network configuration passes packets between the OCU and Nano across the eth-internal and eth-external interfaces. 

Make your routing table resemble this:

    Kernel IP routing table
    Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
    default         ocu             0.0.0.0         UG    0      0        0 eth-ext
    default         ebm-rc-1-be501- 0.0.0.0         UG    600    0        0 wlan0
    10.131.0.0      0.0.0.0         255.255.0.0     U     600    0        0 wlan0
    link-local      0.0.0.0         255.255.0.0     U     1000   0        0 wlan0
    192.168.150.0   0.0.0.0         255.255.255.0   U     0      0        0 eth-ext
    192.168.210.0   0.0.0.0         255.255.255.0   U     0      0        0 eth-int

### 70-persistent-net.rules
Lastly, get your eth-int and eth-ext interfaces to start on boot by adding lines for them to `/etc/udev/rules.d/70-persistent-net.rules`: 

    SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="dc:a6:32:30:43:1c", NAME="eth-int"
    SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="00:0e:c6:51:f0:fe", NAME="eth-ext"

Again, you'll need to update the address to the appropriate MAC address for your device.

## Configuring the Nano's Network


### hosts file
In a process that should be familiar now, in your `/etc/hosts` file, add these lines:

    127.0.0.1 localhost
    127.0.1.1 Nano
    127.0.1.1 jetson

    192.168.210.43 pi rpi
    192.168.150.14 ocu katla

Again, use a different name alias for your OCU.

### interfaces file
This is for the `/etc/network/interfaces` file. 

    auto eth-int
    iface eth-int inet static
    	address 192.168.210.44
    	netmask 255.255.255.0
    	gateway 192.168.210.43

    #allow-hotplug eth-int

### routing
Currently, there is no extra routing being done on the Nano. If that changes (possibly to allow general internet traffic to pass to the OCU's wifi, which is currently not working), we'll add documentation here.

### 70-persistent-net.rules file
This line goes in your `/etc/udev/rules.d/70-persistent-net.rules` file to enable on-boot raising of the internal ethernet interface:

    SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="00:04:4b:8c:fa:39", NAME="eth-int"

Again, change your MAC address to the appropriate one for your device.
