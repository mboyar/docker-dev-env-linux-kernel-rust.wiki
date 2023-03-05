### Add to Dockerfile
* `sudo apt install rsync`
* `wget https://buildroot.org/downloads/buildroot-2022.02.10.tar.gz`
* `tar zxf buildroot-2022.02.10.tar.gz`
* `make -j$(nproc)`
* `qemu-system-x86_64 -kernel buildroot-2022.02.10/output/images/bzImage -boot c -m 2049M -hda buildroot-2022.02.10/output/images/rootfs.ext4 -append "root=/dev/sda rw console=ttyS0,115200 acpi=off nokaslr" -serial stdio -display none`

### Starting something
* `docker run --rm -it  -v /media/mboyar/f268e765-a98d-4971-b365-baec1ff5cf02/docker-buildroot:/root/buildroot  mboyar/dev-env-linux-kernel-rust:latest`