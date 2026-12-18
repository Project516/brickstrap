brickstrap
==========

Brickstrap is a tool for turning [Docker] images into bootable image files for
embedded systems.


About
-----

The name "brickstrap" comes from the fact that it was developed to bootstrap
the [LEGO MINDSTORMS EV3 Intelligent Brick][mindstorms] as part of the [ev3dev]
project. Nevertheless, it works well for other embedded systems too. We have
Raspberry Pi and BeagleBone configurations as well.


Installation
------------

Since `brickstrap` is essentially just a bash script, you can run directly from
the source code.

    git clone https://github.com/ev3dev/brickstrap
    brickstrap/src/brickstrap.sh create-tar my-docker-image my.tar
    
There is also a Debian package available for Ubuntu in the ev3dev tools package
repository.

    sudo add-apt-repository ppa:ev3dev/tools
    sudo apt update
    sudo apt install brickstrap

If you just want to run from git, make sure you have these packages installed.
They will be installed automatically if you use the `brickstrap` package, so you
can skip this if that is the case. You only need `qemu-user-static` if the
Docker image is for a foreign architecture.

    sudo apt-get install docker-ce qemu-user-static

`create-image` builds the disk image inside a `debian:trixie-slim` container,
so it needs no root access and no extra tools on the host.


Usage
-----

See the [man page] or if you installed the Debian package, run `man brickstrap`.

[Docker]: https://www.docker.com
[ev3dev]: http://www.ev3dev.org
[mindstorms]: http://mindstorms.lego.com
[man page]: https://github.com/ev3dev/brickstrap/blob/master/docs/brickstrap.md
