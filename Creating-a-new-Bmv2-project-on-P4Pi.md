# Creating a new Bmv2 project on P4Pi

P4Pi can use `p4c` as a P4 compiler and `simple_switch` to execute compiled binary program. There are many options to compile and run a new P4 project with [Bmv2](https://github.com/p4lang/behavioral-model). In this page, we only describe the easiest way to start a new P4 project. Note that Bmv2 has already been enabled in our provided image, which means that the Bmv2 commands (e.g. `p4c`, `simple_switch`, `simple_switch_CLI`) can be used directly in P4Pi.

## Step 1 - Create a new P4 program / Copy your existing P4 program to P4Pi
Using `scp` you can copy your P4 source files to the P4Pi platform or alternatively you can create new P4 files locally on the node. 

In the following example, we simply create a new P4 program with the name `basic.p4`. Note that first you should open an SSH connection to the P4Pi node and then you can use the following commands:
```
sudo su
touch basic.p4
```

## Step 2 - Develop your P4 program!
You can use any editor that you prefer to edit your P4 program in P4Pi, for instance:
```
vim basic.p4
```

## Step 3 - Compile your new program with `p4c`:
```
p4c --target bmv2 --arch v1model --std p4-16 basic.p4
``` 
After this step, you will see a generated binary program called `basic.json`

## Step 4 - Run your new program with `simple_switch` on specific network interface:
```
sudo simple_switch -i 0@eth0 basic.json &
```
In this case, we enabled the network interface `eth0` as the port 0 in the switch.

## Step 5 - Execute P4Runtime shell for your program
Similarly to other examples, you can use the same script to launch the P4 Runtime shell:
```
sudo simple_switch_CLI
```

# Manual execution of your program with verbose output
```
sudo simple_switch --log-console -i 0@eth0 basic.json &
```
# Debugging P4 switch program with gdb
```
sudo simple_switch --debugger -i 0@eth0 basic.json &
``` 
Please copy the newest version of [p4dbg.py](https://raw.githubusercontent.com/p4lang/behavioral-model/main/tools/p4dbg.py) to /usr/lib/python3/dist-packages/p4dbg.py

Start the debug mode:
```
bm_p4dbg
```


