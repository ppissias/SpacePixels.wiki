# 🌌 SpacePixels

SpacePixels is a fun, yet highly capable Java-based astrophotography and transient detection suite built for amateur astronomers. It provides a way to explore the dynamic data that is normally lost during the traditional image stacking process. Under the hood lies a very powerful detection engine designed to process FITS image sequences, plate-solve starry fields, and automatically detect moving targets like asteroids, comets, and other slow-moving objects.

Powered by the highly tuned **JTransientEngine**, SpacePixels utilizes temporal baseline stretching and mathematical Auto-Tuning to find faint targets that standard detection pipelines miss.

---

## 📑 Table of Contents
1. [Getting Started](#getting-started)
2. [Image Processing & Utilities](#image-processing--utilities)
3. [Plate Solving](#plate-solving)
4. [Transient & Asteroid Detection](#transient--asteroid-detection)
5. [The Auto-Tuner](#the-auto-tuner)
6. [HTML Reports & Output](#html-reports--output)

---

## 🚀 Getting Started

When you launch SpacePixels, the Main Application Panel serves as your command center. 

1. **Import FITS Files:** Load your sequence of FITS images into the main table.
2. **Review File Information:** The table displays your imported frames, indicating whether they are monochrome or color, and their plate-solving status.
3. **Select Frames:** You can click on individual frames or shift-click to select batches for specific operations (like blinking or auto-tuning).

---

## 🛠️ Image Processing & Utilities

SpacePixels includes a suite of batch-processing tools to prepare your raw data for transient detection and visualization.

* **Batch Convert to Mono:** If your camera shoots in color (debayered FITS), the detection engine requires monochrome data. Select this option to seamlessly batch-convert your entire sequence.
* **Batch Stretch:** Automatically applies histogram stretching algorithms to your sequence to pull faint details out of the background darkness. 
  * **Supported Algorithms:** You can select from multiple mathematical stretch algorithms (such as Auto-Stretch, Linear, Logarithmic, Asinh, etc.) to best suit your data's dynamic range.
  * **Full-Size Preview Navigation:** When adjusting your stretch factor and iterations, open the full-size preview. You can **use the left and right arrow keys** on your keyboard to rapidly flip through the sequence, ensuring your stretch settings look perfect across every frame before committing to the batch run.
* **Blink Images:** Select 3 or more images from your table and click **Blink**. SpacePixels will open a dedicated viewer and animate your frames. This is excellent for visually inspecting your data for passing satellites or evaluating tracking quality before running the detection engine.

---

## 🎯 Plate Solving

SpacePixels integrates with standard astrometry tools to determine the exact celestial coordinates of your images.

* **ASTAP Integration:** Fast, offline plate solving using your local ASTAP installation.
* **Astrometry.net (Online):** Cloud-based plate solving via the nova.astrometry.net API.
* **Show Solved Image:** Once an image is successfully solved, click this button to open an annotated view of your frame, detailing known stars and deep-sky objects.

---

## ☄️ Transient & Asteroid Detection

The core of SpacePixels is the **JTransientEngine**, an advanced tracking and linking pipeline.

### Standard Detection Options
* **Detect Objects (Single Image):** Runs the `SourceExtractor` on a single highlighted frame. This opens the Detection Sequence Frame.
  * **Pro-Tip (Arrow Key Navigation):** Once this window is open, you don't need to close it to test other images! Simply **use the left and right arrow keys** to seamlessly navigate forward and backward through your imported sequence, applying your current detection settings to each frame on the fly.
* **Detect Objects (Entire Set):** Runs the full multi-frame Track Linker pipeline across all imported monochrome images. It links moving objects frame-by-frame, filtering out stationary stars and hot pixels to find real asteroids.

### 🐢 Detect Slow Movers (Iterative Pipeline)
This is SpacePixels' most advanced detection feature. Extremely slow-moving objects often move less than a single pixel between consecutive frames, causing standard engines to mistakenly filter them out as "stationary stars."

When you click **Detect Slow Movers (Iterative)**, SpacePixels applies **Temporal Baseline Stretching**:
1. It runs multiple detection passes over your data using sub-samples of maximally spaced frames (e.g., 5 frames, then 10 frames, then 15 frames).
2. By maximizing the time gap between analyzed frames, a microscopic 0.2px movement becomes a massive, easily detectable 3.0px jump.
3. The results are automatically exported into separate folders (e.g., `5_frames`, `10_frames`) inside a master directory, allowing you to easily compare baselines and find exceptionally slow targets.

---

## ⚙️ The Auto-Tuner

Because atmospheric seeing, moonlight, and mount tracking error change every single night, hardcoding detection settings is impossible. SpacePixels features a mathematical **Auto-Tuner** that evaluates your exact sky conditions and optimizes the engine parameters.

### How it Works
1. Select at least 5 representative frames from your table (or let the app default to the middle 5 frames).
2. Open the **Detection Configuration Panel** and click **Auto-Tune Settings**.
3. The engine performs a parameter sweep (the "Elbow Method"), testing dozens of combinations to find the exact threshold where background noise drops off and true stable stars remain.
4. It then physically measures the atmospheric star wobble and optical elongation of your specific frames to set the Kinematic tracking filters.

### Configurable Constraints
Power users can adjust the strictness of the Auto-Tuner in the Configuration Panel:
* **Search Radius:** How far (in pixels) the tuner looks to link stars. Lower this (e.g., `4.0`) for perfectly registered/aligned images.
* **Max Transient Ratio:** The maximum allowable noise. Set to `0.05` to ensure the tuner only selects settings that yield 95% pure stars.
* **Min Jitter Floor & Safety Multipliers:** Prevents the engine from suffocating faint stars on nights with exceptionally good seeing.

### Manual Configuration
If you prefer total control, the Configuration Panel allows you to manually tweak:
* **Source Extraction:** Detection sigmas, min pixels, and edge margins.
* **Track Linking:** Max jump velocities, morphological size ratios, and prediction line tolerances.
* **Quality Control:** Sigma clipping to automatically reject frames ruined by passing clouds.
* **Visualization:** Adjust the padding, streak line length, and stretch intensity of the exported GIFs.

*Tip: Use the **Preview Tuning Mask** button to overlay a visual representation of exactly what the engine considers a "star" versus "background sky" on your current frame.*

---

## 📊 HTML Reports & Output

SpacePixels features a massive **Safety Valve**. If you accidentally configure the engine too aggressively and it detects thousands of random noise tracks, the app will pause and warn you before attempting to generate the report, saving your hard drive from thrashing.

When a pipeline completes successfully, SpacePixels generates a comprehensive output folder containing:
1.  **HTML Detection Report:** A highly readable web page summarizing the telemetry (frames analyzed, total targets, pipeline time).
2.  **Object-Centric GIFs:** An animated, cropped GIF of the target stabilized in the center of the frame.
3.  **Star-Centric GIFs:** An animated GIF showing the target moving relative to the stationary background stars.
4.  **Annotated Streak Lines:** High-contrast images showing the exact calculated trajectory vector of the target.