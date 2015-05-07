GHCJS is compatible with GHC 7.10, and in some aspects it's already better than 7.8, but building is not as smooth yet.

# booting:

You need to tell `ghcjs-boot` to use the `ghc-7.10` branch

```
ghcjs-boot --dev --ghcjs-boot-dev-branch ghc-7.10
```

Use the `--clean` flag if you've booted with the wrong branch:

```
ghcjs-boot --clean --dev --ghcjs-boot-dev-branch ghc-7.10
```

# Workarounds for bugs in GHC 7.10.1

## Cabal single package database issue

You need to upgrade the `Cabal` library and `cabal-install` to at least 1.22.3.0 before booting. Use `cabal --version` to check if your `cabal-install` has been built with a new enough `Cabal` library, and `ghc-pkg list` to check that the `Cabal` library is registered.

If you get the following error, your `Cabal` library is too old:

```
ghc no longer supports single-file style package databases (dist/package.conf.inplace) use 'ghc-pkg init' to create the database with the correct format.
```

## User package database location

This is caused by a bug in the GHC API, so it cannot be fixed by upgrading libraries first. After running `ghcjs-boot`, in `~/.ghcjs/`, create the following symlink:

```
x86_64-linux-7.10.1 -> x86_64-linux-0.1.0-7.10.1
```