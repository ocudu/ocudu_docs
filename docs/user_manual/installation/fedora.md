---
description: "Download, compile, and install OCUDU and support programs on Fedora 44."
sidebar_label: Fedora
sidebar_position: 5
---

# Installing OCUDU on Fedora 44

This page is the RPM-distribution companion to the [Installation](/user_manual/installation/) guide. It covers Fedora 44: repository setup, the compiler available in the distro, and the support programs commonly installed alongside OCUDU.

The Fedora 44 package steps were verified on 22 Oct 2026 in `registry.fedoraproject.org/fedora:44`, installing RPMs from the **fedora** (release) and **updates** repositories only (`fedora-cisco-openh264` disabled). GCC **16.2.1** (updates), CMake **4.3.0** (fedora), UHD **4.9.0.1** (fedora), DPDK **24.11.4** (fedora). `cmake --build --target gnb` produced `OCUDU 5G gNB version 26.10.0`.

Use a distro package when one exists. Build from source when it does not, or when you need a specific version:

| Component | Reference version | Fedora 44 package |
| --- | --- | --- |
| OCUDU | git + CMake | none — build from source |
| GCC | image toolchain | system **GCC 16.2.1** (updates) |
| UHD | 4.9.0.1 | **4.9.0.1** |
| DPDK | 25.11.2 | **24.11.4** (previous LTS) |
| ROHC | 2.3.1 (`8d00cde3`, untagged) | build from source |
| ZeroMQ | headers from distro or source | `zeromq-devel`, `cppzmq-devel` |

:::note
OCUDU runs on Linux. For production or other latency-sensitive deployments, consider using a host with realtime kernel support. See [Realtime kernel](#realtime-kernel) below.
:::

## Repository setup

Use Fedora release repositories only when following this guide.

```bash
sudo dnf --disablerepo=fedora-cisco-openh264 config-manager --save --set-disabled fedora-cisco-openh264
sudo dnf --refresh makecache
```

## Dependencies installation

Install the base build tools and required development packages after configuring the Fedora repositories used by this guide.

```bash
sudo dnf --disablerepo='*' --enablerepo=fedora --enablerepo=updates install -y \
  capnproto capnproto-devel cmake cppzmq-devel \
  elfutils-libelf-devel fftw-devel gcc gcc-c++ git \
  google-benchmark-devel gtest-devel libaio-devel libcap-devel \
  libconfig-devel libfdt-devel libsodium-devel lksctp-tools-devel \
  make mbedtls-devel meson ninja-build numactl-devel \
  pkgconf-pkg-config python3-pyelftools yaml-cpp-devel zeromq-devel \
  zlib-devel
```

These packages cover the default OCUDU build, optional GoogleTest builds, Eigen-based DOA features, FFTW, and ZeroMQ support from the Fedora repositories. UHD, DPDK, and ROHC are handled in dedicated sections below.

### Eigen (optional)

```bash
sudo dnf install -y eigen3-devel
```

## Compiler requirements

OCUDU requires **GCC 15.2.0 or later** or **Clang 14.0.0 or later**.

Fedora 44's system compiler is **GCC 16.2.1** (updates), which already meets the minimum requirement. No GCC toolset is required.

Verify:

```bash
gcc --version     # expect 16.2.1 on Fedora 44
g++ --version
cmake --version   # verified 4.3.0 from fedora
```

## Realtime kernel {#realtime-kernel}

Fedora's realtime kernel setup is optional. Use it when your deployment needs lower and more deterministic scheduling latency.

`kernel-rt` is not in Fedora 44's standard `fedora` or `updates` repositories. Do not enable third-party repositories just to obtain it when following this guide. Use Fedora's available tuning utilities where appropriate, and validate your deployment's kernel strategy separately.

## UHD (Split 8)

For Split 8 deployments that use UHD-based radios, prefer a distro package only when its version is acceptable. To match the same source version used elsewhere, build **UHD 4.9.0.1** from source.

### Package

Fedora 44 ships the target version directly:

```bash
sudo dnf install -y uhd uhd-devel
```

### Source (UHD 4.9.0.1) {#uhd-from-source}

Build from source only if you need to customize the install prefix or rebuild locally:

```bash
sudo dnf install -y \
  git cmake make gcc gcc-c++ boost-devel \
  python3-numpy python3-mako python3-requests \
  libusb1-devel libX11-devel libXext-devel \
  python3-pybind11 python3-setuptools \
  python3-devel pkgconf-pkg-config

UHD_VERSION=4.9.0.1
cd /tmp
git clone --branch "v${UHD_VERSION}" --depth 1 https://github.com/EttusResearch/uhd.git
cd uhd/host
cmake -B build -S . -DCMAKE_INSTALL_PREFIX=/opt/uhd/${UHD_VERSION} -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build -j "$(nproc)"
sudo cmake --install build
export UHD_DIR=/opt/uhd/${UHD_VERSION}
```

## DPDK (Split 7.2 / Open Fronthaul)

Skip for Split 8-only builds that do not use DPDK.

### Package

Install DPDK from Fedora packages when the distro version is sufficient. To align with the documented source-build guidance, build **DPDK 25.11.2** from source when you need that exact version.

```bash
sudo dnf --disablerepo='*' --enablerepo=fedora --enablerepo=updates install -y \
  dpdk dpdk-devel numactl-devel libfdt-devel \
  pciutils libatomic iproute libibverbs meson ninja-build \
  python3-pyelftools rdma-core-devel
```

`libfdt-devel` 1.8.1, `meson` 1.11.2, and `python3-pyelftools` 0.33 come from updates. Do not set `DPDK_DIR`.

### Source (DPDK 25.11.2) {#dpdk-from-source}

Installs to `/opt/dpdk/25.11.2`. Set `DPDK_DIR` afterwards so CMake finds this prefix instead of a system package.

```bash
sudo dnf install -y \
  curl ca-certificates xz tar gzip ninja-build make gcc gcc-c++ \
  pkgconf-pkg-config numactl-devel libfdt-devel pciutils \
  python3-pyelftools meson libatomic iproute

DPDK_VERSION=25.11.2
cd /tmp
curl -L "https://fast.dpdk.org/rel/dpdk-${DPDK_VERSION}.tar.xz" | tar xJf -
cd dpdk*"${DPDK_VERSION}"
meson setup build --prefix /opt/dpdk/${DPDK_VERSION} \
  -Dcpu_instruction_set=native
meson compile -j "$(nproc)" -C build
sudo meson install -C build
export DPDK_DIR=/opt/dpdk/${DPDK_VERSION}
```

## ROHC (source only) {#rohc-source-only}

ROHC 2.3.1 is not packaged on Fedora 44. Do **not** install the unrelated `rhc` Red Hat connector package. OCUDU's CMake module checks pkg-config for `rohc>=2.3.1`. Release **2.3.1 is not tagged**; clone the ROHC git repository and check out commit `8d00cde3bc79740f15ed1062269ae046c8558702` (`configure.ac` reports 2.3.1). Libraries typically install into `/opt/rohc/lib` (not `lib64`).

If your deployment needs ROHC, build it from source:

For additional build instructions, refer to the [ROHC install instructions](https://github.com/didier-barvaux/rohc/blob/master/INSTALL.md).

```bash
sudo dnf install -y \
  git ca-certificates gcc gcc-c++ make which \
  autoconf automake libtool libpcap-devel libcmocka-devel \
  tar gzip diffutils

ROHC_GIT_REF=8d00cde3bc79740f15ed1062269ae046c8558702
cd /tmp
git clone https://github.com/didier-barvaux/rohc.git
cd rohc
git checkout "$ROHC_GIT_REF"
./autogen.sh
./configure --prefix=/opt/rohc
make all -j"$(nproc)"
sudo make install
sudo ldconfig
export ROHC_DIR=/opt/rohc
```

## Linker configuration for `/opt` prefixes

If you installed UHD, DPDK, or ROHC under `/opt`, register the libraries with `ldconfig`. File capabilities on `gnb` / `odu` strip `LD_LIBRARY_PATH` at runtime.

```bash
sudo tee /etc/ld.so.conf.d/ocudu.conf << EOF
/opt/rohc/lib
/opt/rohc/lib64
/opt/uhd/4.9.0.1/lib
/opt/uhd/4.9.0.1/lib64
/opt/dpdk/25.11.2/lib
/opt/dpdk/25.11.2/lib64
EOF
sudo ldconfig
```

:::note
Omit entries not created via source installation
:::

## Build OCUDU

After installing the required dependencies on this page, continue with the shared [Installation](/user_manual/installation/#clone-the-repository) guide for:

- cloning the OCUDU repository
- configuring vanilla, Split 7.2-only, Split 8-only, ZeroMQ-enabled, and UHD+DPDK builds
- setting `ROHC_DIR`, `UHD_DIR`, and `DPDK_DIR` for non-standard prefixes
- compiling, testing, and installing OCUDU

See [Running OCUDU](/user_manual/running/) for configuration and next steps.