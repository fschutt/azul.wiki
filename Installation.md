Before you get started with Azul, you will have to install it first:

## Installing a supported Rust compiler

Azul (version 0.1.0) is supported on the Rust 1.26 stable compiler.

### Windows

!!! warning
    If you get prompted to install the MSVC toolchain, please download both the
    Visual C++ tools (available from [here](https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2017))
    and install the Windows 8 or 10 SDK (which contains the actual linker) from
    the Visual Studio Tools installer.

!!! warning
    If you choose the MinGW / GNU toolchain on windows, 32-bit support is missing,
    due to problems with a C dependency. Because of this, we recommend you to use
    the MSVC toolchain on Windows.

```
DownloadFile https://win.rustup.rs/ -FileName rustup-init.exe
rustup-init -yv --default-toolchain stable --default-host x86_64-pc-windows-msvc
```

...or download the windows installer from here.

### Linux / Mac

```
curl https://sh.rustup.rs -sSf | sh
```

## Installing system dependencies (Linux only)

You currently need to install [cmake](https://cmake.org/download/) before you can use azul.
CMake is used during the build process to compile servo-freetype and
harfbuzz-sys.

For interfacing with the system clipboard, you also need `libxcb-xkb-dev`.
Since azul uses the system-native fonts by default, you'll also need
`libfontconfig1-dev` (which includes expat and freetype2).

Your users will need to install `libfontconfig` and
`libxcb-xkb1` installed (remember this for packaging rpm or deb packages).

```
sudo apt install cmake libxcb-xkb-dev libfontconfig1-dev
```

## Creating a new project

Once you have Rust and Cargo installed, create a new project in the
directory of your choice:

```bash
cargo new --bin my_first_azul_app
cd my_first_azul_app
cargo run
```

## Adding azul to your dependencies

Open the /my_first_azul_app/Cargo.toml file and paste the following
lines beneath the [dependencies] section:

```toml
[dependencies]
azul = { git = "https://github.com/maps4print/azul" }
```

**WARNING: ** Azul has not yet been released on crates.io, therefore,
there is no package available. This guide will be updated once the
first stable version releases. It is recommended to version-lock your
dependency with `{ git = "...", rev = "the_last_commit_hash" }`, so
that you know which commit you are using.

This will pull in the latest stable version of azul. Open the
`/my_first_azul_app/src/main.rs` file and edit it to look like this:

```rust
extern crate azul;

fn main() {
    println!("Hello world!");
}
```

Ensure that azul builds correctly by running cargo run again. Azul
does not require third-party dependencies (dynamic libraries), it
should build out-of-the-box. If that's the case, you are ready to
move on to the next page, starting to actually build your first GUI
app with azul. If not, please report this as a bug.