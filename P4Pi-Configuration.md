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

P4Pi includes a number of P4 examples out-of-the-box stored in the `/root/t4p4s/examples` folder. You can run an existing P4 example program through ssh as follows:

```console
sudo -i
echo l2switch > /root/t4p4s-switch
systemctl restart t4p4s.service
```

Where `l2switch` is name of the P4 example. The T4P4S systemd service runs the `t4p4s-start` command. This command reads the name of the T4P4S example from `/root/t4p4s-switch`, then it would compile and run it.

### Custom P4 Program

To run a P4 program with T4P4S, you first need to add you P4 file in the `/root/t4p4s/examples` folder.

Then you need to add a line in the `/root/t4p4s/examples.cfg` configuration file.

```
l2switch                            arch=dpdk hugepages=1024 model=v1model smem vethmode pieal piports
```

By default, all T4P4S example programs use the [EAL options](https://doc.dpdk.org/guides/linux_gsg/linux_eal_parameters.html) specified with `pieal` and `piports`. You can edit these options in `/root/t4p4s/opts_dpdk.cfg`.