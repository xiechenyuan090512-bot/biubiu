# biubiuGame

Android WebView FPS prototype. The game uses Three.js and GLTFLoader to load local GLB assets.

## Build APK

1. Push this repository to GitHub.
2. Open **Actions** and run **Build APK** (or push a commit).
3. The workflow downloads the pinned Three.js r128 runtime into `app/src/main/assets/vendor/` before building.
4. Download the `biubiu-debug-apk` artifact from the completed workflow.

The Three.js runtime and all three GLB files are packaged inside the APK. Gameplay does not fetch JavaScript libraries or models from the network, so the game can load those assets offline after installation.

## Included models

- `gun.glb`: original first-person weapon asset; the model file and source materials are left unchanged.
- `hands.glb`: two-hand first-person viewmodel attached to the camera.
- `model.glb`: generic third-person character model used for enemy characters.
- The local Dust2-inspired desert-grey blockout is generated from Three.js geometry in `index.html`; no map download is required at runtime.

## Notes

This is an early single-player prototype. Model scale, orientation, collision, animation, and performance may need device-specific tuning. The first successful build should be tested on the target OPPO device.


## 本地地图

项目使用 `app/src/main/assets/dust2.glb` 作为本地 3D 地图，通过 APK 内的 Three.js GLTFLoader 加载；游戏运行时不依赖地图网络下载。上传文件的内部场景名为 `Two-level gothic industrial arena`，项目直接使用该资源，不将其标注为官方 Counter-Strike Dust II 地图。
