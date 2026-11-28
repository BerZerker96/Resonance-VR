# Patches for 0.9.9-alpha

Two small fixes against `ResonanceVR-0.9.9-alpha-source.zip`. Apply from the source root:

    git apply patches/0001-dof-keep-pass-alive-in-cutscenes.patch
    git apply patches/0002-nudge-window-so-the-game-resizes-its-swap-chain.patch

## 0001 - crash when a cutscene starts (`depth_of_field = cutscenes` / `off`)

`H_DofPass` sets the blur amount (`params+0xC`) to 0 so the game skips its depth-of-field passes. At 0 the game takes its
no-DOF path and **frees the DOF render targets**. When a new regime starts (a cutscene) another pass still expects them,
reads the freed handle (-1) and the game dies with an access violation reading `0xFFFFFFFFFFFFFFFF` at `Resonance.exe+15e5a3d`
(link date `6ab398c0`, caller `exe+168bed0` passing `[view+0x8f0]`). Without the mod the game never crashes there.

The patch passes 0.1 % of the game's amount (floor 1e-5) instead of 0, so the pass and its targets stay alive and consistent
while the blur it draws is not visible. Workaround without the patch: `depth_of_field = game`.

How it was found: every other camera feature was switched off one by one in the OpenXR Simulator while advancing the game
past a cutscene start; only `depth_of_field = cutscenes` reproduced the crash.

## 0002 - squeezed picture with the game's DLSS on

`ResolutionGameSizeMismatch` (fires after 90 frames when the game draws at another size than the swap chain) stops forcing
the size and calls `SetWindowPos` with the game's size. If the window already has that size no `WM_SIZE` is sent, the game
never calls `ResizeBuffers`, and the swap chain stays at the eye size while the 3D is drawn at the grown size. With DLSS the
final image is then made at the swap chain's size and comes out with the wrong aspect. Whether the game resizes on its own
first is a race (about 14 s after start), so it did not always happen.

The patch gives the game a real size change (2 px, then back, from a short-lived thread) when the window already has the game's
size, so the game runs its own resize path and the swap chain, targets and output end up the same size.

How it was verified: with the trigger shortened (150 frames) the old code kept a 1280x1400 swap chain next to a 1590x1606
game for the whole run; with the patch the log shows `nudged by 2 px` and the sizes match from then on. The same line showed
up in a real headset session (synchronized mode, DLSS) that then ran 235 s without a crash or a size mismatch.
