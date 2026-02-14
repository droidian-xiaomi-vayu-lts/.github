# Introduction
This organization contains all the repositories used to build the Unofficial Droidian port for Xiaomi Poco X3 Pro LTS.

The port is based on the [chaldea-l4v3nx vayu kernel](https://github.com/l4v3nx/android_kernel_xiaomi_vayu)

Before porting the kernel to Droidian. it was upstreamed to OpenELA 4.14.355, and the cgroup2 controllers required by docker were backported, resulting on this [final kernel base](https://github.com/berbascum/linux-android-xiaomi-vayu-l4v3nx/tree/berbascum-lts-cgroup2) for Droidian.

The Droidian ported kernel repositories are the [kernel source](https://github.com/droidian-xiaomi-vayu-lts/linux-android-xiaomi-vayu-l4v3nx) and the [device's kernel packaging templates](https://github.com/droidian-xiaomi-vayu-lts/droidian-vayu-kernel-packaging-templates)

# Releases
Check for the latest Stable release (currently 101) on [this link](https://github.com/droidian-xiaomi-vayu-lts/droidian-images/releases)

Follow the instructions in the release description.
