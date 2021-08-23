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

Where `l2switch` is name of the P4 example. The T4P4S systemd service would read the name of the example from `/root/t4p4s-switch`, then it would compile and run it.
 