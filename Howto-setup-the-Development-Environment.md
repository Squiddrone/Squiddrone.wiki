# GitPod

We recommend simply using GitPod. 

All dependencies and prerequisites are already installed inside the Docker container.
We also recommend installing the GitPod browser extension.

To launch Gitpod on the Dev branch, simply open this link: https://gitpod.io/#https://github.com/elheck/Squiddrone/tree/dev

## Use of private mailadress with GitPod

Look here: https://github.com/gitpod-io/gitpod/issues/387

# Linux

The easiest way to install the armgcc toolchain, is to copy *GCC_URL* from [.travis.yml](https://github.com/elheck/Squiddrone/blob/dev/.travis.yml) and export it on a shell.

```console
foo@bar:~$ export GCC_URL="https://developer.arm.com/-/media/Files/downloads/gnu-rm..."
```

Afterwards you can just use the shell script [install_arm_toolchain.sh](https://github.com/elheck/Squiddrone/blob/dev/install_arm_toolchain.sh).
The script downloads and extracts all relevant files to your *HOME* folder.

If done, you also have to export the toolchain into the system *PATH*.

```console
foo@bar:~$ export PATH=$HOME/arm-gcc-toolchain/bin:$PATH
```

Keep in mind: This is only active for one session. If you would like to add this at every system start, just at it to your e.g. ~/.profile.

```bash
if [ -d "$HOME/arm-gcc-toolchain/bin" ] ; then
    PATH="$HOME/arm-gcc-toolchain/bin:$PATH"
fi
```

Of course you can also download the toolchain you like from [ARM gcc](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads) extract it where you want and add it to the *PATH*.

Other Prerequisites:
-   CMake, v3.12.4
-   doxygen, v1.8.11 (only for code documentation)
-   lcov, v1.12 (only for code coverage)