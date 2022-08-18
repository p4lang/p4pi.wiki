# P4Pi Configuration

## Connecting to P4Pi

P4Pi will come up as a hotspot as soon as you turn it on, when using an unmodified image of P4Pi.

The wireless network name (SSID) is `p4pi`. 

The initial password is `raspberry` - **You should change the password to avoid security vulnerabilities** (details to be added)

It is possible to configure P4Pi using either ssh or its web interface.

## P4Pi Web Interface

To connect to P4Pi's web interface, use your browser to access the url `http://192.168.4.1`

The web interface allows to upload a P4 program, and to compile and run it. 

Control plane functions are intended to be added later, as well as configuration options.

## SSH

It is possible to connect to P4Pi using ssh and port 22.

The default user is `pi`. 

The initial password is `raspberry`. **You should change the password after the first login, using the `passwd` command.**

```console
ssh pi@192.168.4.1
```
## Examples
### T4P4S
P4Pi includes a number of P4 examples out-of-the-box stored in the `/root/t4p4s/examples` folder. You can run an existing P4 example program through ssh as follows:

```console
sudo -i
echo l2switch > /root/t4p4s-switch
systemctl restart t4p4s.service
```

Where `l2switch` is name of the P4 example. The T4P4S systemd service runs the `t4p4s-start` command. This command reads the name of the T4P4S example from `/root/t4p4s-switch`, then it would compile and run it.

### Bmv2
Please refer to [Running-P4-examples-on-P4Pi#bmv2](https://github.com/p4lang/p4pi/wiki/Running-P4-examples-on-P4Pi#bmv2).

## Custom P4 Program
### T4P4S 
To run a P4 program with T4P4S, you first need to add you P4 file in the `/root/t4p4s/examples` folder.

Then you need to add a line in the `/root/t4p4s/examples.cfg` configuration file.

```
l2switch    arch=dpdk hugepages=1024 model=v1model smem vethmode pieal piports
```

By default, all T4P4S example programs use the [EAL options](https://doc.dpdk.org/guides/linux_gsg/linux_eal_parameters.html) specified with `pieal` and `piports`. You can edit these options in `/root/t4p4s/opts_dpdk.cfg`.

### Bmv2
Please refer to [Creating a new Bmv2 project on P4Pi](https://github.com/p4lang/p4pi/wiki/Creating-a-new-Bmv2-project-on-P4Pi).

## Access Point

The access point configuration can be updated via ssh by editing `/etc/hostapd/hostapd.conf` and restarting the hostapd service.

```bash
systemctl restart hostapd.service
```

## Direct Ethernet connection

1. Connect your Raspberry Pi to a PC with Ethernet.
2. On Linux, select the "Shared to other computers" option

<p align="center">
  <img alt="Screenshot" width="512px" src="https://user-images.githubusercontent.com/9142901/137638280-5d8e89d5-a9ff-4cc5-bea0-b25702ebad38.png">
</p>

3. On your PC you can find the IP address associated to the Raspberry Pi using `arp-scan`

```console
sudo arp-scan -l -I <Ethernet interface>
```

4. You can connect to the Raspberry Pi ssh as follows:

```console
ssh pi@<IP address>
```

## DHCP

P4Pi runs a DHCP daemon (dnsmasq) to assign IP addresses to devices connected through WiFi.

By default, P4Pi has the following configuration stored in `/etc/dnsmasq.d/p4pi.conf`.

```
resolv-file=/etc/resolv.conf
interface=br0
dhcp-range=set:br0,192.168.4.2,192.168.4.20,255.255.255.0,24h
dhcp-lease-max=160
domain=p4pi
address=/gw.p4pi/192.168.4.1
server=1.1.1.1
```