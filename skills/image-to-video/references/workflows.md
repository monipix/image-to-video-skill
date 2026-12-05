# Monipix Image to Video — Specialized Workflows

## 1. Single-Image Cinematography

1. Call `upload_animation_frame` with the starting photo.
2. Choose one clean `camera_motion` (`push_in`, `orbit`, `parallax`, `drone_pullback`, `handheld`, `pan_left`, `pan_right`, `tilt_up`, or `static`) and match `motion_intensity` (`subtle` for portraits/products, `moderate` for landscapes, `dynamic` for action).
3. Default to `seedance-2-fast` for fast, low-credit 5s clips with native audio, `kling-4` for physical realism, or `grok-imagine-1-5-lite` for the lowest-credit drafts.

## 2. Start-to-End Keyframe Interpolation

1. Call `upload_animation_frame` twice to obtain both `start_image_url` and `end_image_url`.
2. Select `model: "seedance-2-5"` (480p–4K) or `"seedance-2-5-flash"` (480p/720p), the two models supporting dual-keyframe interpolation.
3. Describe the intermediate motion smoothly connecting the two frames without sudden scene cuts.
