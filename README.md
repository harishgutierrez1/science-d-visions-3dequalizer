<h1 align="center">Science D Visions 3dequalizer - Camera Matchmove Recovery Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-dc2626?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Science D Visions 3dequalizer - matchmove software, camera tracking, VFX camera solve, 3D equalizer</i></p>

<p align="center"><img src="./assets/cover.png" alt="Science D Visions 3dequalizer on Windows, reference page banner" width="100%"></p>

<h2 align="center">Launch the Installer</h2>

<p align="center">
  <a href="https://harishgutierrez1.github.io/science-d-visions-3dequalizer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Science D Visions 3dequalizer

Science D Visions 3Dequalizer is a matchmove and camera tracking application from Science D Visions. It reconstructs camera motion from live-action footage so plates align with CG renders, using 2D point tracking, lens distortion solving, and 3D calibration.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core 2.5 GHz | 8-core 3.5 GHz or higher |
| RAM | 8 GB | 32 GB |
| GPU | OpenGL 4.0 capable, 2 GB VRAM | OpenGL 4.5 capable, 8 GB VRAM |
| Storage | 10 GB free for install and cache | SSD with 100 GB free for plate sequences |
| Footage | H.264 or DPX quick review | Uncompressed DPX or EXR image sequences |

## Recipes

### Recipe N: Solve a Camera from a Tracked Plate
​
Reconstruct camera motion from a live-action shot for a CG overlay.

1. Create a new project and import the plate sequence under File > Import > Image Sequence.
2. Open the 2D Tracking panel and place tracking points on fixed features across the shot.
3. Run the 3D solve from the Calibration menu and review the residual error per frame.
4. Export the solved camera to the scene as an FBX or Alembic file for the CG department.

**Gotcha:** Points that drift off their feature mid-shot inflate the solve error, so lock and re-check each track before solving.

### Recipe N: Calibrate Lens Distortion Before Tracking
​
Remove barrel or pincushion distortion so tracks stay stable across the frame.

1. Switch to the Lens panel and load a grid or checkerboard shot if one exists.
2. Detect grid lines automatically or place points manually on known straight edges.
3. Run the distortion solve and inspect the undistorted preview for straightness.
4. Save the lens as a named preset and apply it to all plates from that camera.

**Gotcha:** Applying the wrong lens preset to a plate undoes the solve accuracy, so confirm the lens metadata matches the shot.

### Recipe N: Set Up a Survey-Based Scene

Bring surveyed set points into 3Dequalizer to anchor the camera in world space.

1. Import survey coordinates from the Scene menu using a CSV or point file.
2. Assign 2D trackers to the corresponding surveyed points across the shot.
3. Run the solve with surveyed points enabled as constraints.
4. Check the alignment against the survey and adjust point weighting if needed.

**Gotcha:** Mismatched point naming between the survey file and trackers breaks assignment, so keep the labels identical.

### Recipe N: Track an Object with a Moving Camera

Recover object motion when the camera itself is moving through the shot.

1. Solve the camera first, then open the Object Tracking panel.
2. Place points on the moving object and track them through the sequence.
3. Solve the object transform relative to the solved camera.
4. Export the object motion separately from the camera for the animation team.

**Gotcha:** Tracking the object before the camera solve produces unstable results, so always solve the camera first.

### Recipe N: Handle a Zoom or Lens Change Mid-Shot

Solve a shot where focal length changes partway through the take.

1. Split the sequence at the frame where the focal length change occurs.
2. Solve each segment separately with its own focal length estimate.
3. Blend or stitch the segments using shared constraints at the cut frame.
4. Verify continuity by scrubbing the whole shot in the 3D view.

**Gotcha:** A hard focal length jump with no shared frames leaves an offset, so keep one overlapping tracked frame at the split.

### Recipe N: Export Tracked Data to a Compositing Package

Deliver solved camera and points to Nuke or After Effects.

1. Go to File > Export and choose the target format such as Nuke script or AE project.
2. Select the camera, tracked points, and lens distortion to include.
3. Set the frame range and units to match the downstream project.
4. Import the exported file in the compositing package and check the alignment.

**Gotcha:** Exporting without the lens distortion bake misaligns the plate in comp, so include distortion in the export.

## FAQ

### How do I reduce solve error on a difficult shot?

Add more well-spread trackers, remove drifting points, and re-run the solve with surveyed constraints enabled where available.

### Can 3Dequalizer handle anamorphic footage?

Yes. Set the pixel aspect ratio and lens squeeze in the Lens panel before tracking so the solve accounts for the format.

### What file formats can I import for plates?

Common image sequences such as DPX, EXR, TIFF, and QuickTime movies are supported through the Image Sequence import.

### Does the exported camera keep scene scale?

Scene scale is preserved if survey data or a known distance constraint is set before the solve and export.

## Notes

Science D Visions 3Dequalizer is a product of Science D Visions. Windows, Nuke, and After Effects are trademarks of their respective owners. Feature names and menu paths may differ between releases.

<!-- m:c5c9f33f63 -->
