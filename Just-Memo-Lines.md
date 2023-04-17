### Add to Dockerfile
* `sudo apt install rsync`
* `wget https://buildroot.org/downloads/buildroot-2022.02.10.tar.gz`
* `tar zxf buildroot-2022.02.10.tar.gz`
* `make -j$(nproc)`
* `qemu-system-x86_64 -kernel buildroot-2022.02.10/output/images/bzImage -boot c -m 2049M -hda buildroot-2022.02.10/output/images/rootfs.ext4 -append "root=/dev/sda rw console=ttyS0,115200 acpi=off nokaslr" -serial stdio -display none`

### Starting something
* `docker run --rm -it  -v /media/mboyar/f268e765-a98d-4971-b365-baec1ff5cf02/docker-buildroot:/root/buildroot  mboyar/dev-env-linux-kernel-rust:latest`

### Training Content
1. How to use this image daily
1. Intro to docker (docker engine vs docker desktop, existing dockerfile, Usage in VSCode)
1. Intro to buildroot config
1. Intro to Linux Kernel config
1. Intro to qemu emulator usage
1. Intro to Rust learning
1. How to modify this job: either forking github or using as base docker image
1. Bonus sec: ext4 loop mounting and updating an image
1. Bonus sec: Why are not we building kernel in buildroot?
1. Bonus sec: Why are not we building buildroot with clang?
1. Bonus sec: Using docker volumes as big compiling disk target
1. Future lesson: riscv cross platform
1. Future lesson: deep dive to device drivers in rust

### Loop Device Usage
#### Mounting
```
DEV_LOOP=$(losetup -f)
losetup $DEV_LOOP /tmp/rootfs.ext2
mount $DEV_LOOP /mnt
```
#### Umounting
```
umount /mnt
losetup -d $DEV_LOOP
```