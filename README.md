# High-pressure rock ascent simulator (hpascent_sim) and window app — companion source for the book

Design documents and code for the simulator built in ***Toward a Million Lines XXXI — Building a Simulator of Fluid-Borne Exhumation of High-Pressure Rocks*** (Japanese title 『LLM で 100 万行のソフトウェア開発 XXXI — 高圧変成岩を運ぶ流体の上昇のシミュレータをつくる』).

`hpascent_sim` (Python) follows water (and the mud it carries) rising from a source deep in a subduction zone through fluid-filled cracks, and asks how high-pressure metamorphic rocks come back to the surface. It has a **head model** (0-D), a **single crack in a 2-D vertical section** (elasticity by the displacement discontinuity method, finite-volume flow, implicit Newton solver), a **pulse train** (cracks sent up again and again from the same source, carrying over the water ledger, the band, the removed width and the weak plane), the **plan view** of the crack, the **plate film**, the **crack path**, the **seafloor** stage, the **mineral mud**, and the **squeezing of the water-bearing viscous body** (`extrusion`: high-pressure rock pushed up through the ductile depths as a viscous body, with the pushing pressure computed from channel lubrication and capped by the wall strength).

The book's conclusion (Chapter 24) has two parts. The theory that a slab-like body rose as a solid slab through the crust is denied (buoyancy is negative in the crust, the fluid escapes before the pressure needed to push a slab back is reached, and channel flow does not pass through the crust). The author's theory holds under conditions: high-pressure rock rises through the ductile depths as a water-bearing viscous body squeezed by its surroundings, and at the brittle depth (about 20 km) it is broken as the wall of the fluid-filled crack and carried up as fragments smaller than 0.1 m. The conditions are a grain size of about 10 μm, a path about 3 km wide, a ductile path about 10 km long and a wall differential stress of 60 MPa or more. Coupling the two stages in one calculation and carrying blocks of several metres have not been shown.

It is a model with assumed values, **not a reproduction of any particular subduction zone or rock body**.

## Download

**The ready-to-run app and the source are not in this repository's files; they are on the [Releases](../../releases) page.** The release has four separate ZIPs:

| File | Contents |
|:---|:---|
| `hpascent_sim_exe.zip` | The Windows window app, ready built (**Japanese screens**), with the simulator it runs |
| `hpascent_sim_exe_en.zip` | The same app with **English screens** |
| `hpascent_sim.zip` | Design documents (`docs/`, Japanese, L1-L4, the source; `docs_en/`, the complete set for English readers: L1-L3 translated into English, L4 the Japanese originals as is) in separate folders, the code (`src/`; `src_en/`, the same simulator as the English-display root), the window-app source (`app/`), sample settings and empty databases |
| `hpascent_sim_animations.zip` | The animations of the book's calculations (a single crack from 50 km and 80 km, the turning crack path, the plate film), MP4 only |

The app needs Python 3.11 or later and numpy, numba, matplotlib and pillow on your PC; the optional GPU solver needs cupy and an NVIDIA driver; animations in MP4 need ffmpeg. Extract to a short path. There is **no APK** (the app is a Windows desktop app). The builds are not code-signed, so warnings are expected.

You are free to change the design documents and the code and compare the results.

---

## License

- **The author holds the copyright.**
- **The code is under the GNU General Public License v3.0 or later (GPL-3.0-or-later).** The full text is [`LICENSE`](LICENSE). **If you modify it and distribute it, you must publish the source under the same GPL-3.0-or-later terms.**
- **The design documents and the text are under the Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0).** This covers `docs/`, `docs_en/`, the READMEs and the other written text of this repository, and the text of the matching book. See [`LICENSE-DOCS.md`](LICENSE-DOCS.md).
- **If you use them, say so.** State where it came from (the title of the book and the name of this repository) and keep the copyright notice. If you changed it, say that you changed it.
- **In this project the design documents are the source of the code.** When you publish something made from this code, **publish the design documents together with the code.**
- Third-party components (numpy, numba, matplotlib, pillow, cupy; the Flutter engine inside the EXEs) remain under their own original licenses.
- Provided "as is", without warranty — as the GPL-3.0 text says.

## 著作権とライセンス

- **著作権は、著者にあります。**
- **コードは、GNU General Public License v3.0 以降（GPL-3.0-or-later）です。**全文は [`LICENSE`](LICENSE) です。**改変して配布するときは、同じ GPL-3.0 以降の条件で、ソースを公開する義務があります。**
- **設計書と文章は、Creative Commons 表示-継承 4.0 国際（CC BY-SA 4.0）です。**このリポジトリの `docs/`・`docs_en/`・README ほかの文章と、対応する本の文章が当たります。内容は [`LICENSE-DOCS.md`](LICENSE-DOCS.md) です。
- **使ったときは、使ったことを書いてください。**どこから使ったか（本の題名と、このリポジトリの名前）と、著作権の表示を、使った先に書いてください。直したときは、直したことも書いてください。
- **このプロジェクトでは、設計書がコードの源です。**コードを使って作ったものを公開するときは、**設計書も、コードと一緒に公開してください。**
- 第三者の部品（numpy・numba・matplotlib・pillow・cupy、EXE の中の Flutter の engine）は、それぞれの元のライセンスのままです。
- 現状のまま（as is）提供します。保証はありません（GPL-3.0 の全文のとおりです）。
