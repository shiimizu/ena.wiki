# Building Ena
Download and install [Rust](https://www.rust-lang.org/tools/install) if you haven't already.  
Before building, clone the repo
```console
$ git clone https://github.com/shiimizu/ena.git
$ cd ena
```

After building, executables are found in the `target` directory.  
If you have any problems you can try [`cargo-cross`](https://github.com/rust-embedded/cross)

### Building for your host machine
It's as simple as
```console
$ cargo build --release -j 4 
```

### Cross compiling for other targets

#### Windows
```console
$ cargo build --release --target x86_64-pc-windows-msvc
```
or
```console
$ cargo build --release --target x86_64-pc-windows-gnu
```
#### Unix/Linux
```console
$ cargo build --release --target x86_64-unknown-linux-gnu
```

#### musl
Originally you could just do this
```console
$ cargo build —-release --target x86_64-unknown-linux-musl
```
But recently I had to use [muslrust](https://github.com/clux/muslrust) which is docker image that has all the dependencies pre-installed such as `openssl` and `pq`.  
Taken from the docs:  

Bash/ZSH:
```bash
musl-build() {
  docker run \
    -v cargo-cache:/root/.cargo/registry \
    -v "$PWD:/volume" \
    --rm -it clux/muslrust cargo build --release --target x86_64-unknown-linux-musl
}
```

Powershell:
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