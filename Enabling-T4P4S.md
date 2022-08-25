# Enabling T4P4S backend

If you use the web interface to launch your P4 program, you only needs to select T4P4S as target. All these steps can be skipped in this case.

If you use P4Pi from a terminal (either ssh or web terminal), you can switch from Bmv2 to T4P4S with the following commands:

```console
systemctl stop bmv2.service
systemctl disable bmv2.service
systemctl enable t4p4s.service
```

These commands first stop Bmv2, then disable the related service to prevent any conflicts with T4P4S. Finally, the T4P4S service is enabled.

After that, you can run examples with T4P4S via the t4p4s.service.
For example, l2switch example program (in folder "/root/t4p4s/examples/p4edge/l2switch") can be launched with two commands:
```console
echo "l2switch" > /root/t4p4s-switch
systemctl restart t4p4s.service
```
Note that the name of the P4 project to be compiled should be placed in /root/t4p4s-switch file (the same file works for both t4p4s and bmv2 backends).

You can stop the P4 program with stopping the T4P4S service:
```console
systemctl stop t4p4s.service
```

## Additional tools

P4Runtime API is available on port 50051. P4Pi comes with a preinstalled P4Runtime Shell (p4rtshell). To make its usage easier, we also created a helper script that fills the parameters and connect to the switch (running l2switch program in the example):
```console
t4p4s-p4rtshell l2switch
```
This command will hand p4info and json files of the P4 project given as a cmdline argument (l2switch in this case).

## Customizing the parameters of T4P4S

The service runs '/usr/bin/t4p4s-start' scripts. If you need different networking settings, you can easily modify this script.