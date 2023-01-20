# How to use this image
1. Open Docker Desktop, search `dev-env-linux-kernel-rust` and click the **Pull** button.
![](https://github.com/mboyar/docker-dev-env-linux-kernel-rust/blob/main/wiki/Screenshot%20from%202023-01-20%2022-46-25.png)

1. Open VS Code, click the Docker extension (publisher Microsoft) menu, and run the image `dev-env-linux-kernel-rust`.
![](https://github.com/mboyar/docker-dev-env-linux-kernel-rust/blob/main/wiki/Screenshot%20from%202023-01-20%2023-03-53.png)

1. In the Docker extension menu, attach the container to VS Code. A new VS Code window will be opened within the container environment.
![](https://github.com/mboyar/docker-dev-env-linux-kernel-rust/blob/main/wiki/Screenshot%20from%202023-01-20%2023-05-27.png)

1. The example `~/linux-6.1.4/samples/rust/rust_minimal.rs` in the container filesystem can be modified and then built with `~/make-x86_64.sh build`, and run qemu to load kernel with `~/make-x86_64.sh run`. 
![](https://github.com/mboyar/docker-dev-env-linux-kernel-rust/blob/main/wiki/Screenshot%20from%202023-01-20%2023-10-17.png)