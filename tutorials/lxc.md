# using lxc

use distrobuilder to make the lxc containers:

```bash

distrobuilder build-lxc <file>.yaml

```
this creates a rootfs and a meta tar.xz file


to to create a container from it:

```bash

lxc-create -n <name> -t local -- --metadata meta.tar.xz --fstree rootfs.tar.xz

```

and then to start and stop:

```bash

lxc-start <name>
lxc-stop <name>

```