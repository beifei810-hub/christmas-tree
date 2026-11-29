# 第三方依赖声明 / Third-Party Notices

本项目在某些模块中使用了以下第三方开源软件。它们的版权与许可归各自所有者所有，本项目对其作者表示感谢。

页面运行时只请求本仓库里的文件（相对路径），不访问 jsDelivr、unpkg、Google 存储或其它 CDN。下面每个文件都与所列上游地址的内容一致，版本没有改动。

GitHub 对单个文件的建议上限是 50MB，硬限制是 100MB。本仓库最大的运行时文件约为 9.2MB（`vision_wasm_internal.wasm`），不需要 Git LFS。

## Three.js

- **版本**：r160（npm `three@0.160.0`）
- **许可**：MIT License
- **版权**：Copyright © 2010-2023 three.js authors
- **主页**：https://threejs.org/
- **许可证全文**：`vendor/three/LICENSE`（与 https://github.com/mrdoob/three.js/blob/r160/LICENSE 相同）

| 本地文件 | 上游地址 |
| --- | --- |
| `vendor/three/three.module.js` | https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js |
| `vendor/three/OrbitControls.js` | https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/controls/OrbitControls.js |
| `vendor/three/RoomEnvironment.js` | https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/environments/RoomEnvironment.js |

`RoomEnvironment.js` 随 Three.js r160 示例分发（MIT）。文件头注明它改写自 model-viewer 的 EnvironmentScene。当前页面没有 import 它，只留在 import map 里，避免以后引用时再去 CDN。

## MediaPipe Tasks Vision

- **版本**：0.10.21（npm `@mediapipe/tasks-vision@0.10.21`，WASM 构建号 704377259）
- **许可**：Apache License 2.0
- **版权**：Copyright © Google LLC
- **主页**：https://ai.google.dev/edge/mediapipe
- **许可证全文**：`vendor/mediapipe/LICENSE`（https://www.apache.org/licenses/LICENSE-2.0）

| 本地文件 | 上游地址 |
| --- | --- |
| `vendor/mediapipe/vision_bundle.mjs` | https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.21/vision_bundle.mjs |
| `vendor/mediapipe/wasm/vision_wasm_internal.js` | https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.21/wasm/vision_wasm_internal.js |
| `vendor/mediapipe/wasm/vision_wasm_internal.wasm` | https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.21/wasm/vision_wasm_internal.wasm |
| `vendor/mediapipe/wasm/vision_wasm_nosimd_internal.js` | https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.21/wasm/vision_wasm_nosimd_internal.js |
| `vendor/mediapipe/wasm/vision_wasm_nosimd_internal.wasm` | https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.21/wasm/vision_wasm_nosimd_internal.wasm |

浏览器里的 `FilesetResolver.forVisionTasks` 会按 SIMD 能力加载上面两套 WASM 中的一套。两套都在仓库里，页面不会再向 Google 拉取 wasm。

## hand_landmarker.task 模型

- **本地文件**：`hand_landmarker.task`（约 7.5MB / 7,819,105 字节）
- **上游地址**：https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task
- **许可**：Apache License 2.0
- **版权**：Copyright © Google LLC
- **说明**：官方 float16 Hand Landmarker 模型，只在浏览器本地推理。分发此模型时须保留 Apache 2.0 许可（见 `vendor/mediapipe/LICENSE`）。

---

上述第三方组件的原始版权声明与许可条款仍然有效。本项目自己的源代码采用 [MIT License](./LICENSE)。
