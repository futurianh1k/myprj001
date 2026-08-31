# myprj001

x86_64(host) Linux PC에서 `aarch64` 및 `armv7` 타깃으로 크로스 컴파일할 수 있도록 최소 환경을 제공합니다.

## 1) 툴체인 설치

아래 스크립트로 필요한 컴파일러/라이브러리를 설치합니다.

```bash
bash scripts/install-cross-toolchains.sh
```

직접 설치하려면:

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential cmake pkg-config \
  gcc-aarch64-linux-gnu g++-aarch64-linux-gnu \
  gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf \
  libc6-dev-arm64-cross libc6-dev-armhf-cross
```

## 2) 설치 확인

```bash
aarch64-linux-gnu-gcc --version
arm-linux-gnueabihf-gcc --version
```

## 3) CMake 크로스 컴파일

### aarch64

```bash
cmake -S . -B build-aarch64 \
  -DCMAKE_TOOLCHAIN_FILE=/home/runner/work/myprj001/myprj001/toolchains/aarch64-linux-gnu.cmake
cmake --build build-aarch64
```

### armv7

```bash
cmake -S . -B build-armv7 \
  -DCMAKE_TOOLCHAIN_FILE=/home/runner/work/myprj001/myprj001/toolchains/armv7-linux-gnueabihf.cmake
cmake --build build-armv7
```
