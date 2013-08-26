### Upgrading build references to point to the latest version

If you want build a new VM to test the latest revisions of GHCJS instead of the ones pointed to by the submodules in `ghcjs-boot`, use this:

```
scripts/update_ghcjs.sh
vagrant up
```

### Upgrading GHCJS from a previous installation (non-prebuilt branch).

Assuming you've installed GHCJS using the [ghcjs-build](https://github.com/ghcjs/ghcjs-build) scripts you should do the following:

- Inside the VM: 
  1. Update and recompile ghcjs: `cd ~/ghcjs && git pull && cabal install --enable-executable-dynamic`. 
  2. Update and install the core libraries: `ghcjs-boot --init`
  3. Update shims: `cd ~/.ghcjs/GHCJS-VERSION/shims && git pull`
  4. Install more libraries if you need them: 
  ```
cd
rm -rf ghcjs-dom/dist ghcjs-jquery/dist
cabal install --ghcjs ./ghcjs-dom ./ghcjs-jquery
  ```

### Updating prebuilt version

_Make sure that you have the latest configuration by doing `git pull`_

Just run `vagrant provision` and it should fetch the latest build.
Please note that the provision script does not check your current build version and always downloads the archive with the binaries (~600mb)