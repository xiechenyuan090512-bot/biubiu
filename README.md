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
