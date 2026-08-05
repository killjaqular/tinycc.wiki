# Build Modes

`IAS` is an **opt-in** feature enabled during the build process of the final `tcc` binary.

## IAS=required

```bash
make IAS=required
```

The resulting `tcc` executable always uses its Internal Archive System when compiling given source code.

---

## IAS=optional

```bash
make IAS=optional
```

The resulting `tcc` executable only uses its Internal Archive System when compiling given source code when given the `-ias` flag when invoking `tcc` to compile source code.

By default, TinyCC searches the host filesystem.

However, when invoked with:

```bash
tcc -ias <...>
```

TinyCC instead loads its compiler resources from the embedded `IAS` archive within the `tcc` image on disk.

This mode allows a single binary to function both as a traditional installation and as a portable standalone compiler.

---

The remainder of TinyCC's compilation pipeline remains unchanged; only the source of these resources differs.
