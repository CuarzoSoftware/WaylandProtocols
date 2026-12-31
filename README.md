# Protocols

<p align="left">
  <a href="https://github.com/CuarzoSoftware/WaylandProtocols/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/license-LGPLv2.1-blue.svg" alt="Protocols is released under the LGPLv2.1 license." />
  </a>
  <a href="https://github.com/CuarzoSoftware/WaylandProtocols">
    <img src="https://img.shields.io/badge/version-0.1.0-brightgreen" alt="Current Protocols version." />
  </a>
</p>

> This project is part of the [Cuarzo Framework](https://cuarzosoftware.github.io/CuarzoSoftware/). Follow the instructions there to build and install it.

The Wayland protocols used by the Cuarzo projects, as XML files in [protocols](protocols): the ones of
Louvre (`lvr-*`), and copies of the standard ones, so that they all use the same version.

Louvre, Marco, Portal, QtCuarzo and Crystals' screen recorder make their code of them with
wayland-scanner while they're built, so after changing one it's enough to build again:

```meson
protocols_dir = dependency('cz-protocols', fallback : ['cz-protocols', 'cz_protocols_dep']).get_variable('pkgdatadir')
xml = protocols_dir / 'xdg-shell.xml'
```

In Louvre and Marco, the list of the ones they use is in `src/CZ/Louvre/Protocols/meson.build` and
`src/CZ/Marco/Protocols/meson.build`.

## Changed ones

These aren't like the standard ones. **Keep the changes when updating them:**

- `wlr-foreign-toplevel-management-unstable-v1.xml` has a version 4, an extension of Louvre (the standard
  one has 3): the `identifier` event, with which the dock (through Marco's
  `MForeignToplevel::captureImage()`) finds the window to take its picture.
- `wlr-layer-shell-unstable-v1.xml`: the `namespace` argument is called `name_space`, because
  `namespace` is a reserved word of C++.
- `xdg-foreign-unstable-v1.xml`: the `export` request is called `export_`, for the same reason.

The last two change nothing for other programs: requests are sent by their number, not their name, and
the names of arguments aren't sent.

Each protocol has its own license, at the start of its file. The rest is LGPL 2.1.
