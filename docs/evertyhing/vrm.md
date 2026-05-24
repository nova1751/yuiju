使用了 `superpowers:using-superpowers` 做流程确认，并联网看了 AIRI、three-vrm、VRM spec 和 OpenAI Realtime 文档。下面是调研结论。

**核心结论**
JS 生态里渲染 VRM 的主路线是：`three.js` + `@pixiv/three-vrm`。如果项目是 Vue，可以像 AIRI 一样套 `@tresjs/core`；如果是 React，则用 `@react-three/fiber` 包装 Three 场景。LLM 不应该直接逐帧控制骨骼，而应该输出“高层动作意图”，再由本地动画控制器转成 VRM 的表情、LookAt、VRMA 动画、lip-sync 和骨骼动作。

**VRM 渲染生态**
`@pixiv/three-vrm` 是当前最稳的 Web VRM 基础库。官方文档明确是 “Use VRM on three.js”，加载方式是在 `GLTFLoader` 上注册 `VRMLoaderPlugin`，然后从 `gltf.userData.vrm` 取出 VRM 实例并加入 scene；v3 还支持 WebGPU，但 MToon WebGPU 材质要求 Three.js r167+。来源：[@pixiv/three-vrm docs](https://pixiv.github.io/three-vrm/docs/index.html)。

three-vrm 官方例子覆盖了 VRM 应用需要的大多数能力：拖拽加载、骨骼控制、表情控制、关键帧动画、LookAt、first-person、MToon debug、Mixamo humanoid animation 等。来源：[three-vrm examples](https://pixiv.github.io/three-vrm/packages/three-vrm/examples/)。

VRM 1.0 的可控面主要是：

- `humanoid`：标准人形骨骼，用于姿态、IK、动画重定向。
- `expressions`：表情权重，值域 `[0, 1]`；预设包括 `happy`、`angry`、`sad`、`relaxed`、`surprised`，lip sync 包括 `aa/ih/ou/ee/oh`，还有 `blink`、`blinkLeft/Right`、LookAt 相关表达。来源：[VRM expressions spec](https://github.com/vrm-c/vrm-specification/blob/master/specification/VRMC_vrm-1.0/expressions.md)。
- `lookAt`：眼神/头部注视目标。
- `springBone`：头发、衣物等物理摆动。
- `.vrma`：VRM Animation，能描述 humanoid 骨骼动画和 expression 动画，且同一个动画文件可复用到不同 VRM。来源：[VRM Animation](https://vrm.dev/en/vrma/)。

框架层选择：

- 原生 Three.js：控制力最强，适合做底层 runtime。
- Vue：`@tresjs/core` 是 Vue 3 的 Three.js custom renderer，AIRI 走的就是这个方向。来源：[TresJS docs](https://docs.tresjs.org/getting-started)。
- React：`@react-three/fiber` 是 React renderer for three.js，适合 React 项目；VRM 部分仍然调用 three-vrm。来源：[react-three-fiber npm](https://www.npmjs.com/package/%40react-three/fiber)。

**AIRI 怎么做 VRM**
你给的 2025.08.05 DevLog 里只提到：AIRI Web 端 VRM 显示改进了精确相机实现和渲染机制。来源：[AIRI DevLog 2025.08.05](https://airi.build/en/blog/devlog-2025.08.05/)。

更关键的是 2026.03.14 的后续 DevLog。AIRI 把 VRM/Three.js runtime 抽成了跨 Web、桌面、移动共享的 3D stage，并重点解决了：

- VRM 实例重叠、loading 卡死、频繁切模型导致 GPU/内存上涨。
- 引入 window-local、scope-keyed 的 detached VRM cache。
- 用 request sequence 避免异步加载乱序提交旧模型。
- `ThreeScene` 增加显式生命周期：`pending → loading → binding → mounted / no-model / error`。
- 区分 VRM 模型 ready 和 OrbitControls/canvas ready。
- loading UI 改成 overlay，避免 `v-show` 导致 `TresCanvas` 父容器 `display:none`，测量到 `0x0` 后永远不 ready。
- 加 trace 事件，记录 renderer info、VRM update、load/dispose、cache take/stash/clear、scene phase。来源：[AIRI DevLog 2026.03.14](https://airi.moeru.ai/docs/en/blog/DevLog-2026.03.14/)。

AIRI 当前代码里 `@proj-airi/stage-ui-three` 负责 Three runtime：加载、挂载、复用、销毁 VRM，管理 camera/light/environment/model view state，并提供 VRM preview 和 trace。来源：[stage-ui-three README](https://raw.githubusercontent.com/moeru-ai/airi/main/packages/stage-ui-three/README.md)。

依赖上，AIRI 用：

- `three`
- `@pixiv/three-vrm`
- `@pixiv/three-vrm-animation`
- `@tresjs/core`
- `@tresjs/cientos`
- `wlipsync`

来源：[stage-ui-three package.json](https://raw.githubusercontent.com/moeru-ai/airi/main/packages/stage-ui-three/package.json)。

实现细节上，AIRI 的 loader 注册了 `VRMLoaderPlugin`、`VRMAnimationLoaderPlugin`，并自定义了 MToon material loader 的 outline fallback。来源：[AIRI VRM loader](https://raw.githubusercontent.com/moeru-ai/airi/main/packages/stage-ui-three/src/composables/vrm/loader.ts)。

表情控制上，AIRI 有 `useVRMEmote`，把 `happy/sad/angry/surprised/neutral/think` 映射到 VRM expression 权重，并做 cubic easing 混合。来源：[AIRI expression.ts](https://raw.githubusercontent.com/moeru-ai/airi/main/packages/stage-ui-three/src/composables/vrm/expression.ts)。

口型上，AIRI 用 `wlipsync`，把 A/E/I/O/U/S 输出映射到 VRM 的 `aa/ee/ih/oh/ou`，并做 attack/release 平滑、静音检测和权重 cap。来源：[AIRI lip-sync.ts](https://raw.githubusercontent.com/moeru-ai/airi/main/packages/stage-ui-three/src/composables/vrm/lip-sync.ts)、[wLipSync npm 信息](https://socket.dev/npm/package/wlipsync)。

**LLM 控制 VRM 的推荐架构**
推荐分 4 层，不要让 LLM 直接碰 Three 对象：

```text
User audio/text
  → STT / Realtime LLM / chat LLM
  → Avatar Intent JSON / tool call
  → Avatar Controller
  → VRM Runtime: expression / lookAt / animation / lip-sync / pose
```

LLM 输出应该是这种高层命令：

```json
{
  "emotion": { "name": "happy", "intensity": 0.7, "durationMs": 1800 },
  "gesture": { "name": "wave", "priority": 2 },
  "gaze": { "target": "user", "durationMs": 1200 },
  "speaking": true
}
```

本地 `AvatarController` 再决定：

- `emotion.name` → `vrm.expressionManager.setValue(...)`
- `gesture.name` → `AnimationMixer` 播放 `.vrma` / `AnimationClip`
- `gaze.target` → `vrm.lookAt.target.position`
- `speaking` + TTS audio → `wlipsync` 或 viseme/phoneme 流
- idle 状态 → auto blink、idle eye saccades、呼吸、轻微头部运动

OpenAI Realtime 场景下，浏览器端推荐 WebRTC；官方文档也说明 browser/mobile 客户端优先 WebRTC，并可用 data channel 收发事件。来源：[Realtime WebRTC docs](https://platform.openai.com/docs/guides/realtime-webrtc)。Realtime conversations 支持 audio/text generation 和 function calling event flow。来源：[Realtime conversations](https://platform.openai.com/docs/guides/realtime-model-capabilities)。

**几种方案对比**
方案 A：文本 LLM + JSON/Function Calling  
最稳。LLM 只输出情绪、动作、视线、状态，本地控制器做动画。适合聊天伴侣、桌宠、Web AI VTuber。

方案 B：Realtime 语音 LLM + WebRTC + lip-sync  
体验最好。模型负责实时对话和语音，data channel 发 avatar intent，音频流进 WebAudio/wLipSync 驱动口型。适合实时语音角色。

方案 C：LLM + TTS + 离线 phoneme/viseme  
如果 TTS 能返回 phoneme/viseme 时间戳，口型会比纯音量/MFCC 更准；否则用 wLipSync/Rhubarb 类工具补。适合短句、高质量播报。

方案 D：LLM + MediaPipe/Kalidokit  
如果要“看用户”和模仿动作，用 MediaPipe 取 face/pose/hand，Kalidokit 或自写 retarget 到 VRM；LLM 只管对话和行为策略。AIRI 也有 experimental `@proj-airi/model-driver-mediapipe`，依赖 `@mediapipe/tasks-vision`、`three`、`@pixiv/three-vrm`。来源：[model-driver-mediapipe package.json](https://raw.githubusercontent.com/moeru-ai/airi/main/packages/model-driver-mediapipe/package.json)。

**落地建议**
如果你要做一个自己的 JS VRM + LLM 原型，我会建议：

1. 用 `three + @pixiv/three-vrm` 先做纯 runtime。
2. 根据前端框架包一层：Vue 用 TresJS，React 用 R3F。
3. 做一个 `AvatarController`，只暴露 `setEmotion`、`lookAt`、`playAnimation`、`setSpeaking`、`reset`。
4. LLM 只调用这些命令，命令必须有 schema、限幅、duration、priority。
5. 口型不要交给 LLM，直接从 TTS/audio pipeline 驱动。
6. 学 AIRI：加载、切模型、销毁、缓存、canvas ready 都要有显式状态机，否则 VRM runtime 很容易在 HMR、路由切换、模型切换时变得脆。
