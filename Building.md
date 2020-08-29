# Building Ena

Install [Rust](https://www.rust-lang.org/tools/install) if you haven't already. Then run  
```console
git clone https://github.com/shiimizu/ena.git
cd ena
```

After building, executables are found in the `target` directory.  

### Building for your host machine
It's as simple as
```console
cargo build -jN --release
```
> Where `N` is the number of CPU cores you have

### Cross compiling for other targets

Check the [tier targets](https://rust-lang.github.io/rustup-components-history/) and [platform support](https://doc.rust-lang.org/nightly/rustc/platform-support.html) to find out which you want to build for.
The most common `target`<small>s</small> are
* `x86_64-pc-windows-msvc`
* `x86_64-pc-windows-gnu`
* `x86_64-apple-darwin`
* `x86_64-unknown-linux-gnu`
* `x86_64-unknown-linux-musl`

Then run
```console
cargo build -jN --release --target <target>
```
> Where `N` is the number of CPU cores you have

If you have any problems, you can try [`cargo-cross`](https://github.com/rust-embedded/cross)

### Windows
You may need a C compiler. In which case, grab one [here](http://winlibs.com/) and add the `bin` directory to your `PATH` environment.

### musl
> musl is an implementation of the C standard library built on top of the Linux system call API, including interfaces defined in the base language standard, POSIX, and widely agreed-upon extensions. **musl** is lightweight, fast, simple, free, and strives to be correct in the sense of standards-conformance and safety.

Grab a [`musl`](https://musl.cc) <small><sup>[🐋](https://hub.docker.com/r/muslcc/x86_64)</sup></small> toolchain for your host platform.  
1. Choose the `-cross` variant when you're on GNU/Linux and want to cross compile to another platform using the `musl` toolchain.
    * e.g. If I'm on GNU/Linux, I'd choose [`x86_64-linux-musl-cross`](https://musl.cc/x86_64-linux-musl-cross.tgz) becuse my architecture is `x86_64` and I want to compile for `linux`  
1. Choose the `-native` variant when your (host) platform wants compile using the `musl` toolchain.
    * e.g. If I'm on windows and want to use `musl` instead of `glibc`, I'd choose [`x86_64-w64-mingw32-native`](https://musl.cc/x86_64-w64-mingw32-native.zip)  

<!-- 
Possible useful blogpost  
https://ariya.io/2020/06/cross-compiling-with-musl-toolchains
-->


Then you can run
```bash
# Bash/ZSH
$ CC=/path/to/x86_64-linux-musl-cc cargo build -jN —-release --target x86_64-unknown-linux-musl

# Fish
$ env CC=/path/to/x86_64-linux-musl-cc cargo build -jN —-release --target x86_64-unknown-linux-musl
```
> Where `N` is the number of CPU cores you have

<br>  

The other way is to use a docker image such as [`muslrust`](https://github.com/clux/muslrust).  
Create a function for your shell:

#### Bash/ZSH
```bash
musl-build() {
  docker run \
    -v cargo-cache:/root/.cargo/registry \
    -v "$PWD:/volume" \
    --rm -it clux/muslrust cargo build --release --target x86_64-unknown-linux-musl
}
```

#### Powershell
```powershell 
function musl-build { `
  docker run -v "cargo-cache:/root/.cargo/registry" -v `
    "$PWD\:/volume" `
    --rm -it clux/muslrust `
    cargo build —-release --target x86_64-unknown-linux-musl `
}
```
Then in your project
```console
$ musl-build
```