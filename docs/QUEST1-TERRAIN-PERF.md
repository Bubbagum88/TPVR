# Quest 1 terrain performance: analysis and decision

Status: 2026-12-30. Scope: the `quest1` branch only.

**Update 2026-12-30, run-34 numbers are now in (§0).** They settle the
pixel-vs-vertex question and **rule out fp16 TEV as the terrain fix**: terrain
is fill/fragment-bound, not ALU- or vertex-bound. The original §2 decision tree
and §4 lever list stand; §0 records which branch the data landed on and what to
do about it. The rest of the doc below is the pre-measurement reasoning.

## 0. Run-34 result: terrain is fill/fragment-bound

Measured from `ports\tpvr\logs\run34\dusklight-20261230-211514.log`
(`[gpuprof-split]`, per-draw GPU times on the split frames). Heavy spring
frames hit 70–106 ms; the whole eye pass (`Offscreen external 2432x1344`) is
almost all of it.

Per-draw GPU time tracks **screen coverage**, not vertex count and not TEV
stage count:

| draw | verts | TEV | flags | GPU ms |
|---|---|---|---|---|
| `OpaListDarkBG #17` | 86 | 1 | k-zfl | **4.20** |
| `OpaListDarkBG #6` | 310 | 3 | --zfl | **6.33** |
| `OpaListBG #15` | 14638 | 1 | k-zfl cull0 | **16.57** |
| `OpaListBG #16` | 6064 | 1 | k-zfl cull0 | **10.98** |
| `OpaListDarkBG #5` | 9933 | 3 | --zfl | 1.81 |

An 86-vertex, 1-TEV-stage draw costing 4.20 ms, and a 14638-vertex **1-stage**
draw costing 16.57 ms while a 9933-vertex 3-stage draw costs 1.81 ms, can only
mean the cost is **per covered pixel**. Not vertex-bound (verts don't predict
ms). Not ALU-bound (the worst draws use 1 TEV stage — fp16 TEV math would save
almost nothing on them). `XluListSky` (blended full-screen layers) is a further
~6 ms of pure fill.

The worst draws are all `k` (alpha-test / discard) + `cull0` (two-sided). On a
tile GPU, discard **defeats early-Z/LRZ**, so every covered fragment runs the
shader — and the eye pass runs it twice (stereo viewport replay) at 2432×1344.

**Conclusion:** the fix family is **fragment-count reduction**, not shader-math
cost.

- **fp16 TEV (old §4.1): ruled out** by these numbers. Do not spend effort here.
- **Render scale (§4.5): the immediate lever.** Fill cost scales ~with pixels,
  so 0.7 should roughly halve the eye pass. Confirm on the headset (set VR
  Render Scale 70%, relaunch, read the new `Offscreen external` ms); a ~2×
  drop both proves fill-bound and is a playable gain today.
- **FFR (§4.2): the real fix.** Periphery-only fragment reduction is exactly
  the textbook answer for a fill-bound VR frame, and keeps center sharpness
  that a uniform render-scale drop loses. It needs the shared-image GPU-direct
  path (so terrain writes the XR swapchain image) plus a Dawn
  fragment-density-map attach — scoped as the next effort, behind a VR setting.
- **Alpha-test early-Z:** the `k`+`cull0` draws are the single worst class; a
  depth-prepass didn't help the grass list before (tilers do HSR differently),
  so treat this as part of the fill problem FFR/scale address, not a separate
  quick fix.

Everything below is the earlier reasoning; §4.1's fp16 recommendation is
superseded by this section.

---

Nothing below has been re-measured on the headset; it is a reading of the
source plus the run-33 numbers recorded in the project handoff. Where a claim
is a guess it says so.

This document exists because the terrain lists are the whole frame on Quest 1,
and the next move has been stuck on *which* terrain fix to spend effort on. The
instrumentation to answer that is already built and shipping in the run-34 APK
(`perf_diag`), but run 34 was never installed, so the numbers were never read.
The first job is therefore to read those numbers, not to guess a fix. This doc
says exactly which log lines decide it, and what each candidate fix would cost.

## 1. What is measured (run 33, spring, per-list GPU split)

- GPU frame 72–78 ms (~13 fps). Target 13.9 ms (72 Hz). The eye pass
  (`Offscreen external 2432×1344`, both eyes, viewport-replayed per eye, no
  MSAA resolve) is 65–70 ms of that.
- Terrain (`OpaListDarkBG` + `OpaListBG`) is **42–69 ms** — the bulk of the
  frame.
- Actors 5–15 ms; shadow 2.5–5.7 ms; sky 4–7 ms; translucent BG 0.2–2.9 ms;
  water < 3 ms; RmlUi overlay ~4 ms every frame even in gameplay.

Source: `tpvr-perf-handoff-2026-12-08.md` (project files).

## 2. The data that picks the fix already exists — read it first

The run-34 build applies `platforms/android/quest1/aurora-perf-diag.patch`,
which tags every GX draw with the game draw list it came from
(`GXAuroraPerfGroupPush`/`Pop`, emitted in `m_Do_graphic.cpp`'s eye pass) and,
every 120 frames, logs two things that settle the pixel-vs-vertex question for
terrain:

**Per-list summary** (`[perfdiag] list OpaListBG @W×H: ...`), per frame:
`draws`, `verts`, `indices`, how many draws `blend` / `alpha test` (discard) /
`no depth write` / use `fog`, `TEV stages avg/max`, `textures`, `texels`,
`screen-copy reads`, distinct `pipelines`.

**Per-draw GPU timing** — one frame in 120 the eye pass is split so `gpu_prof`
times each terrain draw alone. For every draw in a `*BG` list it prints a label
`OpaListBG #N vV iI k/b/z/f/l tevT texN WxH cullC` (k = alpha-test discard,
b = blend, z = depth write, f = fog, l = lit) on `[gpuprof-split]`.

Read these from a run-34 (or newer) log, not from this doc's guesses.

### Decision tree (keyed to those fields)

- **Terrain verts per frame are low** (TP room geometry is low-poly; this is the
  expected case) **and TEV stages avg is high (≥ ~4) with large texel counts**
  → terrain is **pixel/fragment-bound**. The levers are §4.1 (fp16 TEV),
  §4.2 (FFR), and the already-shipped render-scale (§4.5). Multiview does **not**
  help this case.
- **Terrain verts per frame are high** (tens of thousands+) and per-draw GPU ms
  tracks vert count, not screen coverage → **vertex/submission-bound**. Then
  multiview (§4.3) and cutting redundant per-eye vertex work are the levers.
- **Many `blend` / `alpha test` draws dominate the per-draw ms** → **overdraw**.
  (Grass two-pass was already tried twice with no gain — runs 32/33 — so treat a
  fresh overdraw hypothesis with suspicion.)
- **High `screen-copy reads` on a BG list** → a framebuffer-copy effect
  (heat-haze / reflection) is paying bandwidth; that draw can be targeted
  specifically.

## 3. Eye-pass architecture (why it constrains the fixes)

The terrain does **not** always render into the raw OpenXR swapchain image. The
eye pass renders into `targets.colorTexture`, an Aurora-managed double-wide
texture, then reaches the swapchain one of three ways chosen at runtime
(`vr_main.cpp` ~L3550–3684, `vr_xr_submit.hpp`):

1. **Shared-image GPU-direct** — `sharedImageRenderTarget()` hands back the
   imported XR swapchain image as the render target (`directRender == true`),
   so terrain **is** drawn straight into the swapchain image; only an XR-side
   blit remains.
2. **GPU-direct swapchain copy** — render into an Aurora offscreen, then
   `encodeSwapchainCopy` on the GPU.
3. **CPU readback copy** — the always-available fallback (`encodeEyeCopy` +
   `readbackEyeCopy`).

Which path a device uses is printed at startup. This matters because
foveation (§4.2) can only attach to a pass that writes the XR swapchain image —
i.e. only path 1.

## 4. Candidate levers

### 4.1 fp16 TEV math in the GX fragment shader — best pixel-bound lever, medium risk
- **Mechanism:** Adreno 540 runs fp16 ALU at ~2× fp32. The GameCube TEV
  pipeline that `aurora/lib/gx/shader.cpp` emits as WGSL is all `f32`/`vec4f`;
  TEV colour math is 8–10-bit fixed point on real hardware, so fp16's 10-bit
  mantissa is ample for colour. Halving fragment-ALU cost on a fragment-bound
  pass is the biggest in-architecture terrain win.
- **Where:** `aurora/lib/gx/shader.cpp` (fragment generation) — a new
  `platforms/android/quest1/aurora-*.patch`, like the existing ones. **Not** a
  submodule-pointer change.
- **Needs:** Dawn `shader-f16` + the driver's `VK_KHR_shader_float16_int8`.
  Unconfirmed on this firmware — the run logs show only core Dawn features. If
  unsupported, every pipeline fails to compile, so this **must** be behind a
  runtime capability check and a VR setting (default off), falling back to f32.
- **Risk:** broad — it touches every material, not just terrain, so precision
  regressions (banding, fog `bitcast<f32>` paths, `alphaCompare × 255`) must be
  checked in the headset across several areas. Keep f32 for alpha-compare and
  fog accumulation; use f16 only for the TEV colour chain.
- **Gain:** guess — up to roughly half the terrain fragment ALU if terrain is
  ALU-bound rather than texture-bandwidth-bound. The §2 `texels` vs `TEV stages`
  numbers say which it is before any code is written.

### 4.2 Fixed Foveated Rendering (XR_FB_foveation) — Meta's canonical pixel-bound fix
- **Mechanism:** shade the lens periphery at lower density. Pure pixel saving.
- **Not blocked, but narrower than the ideas doc implied.** It needs all of:
  (a) terrain rendered into the XR swapchain image — true only on path 1 above;
  (b) the swapchain created with `XrSwapchainCreateInfoFoveationFB` +
  `xrUpdateSwapchainFB` (game-side, `vr_xr_submit.hpp`);
  (c) Dawn attaching the runtime's fragment-density-map image to that render
  pass (`VK_EXT_fragment_density_map`) — Dawn does not expose this, so it is a
  real Dawn/Aurora patch.
- **Risk:** (c) is the hard part and unvalidatable without the headset; (a)
  ties it to one swapchain path. Larger than §4.1 for arguably similar pixel
  gain. Defer behind §4.1 unless the logs show ALU is not the cost.

### 4.3 Multiview — only if the logs say vertex-bound
Draw both eyes in one pass instead of viewport-replay. Halves vertex/binning/
submission, **not** pixel shading. Large change (view-array swapchain, per-view
matrices, Dawn multiview pass). Worth it only under the §2 vertex-bound branch.

### 4.4 Bytes-per-pixel / store traffic
Confirm from the pass dump whether Aurora's optional normal target is on in VR
(drop it if nothing reads it), and that depth is discarded, not stored, at pass
end. Bandwidth win on the 1 MB-tile Adreno 540. Cheap to check once the
`[passdiag]` lines from run 34 are read.

### 4.5 Render scale — already shipped, the interim lever
`game.vrRenderScale` (0.5–1.0, session-fixed, VR settings menu,
`vr_main.cpp:1268`, `ui/settings.cpp:1324`) already sizes the whole eye pass.
At 0.7 it cuts terrain pixels to ~49%. It is blunt (uniform blur) — which is
exactly what FFR avoids — but it is the win available **today** with no new
code. The default is 1.0; whether a lower Quest 1 default is wanted is isaac's
call, not changed here.

## 5. Recommendation

1. **Get the numbers.** Install run 34 and pull its log (commands below). Read
   the §2 fields for `OpaListBG`/`OpaListDarkBG`.
2. If terrain is pixel/ALU-bound (expected): pursue **§4.1 fp16 TEV behind a
   capability-gated setting**. That is the next code PR — but only after the
   logs confirm ALU, not texture bandwidth, is the cost, so the change is
   root-caused rather than guessed.
3. Interim: `vrRenderScale` is the lever for a playable build right now.
4. FFR (§4.2) is the fallback if the logs show ALU is not the lever; it is a
   larger Dawn job tied to the shared-image path.

Nothing here should be merged as a perf claim until it is measured on the
headset.

## 6. Hand-off: get the run-34 numbers (isaac runs these)

The run-34 APK is already unzipped at `ports\tpvr\apks\run34`. Install it, play
the spring for a minute, open the pause menu once, then pull the logs. Device
writes and reboots are yours to run; nothing below reboots.

```powershell
cd E:\Projects\quest1-root-project\tools\platform-tools
.\adb connect 192.168.1.95:5555
.\adb -s 192.168.1.95:5555 install -r (Get-ChildItem ..\..\ports\tpvr\apks\run34\*.apk | Select-Object -First 1).FullName
```

(If `adb connect` is refused, reconnect over USB first:
`.\adb -s 1PASH9A44Q9415 tcpip 5555`, then retry the connect.)

Play ~1 minute at the spring, open the pause menu once, then:

```powershell
cd E:\Projects\quest1-root-project\tools\platform-tools
.\adb -s 192.168.1.95:5555 shell su -c 'cp -r /data/data/com.joeyaw.tpvr/files/logs /sdcard/tpvr-logs-run34'
.\adb -s 192.168.1.95:5555 pull /sdcard/tpvr-logs-run34 ..\..\ports\tpvr\logs\run34
```

Then share `ports\tpvr\logs\run34`; the lines that matter are `[perfdiag] list
OpaListBG ...`, `[perfdiag] list OpaListDarkBG ...`, `[gpuprof-split]`, and the
`[passdiag]` eye-pass dump. Those pick the fix in §2's decision tree.
