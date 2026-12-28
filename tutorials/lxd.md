# LXD commands and tutorials

create an lxc image inside this folder, based on distrobuilder yaml file
to run inside the lxd daemon.

```Bash

sudo lxd-imagebuilder build-lxd ubuntu.yaml

```

the output is a lxd.tar.xz file and a rootfs.squashfs.

to import image just made and add alias to the image imported.

```Bash

lxc image import lxd.tar.xz rootfs.squashfs --alias ubuntu-resolute

```

list images.

```Bash

lxc image list

```

to stop the entire daemon.

```Bash

sudo snap stop lxd

```

to stop the entire daemon and prevent auto start on reboot.

```Bash

sudo snap stop --disable lxd

```

to start the entire daemon.

```Bash

sudo snap sart lxd

```

to start the entire daemon and regain auto start on reboot.

```Bash

sudo snap start --enable lxd

```

