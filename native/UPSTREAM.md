# Native renderer provenance and modification notices

The native OpenXR renderer is based on [P5M](https://github.com/beecrepaldi-afk/P5M), by beecrepaldi-afk and contributors. Thank you to the upstream project.

- Upstream comparison reference: [P5M v0.3.0-beta native sources](https://github.com/beecrepaldi-afk/P5M/tree/2afdc0d1b3fd5ce2e96d3b13cad329a2f3727a21/app/src/main/cpp), commit `2afdc0d1b3fd5ce2e96d3b13cad329a2f3727a21` (2026-11-18). Its commit message identifies it as synchronized with dev.245. This is the public comparison reference, not a claim to have recovered the exact private import history.
- Earliest public PiliPlus VR source: [initial commit 3cc2808](https://github.com/ieloa/PiliPlus-VR/commit/3cc2808d582a5b28080d1fb7d3067d07f2d163c3) (2026-11-26). The native C++/header files listed below have the same Git blobs in that revision and the pre-attribution main revision `40a696cf0c43020b01aa65f05de9d5c1492dbb42`.
- Modification date: the adapted files were already present on 2026-11-26; exact earlier editing dates are not recorded in the public history. Attribution and notices recorded on 2026-12-21.
- License: files marked AGPL-3.0-only remain under that license. The [complete upstream license text](../LICENSES/P5M-AGPL-3.0-only.txt), including its additional OpenSSL permission, is reproduced unchanged from the pinned upstream reference. Existing SPDX and other notices are retained. The application parts under GPL-3.0 retain the [GPL license](../LICENSE).

## File-level comparison

The entries below describe the pre-attribution files, compared by Git blob SHA with the same-name files in the public upstream reference. Identical files have not been edited. The two additional tone-mapper compilation units retain their existing AGPL SPDX notices; lack of a same-name upstream file does not establish that their contents are wholly original.

| File | Comparison with upstream |
| --- | --- |
| `log.h` | Byte-identical to upstream |
| `p5m_jni.cpp` | Modified relative to upstream |
| `pilha_nativa.cpp` | Byte-identical to upstream |
| `spatializer.cpp` | Modified relative to upstream |
| `spatializer.h` | Modified relative to upstream |
| `tone_mapper.cpp` | Modified relative to upstream |
| `tone_mapper.h` | Modified relative to upstream |
| `tone_mapper_ai.cpp` | No same-name file in reference; present in the PiliPlus VR adaptation |
| `tone_mapper_offsets.cpp` | No same-name file in reference; present in the PiliPlus VR adaptation |
| `xr_session.cpp` | Modified relative to upstream |
| `xr_session.h` | Modified relative to upstream |
| `CMakeLists.txt` | Adapted build configuration: standalone OpenXR loader and separate tone-mapper compilation units instead of the original Remote Play build dependencies. |

The adaptation integrates the renderer with PiliPlus video playback, AI depth, danmaku synchronization and controller/hand interaction. Changes to the renderer and its integration are attributable to the PiliPlus VR adaptation, not to P5M upstream. Subsequent modifications should continue to carry prominent change notices and dates as required by the applicable license. This record does not alter the license of any other third-party component.

Related: [upstream author's attribution request, Issue #1](https://github.com/ieloa/PiliPlus-VR/issues/1).
