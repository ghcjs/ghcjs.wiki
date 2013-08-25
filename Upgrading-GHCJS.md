Upgrading GHCJS from a previous installation.

Assuming you've installed GHCJS using the [ghcjs-build](https://github.com/ghcjs/ghcjs-build) scripts you should do the following:

- Outside the VM: Run the `update_ghcjs.sh` script; this will pull the latest ghcjs version
- Inside the VM: 
  1. Recompile ghcjs: `cd ~/ghcjs && cabal install --enable-executable-dynamic`. 
  2. Reboot ghcjs: `cd ~/ghcjs-boot && ghcjs-boot --reboot`, where `~/ghcjs-boot` is the directory with (patched) GHC sources
  3. Reinstall core libraries: 
  ```
cd
cabal install --ghcjs ./ghcjs-boot/libraries/bytestring \
                      ./ghcjs-boot/libraries/unix \
                      ./ghcjs-boot/libraries/directory \
                      ./ghcjs-boot/libraries/process \
                      ./ghcjs-prim \
                      ./ghcjs-base \
                      ./ghcjs-dom \
                      ./ghcjs-jquery
  ```