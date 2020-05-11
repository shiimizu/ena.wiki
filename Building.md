# Building Ena

* [`openssl`](https://github.com/openssl/openssl) is required since the [`mysql_async`](https://github.com/blackbeam/mysql_async) crate depends on it.

---

Install [Rust](https://www.rust-lang.org/tools/install) if you haven't already. Then run  
```console
git clone https://github.com/shiimizu/ena.git
cd ena
```

After building, executables are found in the `target` directory.
If you have any problems, you can try [`cargo-cross`](https://github.com/rust-embedded/cross)



<!--

### Building for your host machine
It's as simple as
```console
cargo build --release -j 4 
```


### Cross compiling for other targets
-->

### Windows
Have `openssl` installed. I suggest [`OpenSSL-Win64`](https://slproweb.com/products/Win32OpenSSL.html). Afterwards, add the `bin` folder to your `PATH` environment .  
Or you can try [`vcpkg`](https://github.com/microsoft/vcpkg) with `vcpkg install openssl:x64-windows`  
After that, you can build:  
```console
cargo build --release --target x86_64-pc-windows-msvc
```
or with GNU:
```console
cargo build --release --target x86_64-pc-windows-gnu
```
### Linux/Unix
```console
cargo build --release --target x86_64-unknown-linux-gnu
```

### musl
Get [`openssl`](https://github.com/openssl/openssl/releases) and build it against musl
```console
export PKG_CONFIG_ALLOW_CROSS=1
export OPENSSL_DIR=/usr/local/ssl
export CC=musl-gcc
./configure --prefix=$OPENSSL_DIR linux-x86_64 no-shared no-async no-engine -DOPENSSL_NO_SECURE_MEMORY
make -j4; sudo make install -j4
```

Now you can run
```console
cargo build —-release --target x86_64-unknown-linux-musl
```
Otherwise, the easiest way to do this is to use a docker image such as [muslrust](https://github.com/clux/muslrust).  
It has all the dependencies pre-installed like `openssl` and `pq`.  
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