# robrun-assets

Asset pack for the ROB RUN Perception overlay: icons, fonts and the map, packed into 26 parts
(`rr_pack_47dc519d_00.bin` .. `_25.bin`) plus the manifest `rr_manifest_47dc519d.txt` that says where each file sits
in the parts.

The script downloads a part only when no checked copy is on disk, once, with a plain GET from
`https://raw.githubusercontent.com/<owner>/robrun-assets/main/rr_parts/<name>`. It checks every part's size and CRC32
against the table below and then unpacks the files locally. Nothing is uploaded.

| File | Size (bytes) | CRC32 |
|---|---:|---|
| `rr_pack_47dc519d_00.bin` | 786432 | `2710077d` |
| `rr_pack_47dc519d_01.bin` | 786432 | `7c8cfbfe` |
| `rr_pack_47dc519d_02.bin` | 786432 | `34864400` |
| `rr_pack_47dc519d_03.bin` | 786432 | `9e0fe56e` |
| `rr_pack_47dc519d_04.bin` | 786432 | `fac3b674` |
| `rr_pack_47dc519d_05.bin` | 786432 | `8b464792` |
| `rr_pack_47dc519d_06.bin` | 786432 | `1bc52a06` |
| `rr_pack_47dc519d_07.bin` | 786432 | `4e8de833` |
| `rr_pack_47dc519d_08.bin` | 786432 | `276b3831` |
| `rr_pack_47dc519d_09.bin` | 786432 | `ec5cf69d` |
| `rr_pack_47dc519d_10.bin` | 786432 | `24992762` |
| `rr_pack_47dc519d_11.bin` | 786432 | `dfeb1b44` |
| `rr_pack_47dc519d_12.bin` | 786432 | `57e54409` |
| `rr_pack_47dc519d_13.bin` | 786432 | `807928a6` |
| `rr_pack_47dc519d_14.bin` | 786432 | `c7324d55` |
| `rr_pack_47dc519d_15.bin` | 786432 | `6ef560c9` |
| `rr_pack_47dc519d_16.bin` | 786432 | `aa499f87` |
| `rr_pack_47dc519d_17.bin` | 786432 | `31e8b8e5` |
| `rr_pack_47dc519d_18.bin` | 786432 | `9e091261` |
| `rr_pack_47dc519d_19.bin` | 786432 | `4cc7c7f0` |
| `rr_pack_47dc519d_20.bin` | 786432 | `31e6d6db` |
| `rr_pack_47dc519d_21.bin` | 786432 | `b4e04181` |
| `rr_pack_47dc519d_22.bin` | 786432 | `91d0ffb4` |
| `rr_pack_47dc519d_23.bin` | 786432 | `01a980d3` |
| `rr_pack_47dc519d_24.bin` | 786432 | `7cf32c26` |
| `rr_pack_47dc519d_25.bin` | 34198 | `a69ded06` |
| `rr_manifest_47dc519d.txt` | 157785 | `dba60905` |

## HD item pictures (`rr_parts_hd/`)

Optional second pack: sharper catalog item pictures (longest side up to 256 px) from the game's 4K sprite atlas, in
18 parts plus the manifest `rr_hd_manifest_0cbd3b36.txt`. Fetched the same way, after the pack above, from
`https://raw.githubusercontent.com/<owner>/robrun-assets/main/rr_parts_hd/<name>`, size + CRC32 checked against the
table below. Without it the script uses the normal pictures.

| File | Size (bytes) | CRC32 |
|---|---:|---|
| `rr_hd_0cbd3b36_00.bin` | 786432 | `9150070b` |
| `rr_hd_0cbd3b36_01.bin` | 786432 | `8c16f9f2` |
| `rr_hd_0cbd3b36_02.bin` | 786432 | `1344dc73` |
| `rr_hd_0cbd3b36_03.bin` | 786432 | `516719af` |
| `rr_hd_0cbd3b36_04.bin` | 786432 | `74f42343` |
| `rr_hd_0cbd3b36_05.bin` | 786432 | `2e67b792` |
| `rr_hd_0cbd3b36_06.bin` | 786432 | `fcc7c00d` |
| `rr_hd_0cbd3b36_07.bin` | 786432 | `37130914` |
| `rr_hd_0cbd3b36_08.bin` | 786432 | `530b2046` |
| `rr_hd_0cbd3b36_09.bin` | 786432 | `3b30922d` |
| `rr_hd_0cbd3b36_10.bin` | 786432 | `ea8abc85` |
| `rr_hd_0cbd3b36_11.bin` | 786432 | `f4ec56fe` |
| `rr_hd_0cbd3b36_12.bin` | 786432 | `5bcf6cb1` |
| `rr_hd_0cbd3b36_13.bin` | 786432 | `462beca6` |
| `rr_hd_0cbd3b36_14.bin` | 786432 | `faae2c76` |
| `rr_hd_0cbd3b36_15.bin` | 786432 | `62cab064` |
| `rr_hd_0cbd3b36_16.bin` | 786432 | `c30860e3` |
| `rr_hd_0cbd3b36_17.bin` | 468455 | `35a8f63a` |
| `rr_hd_manifest_0cbd3b36.txt` | 24339 | `9e0ef030` |
