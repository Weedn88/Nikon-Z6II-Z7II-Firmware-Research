# Upstream references and attribution

These are the seven primary pinned community references used in the recorded research. Project URLs and revisions identify the recorded research references. Links target the recorded revisions; this publication does not independently claim the current repository state or reproduce upstream source code.

| Project / maintainer account | Recorded revision | Role |
|---|---|---|
| [xtd1145/Z62-Argus](https://github.com/xtd1145/Z62-Argus/tree/cc25939db00f2344bce70ef6d43ce6b51d23f267) | cc25939db00f2344bce70ef6d43ce6b51d23f267 | Z6 II host, AF and photo references |
| [xioi/z6iifw_patch](https://github.com/xioi/z6iifw_patch/tree/553e0c601c907302ef9938492df01014214d9257) | 553e0c601c907302ef9938492df01014214d9257 | Z6 II loader, native video and RAW references |
| [JKWTCN/z7ii-extensions](https://github.com/JKWTCN/z7ii-extensions/tree/ad884bd65af885c55be155713c3f314d1bb85d84) | ad884bd65af885c55be155713c3f314d1bb85d84 | Comparative SDK and camera feature implementation |
| [xtd1145/z6ii-af-models](https://github.com/xtd1145/z6ii-af-models/tree/5540255c112571e80ece5f58bc7cf16b70a8c113) | 5540255c112571e80ece5f58bc7cf16b70a8c113 | AF model reference |
| [xtd1145/Huginn-Nocturnus](https://github.com/xtd1145/Huginn-Nocturnus/tree/1d7c836b4af08fbc297790f61ef7f38ce568edb5) | 1d7c836b4af08fbc297790f61ef7f38ce568edb5 | Documented binary comparison reference |
| [abaeyens/qemu-expeed](https://github.com/abaeyens/qemu-expeed/tree/2a29e303ead1888c52a3b2e3fcb9c70c4cb2e209) | 2a29e303ead1888c52a3b2e3fcb9c70c4cb2e209 | Emulator reference |
| [Mitsugoshi/z7ii-qemu](https://github.com/Mitsugoshi/z7ii-qemu/tree/4128705d02c0a875604f001c2edd9259d68080c5) | 4128705d02c0a875604f001c2edd9259d68080c5 | Comparative emulator reference |

Additional references identified during the local source inventory include [Aspeculum](https://github.com/Mitsugoshi/Aspeculum), [nikon-z6ii-firmware-tools](https://github.com/iampaulc/nikon-z6ii-firmware-tools), [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware) and [nikon-fw-key-tool](https://github.com/WonderLantern/nikon-fw-key-tool). They are not represented as the same seven verified baseline revisions. The HDMI controller comparison used the public Linux [DesignWare HDMI register definitions](https://codebrowser.dev/linux/linux/drivers/gpu/drm/bridge/synopsys/dw-hdmi.h.html) and [Rockchip integration reference](https://codebrowser.dev/linux/linux/drivers/gpu/drm/rockchip/dw_hdmi-rockchip.c.html) as contextual comparisons, not sources of electrical settings to apply to Nikon hardware.

## Provenance and rights

Recorded license documents were found in xioi, Z7 II Extensions, AF Models and both emulator repositories; conventional root license files were not found in Argus and Huginn. Some Argus files explicitly identify MIT licensing. A file-level scope and third-party rights review is distinct from repository-wide assumptions. No source, model weights or firmware packages are distributed here. The original community implementation authors retain credit for their work. This project's contributions concern comparative analysis, local tests and synthesis; external hardware claims are not presented as independent validation.

Obtain original Nikon firmware separately from Nikon's official download service. All trademarks belong to their respective owners; the work is independent.

## Additional pinned references (AP-036-R1)

The expanded local export recorded the following four additional revisions. These are local provenance records, not independent claims of current upstream state.

| Project | Recorded revision | Role |
|---|---|---|
| [Aspeculum](https://github.com/Mitsugoshi/Aspeculum/tree/f6244d4f78c88cb193aed6047eacec0c17425ace) | f6244d4f78c88cb193aed6047eacec0c17425ace | Architecture documentation; no implementation sources found in this inventory |
| [nikon-fw-key-tool](https://github.com/WonderLantern/nikon-fw-key-tool/tree/33426e892afd329a3b366b73776bcf53b9ac4ee8) | 33426e892afd329a3b366b73776bcf53b9ac4ee8 | Additional firmware-format reference |
| [nikon-z6ii-firmware-tools](https://github.com/iampaulc/nikon-z6ii-firmware-tools/tree/8b1961e775d015b941a4d7cf183f86b3e42d3659) | 8b1961e775d015b941a4d7cf183f86b3e42d3659 | External decompilation and function index |
| [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware/tree/b0a891350e3fed1b30a7865aabfb7993d608a5cf) | b0a891350e3fed1b30a7865aabfb7993d608a5cf | Comparative container/format research |

Eleven local reference revisions are now recorded. No additional repository code or decompilation is published here.

## Revision verification

All eleven recorded repository URLs and pinned commit objects were checked against GitHub; each returned the exact recorded commit SHA. This confirms that the cited revisions were retrievable at the review, not that every upstream claim, license or hardware result was independently validated. The repository URLs and recorded commit identifiers agree with the source provenance register.
