### Add to Dockerfile
* `wget https://buildroot.org/downloads/buildroot-2022.02.10.tar.gz`
* `tar zxf buildroot-2022.02.10.tar.gz`
* `sudo apt install rsync`12

### Starting something
* `docker run --rm -it  -v /media/mboyar/f268e765-a98d-4971-b365-baec1ff5cf02/docker-buildroot:/root/buildroot  mboyar/dev-env-linux-kernel-rust:latest`