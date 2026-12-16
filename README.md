# HolyCraft

Explore and build a world in 16 colors, written in HolyC.

[Play in TempleOS-Web](https://templeosweb.netlify.app/)

<p align="center">
  <a href="https://templeosweb.netlify.app/">
    <img src="https://api.microlink.io?url=https://templeosweb.netlify.app/&amp;screenshot=true&amp;fullpage=true&amp;crop=center&amp;embed=screenshot.url" alt="TempleOS desktop" width="100%">
  </a>
</p>

<details>
<summary><b>Play in TempleOS</b></summary>

Copy `HolyCraft.HC` and `Run.HC` into `C:/Home/HolyCraft/`, then type:

```c
#include "C:/Home/HolyCraft/Run"
```

The game starts immediately. `Run.HC` selects the native TempleOS renderer.

</details>

<details>
<summary><b>Controls</b></summary>

| Control | Action |
|---|---|
| W / A / S / D | Move |
| Mouse, or I / J / K / L | Look |
| Space | Jump |
| G | Toggle flight |
| R / F | Rise / descend while flying |
| Left / right click | Break / place a block |
| 1 to 9, Q / E, arrows | Select a block |
| Esc | Quit |

</details>

<details>
<summary><b>Build and development</b></summary>

`HolyCraft.HC` is shared by two renderers: native TempleOS drawing routines and a browser raycaster compiled with [HolyC-wasm](https://github.com/ParkerrDev/HolyC-wasm). Browser builds leave `TOS_NATIVE` undefined.

With the compiler at `../HolyC-wasm` or `$HOLYC_WASM`:

```sh
node tools/input.test.mjs
node tools/physics.test.mjs
node tools/window.test.mjs
node tools/render/web.mjs check
```

[Host interface, rendering evidence and native test limitations](Doc/Guide.md)

</details>

<details>
<summary><b>Credits</b></summary>

TempleOS, HolyC, the sword-and-scales artwork and the 8×8 system font were created by **Terry A. Davis**. TempleOS is public domain. The project banner uses its font and artwork.

<p align="center">
  <img src="Doc/Brand.svg" alt="HolyCraft. TempleOS font, sword and scales" width="960">
</p>

</details>
