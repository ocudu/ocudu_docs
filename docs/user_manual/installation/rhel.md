---
description: "Download, compile, and install OCUDU and support programs on Red Hat Enterprise Linux 10.2."
sidebar_label: Red Hat Enterprise Linux
sidebar_position: 4
---

# Installing OCUDU on Red Hat Enterprise Linux 10.2

This page is the RPM-distribution companion to the [Installation](/user_manual/installation/) guide. It covers Red Hat Enterprise Linux 10.2: repository setup, the compiler that meets OCUDU's GCC 15.2 requirement, and the support programs commonly installed alongside OCUDU.

The RHEL 10.2 steps were verified on 22 Oct 2026 (GCC Toolset 15.2.1, EPEL UHD 4.9.0.0, AppStream DPDK 25.11). `cmake --build --target gnb` produced `OCUDU 5G gNB version 26.10.0`. These instructions can also be adapted for RHEL-adjacent distributions like Rocky and other similar distributions.

Use a distro package when one exists. Build from source when it does not, or when you need a specific version:

| Component | Reference version | RHEL 10.2 package |
| --- | --- | --- |
| OCUDU | git + CMake | none — build from source |
| GCC | image toolchain | system GCC 14.3; use **GCC Toolset 15** (15.2.1) |
| UHD | 4.9.0.1 | EPEL **4.9.0.0** |
| DPDK | 25.11.2 | AppStream **25.11** |
| ROHC | 2.3.1 (`8d00cde3`, untagged) | build from source |
| ZeroMQ | headers from distro or source | EPEL `zeromq-devel`, `cppzmq-devel` |

:::note
OCUDU runs on Linux. For production or other latency-sensitive deployments, consider using a host with realtime kernel support. See [Realtime kernel](#realtime-kernel) below.
:::

## Repository setup

Skip `subscription-manager register` if `sudo subscription-manager status` already shows Registered. Then enable CodeReady Linux Builder (CRB) and EPEL 10.

Verified repository map on RHEL 10.2:

- **AppStream:** `lksctp-tools-devel`, `dpdk` / `dpdk-devel` 25.11, `cmake` 3.31.8
- **CRB:** `libfdt-devel`, `meson`, `ninja-build`, `python3-pyelftools`, `eigen3-devel` 3.4.0, `capnproto` / `capnproto-devel` 1.3.0
- **EPEL 10:** `yaml-cpp-devel`, `mbedtls-devel`, `gtest-devel`, `zeromq-devel`, `cppzmq-devel`, `uhd` / `uhd-devel` 4.9.0.0, `ccache`

```bash
sudo subscription-manager register --auto-attach   # only if not already Registered
sudo dnf install -y dnf-plugins-core
sudo subscription-manager repos --enable \
  "codeready-builder-for-rhel-10-$(uname -m)-rpms"
sudo dnf install -y \
  https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm
```

`sudo dnf -y update` is optional if the host is already current.

## Dependencies installation

Install the base build tools and required development packages after enabling the needed RHEL repositories.

```bash
sudo dnf install -y \
  capnproto capnproto-devel cmake cppzmq-devel \
  elfutils-libelf-devel fftw-devel gcc gcc-c++ git \
  google-benchmark-devel gtest-devel libaio-devel libcap-devel \
  libconfig-devel libfdt-devel libsodium-devel lksctp-tools-devel \
  make mbedtls-devel meson ninja-build numactl-devel \
  pkgconf-pkg-config python3-pyelftools yaml-cpp-devel zeromq-devel \
  zlib-devel
```

These packages cover the default OCUDU build, optional GoogleTest builds, Eigen-based DOA features, FFTW, and ZeroMQ support from the RHEL repositories. UHD, DPDK, and ROHC are handled in dedicated sections below.

### Eigen (optional)

```bash
sudo dnf install -y eigen3-devel
```

## Compiler requirements

OCUDU requires **GCC 15.2.0 or later** or **Clang 14.0.0 or later**.

RHEL 10.2's system compiler is **GCC 14.3**, which does not meet the minimum requirement. Install GCC Toolset 15 (verified: **GCC 15.2.1**) and enable it in every shell that runs `cmake`, `meson`, or `make` for OCUDU or the support programs.

RHEL 10 does **not** ship the older Software Collections script `source /opt/rh/gcc-toolset-15/enable` (that path does not exist). Use `/usr/lib/gcc-toolset/15-env.source` or the `gcc-toolset-15-env` wrapper:

```bash
sudo dnf install -y gcc-toolset-15 gcc-toolset-15-gcc gcc-toolset-15-gcc-c++

# interactive shell
source /usr/lib/gcc-toolset/15-env.source

# or one-shot command wrappers
gcc-toolset-15-env gcc --version
gcc-toolset-15-env cmake ../
```

Verify:

```bash
gcc --version     # expect 15.2.1 after sourcing the env file
g++ --version
cmake --version   # verified 3.31.8 from AppStream
```

## Realtime kernel {#realtime-kernel}

RHEL's realtime kernel setup is optional. Use it when your deployment needs lower and more deterministic scheduling latency.

RHEL 10.2 provides a supported RT kernel via Red Hat repositories. On entitled systems, install it from the appropriate RHEL repo set for your subscription:

```bash
sudo dnf search kernel-rt
sudo dnf install -y kernel-rt kernel-rt-core kernel-rt-modules
```

## UHD (Split 8)

For Split 8 deployments that use UHD-based radios, prefer a distro package only when its version is acceptable. To match the same source version used elsewhere, build **UHD 4.9.0.1** from source.

### Package

Required only for Split 8 with Ettus/NI USRP hardware. OCUDU's documented minimum is UHD 4.6.0.0.

Use the distro package when UHD 4.9.0.0 is acceptable:

```bash
sudo dnf install -y uhd uhd-devel
```

### Source (UHD 4.9.0.1) {#uhd-from-source}

Build from source when you need 4.9.0.1 specifically:

```bash
sudo dnf install -y \
  git cmake make gcc gcc-c++ boost-devel \
  python3-numpy python3-mako python3-requests \
  libusb1-devel libX11-devel libXext-devel \
  python3-pybind11 python3-setuptools \
  python3-devel pkgconf-pkg-config

source /usr/lib/gcc-toolset/15-env.source

UHD_VERSION=4.9.0.1
cd /tmp
git clone --branch "v${UHD_VERSION}" --depth 1 https://github.com/EttusResearch/uhd.git
cd uhd/host
cmake -B build -S . -DCMAKE_INSTALL_PREFIX=/opt/uhd/${UHD_VERSION}
cmake --build build -j "$(nproc)"
sudo cmake --install build
export UHD_DIR=/opt/uhd/${UHD_VERSION}
```

## DPDK (Split 7.2 / Open Fronthaul)

Skip for Split 8-only builds that do not use DPDK.

### Package

Install DPDK from RHEL packages when the distro version is sufficient. To align with the documented source-build guidance, build **DPDK 25.11.2** from source when you need that exact version.

```bash
sudo dnf install -y \
  dpdk dpdk-devel numactl-devel libfdt-devel \
  pciutils libatomic iproute libibverbs \
  meson ninja-build python3-pyelftools rdma-core-devel
```

Do not set `DPDK_DIR` when using the distro package.

### Source (DPDK 25.11.2) {#dpdk-from-source}

Installs to `/opt/dpdk/25.11.2`. Set `DPDK_DIR` afterwards so CMake finds this prefix instead of a system package.

```bash
sudo dnf install -y \
  curl ca-certificates xz tar gzip ninja-build make gcc gcc-c++ \
  pkgconf-pkg-config numactl-devel libfdt-devel pciutils \
  python3-pyelftools meson libatomic iproute

source /usr/lib/gcc-toolset/15-env.source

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

ROHC 2.3.1 is not packaged on RHEL 10.2. Do **not** install the unrelated `rhc` Red Hat connector package. OCUDU's CMake module checks pkg-config for `rohc>=2.3.1`. Release **2.3.1 is not tagged**; clone the ROHC git repository and check out commit `8d00cde3bc79740f15ed1062269ae046c8558702` (`configure.ac` reports 2.3.1). Libraries typically install into `/opt/rohc/lib` (not `lib64`).

If your deployment needs ROHC, build it from source:

For additional build instructions, refer to the [ROHC install instructions](https://github.com/didier-barvaux/rohc/blob/master/INSTALL.md).

```bash
sudo dnf install -y \
  git ca-certificates gcc gcc-c++ make which \
  autoconf automake libtool libpcap-devel libcmocka-devel \
  tar gzip diffutils

# RHEL 10.2 already ships unversioned /usr/bin/aclocal and /usr/bin/automake.
# Keep this fallback for images that only ship aclocal-1.16 / automake-1.16:
for tool in aclocal automake; do
  if ! command -v "$tool" >/dev/null 2>&1; then
    ver=$(compgen -G "/usr/bin/${tool}-*" | head -1)
    [ -n "$ver" ] && sudo ln -sf "$ver" /usr/bin/"$tool"
  fi
done

source /usr/lib/gcc-toolset/15-env.source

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