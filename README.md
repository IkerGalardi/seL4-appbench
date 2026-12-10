# seL4-appbench

A collection of network related systems to benchmark [seL4](https://github.com/SEL4/sel4),
[microkit](https://github.com/seL4/microkit) and [sDDF](https://github.com/au-ts/sddf). This
repository provides only echo-server and web-server implementations for now. More subsystems are
also planned but not yet implemented.

## Building

For now the project is thought to be run in a raspberry pi with 2GB of spare ram for the virtual
machine. Other systems could be build but are not tested.

To build any of these systems, the script `setup-linux-aarch64` to download the microkit
framework needs to be executed first:

```bash
    sh scripts/setup-linux-aarch64.sh
```

Then, essential utilities like wget and compilers need to be downloaded. On debian-based systems the
next command can be used:

```bash
    apt update
    apt install -y build-essential wget binutils-aarch64-linux-gnu gcc-aarch64-linux-gnu git \
                   python3 python3-pip qemu-system-arm
```

After that, the sdfgen framework needs to be installed through the next command:

```bash
    pip3 install sdfgen --break-system-packages
```

Once the dependencies are installed, running `make webserver.img` or `make echoserver.img` creates
the system images that can be later ran with `make qemu-webserver` or `make qemu-echoserver`.

## Running

The benchmarks can be run either with Linux's tap networking system or using qemu's internal
networking subsystem. Setting `CONFIG_USE_TAP_NETWORK` to false is the simplest way to launch the
benchmarks, but yields the worst performance. Simply execute the next command:

```bash
make qemu-{webserver,echoserver} CONFIG_USE_TAP_NETWORK=false
```

If `CONFIG_USE_TAP_NETWORK` is set to `true`, which is by default,  qemu expects `tap0` to exist and
connected to a network through a bridge. A simple tap taking over the network card can be setup like
so:

```bash
    # Create the tap interface
    tunctl -t tap0 -u $(whoami)
    
    # Connect the tap to the network card.
    brctl add br0
    brctl addif br0 eth0
    brctl addif br0 tap0
    ifconfig eth0 up
    ifconfig tap0 up
    ifconfig br0 up
```

After the setup, simply execute:

```bash
    make qemu-{webserver,echoserver} 
```
