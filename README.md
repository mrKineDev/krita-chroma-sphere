# krita-chroma-sphere
Chroma Sphere 3D

An interactive 3D lighting, material, and color harmony reference docker for Krita 5. Sample lit, shaded, and reflected colors directly from a real-time 3D reference shape onto your active brush.
Top Bar & 3D Viewport

    Left-Click / Drag on Shape: Sample any lit, shaded, or reflected pixel directly to Krita's active foreground brush color.
    Right-Click / Drag on Shape: Rotate the 3D key light direction in real time.
    Shape Selector: Switch between Sphere, Torus, Bevel Pillow, and Faceted Gem to study curved, concave, and planar light transitions.
    Val (Greyscale Value Check): Toggle perceptual luminance mode (Rec. 709) to inspect pure light-and-dark value hierarchy without altering your underlying colors.
    Dynamic Resizing: Resize the docker width or height to scale the 3D viewport automatically.

Sampled Swatch History Strip

    The 7 swatches directly below the 3D viewport automatically record the last 7 colors picked off the rendered shape.
    Click any swatch in the strip to load that exact tone into Krita's foreground brush without changing your 3D reference base color.

Tabs & Controls

    Color Tab: Adjust the base material Hue (H), Saturation (S), and Brightness (B) using sliders or exact integer spinboxes. Uncheck Sync Base Color from Canvas to lock your 3D reference material while freely eyedroppering shaded colors off your canvas.
    Material Tab:
        Rough & Metal: Adjust surface finish from matte clay to glossy dielectric or base-tinted metallic reflections.
        Falloff: Blend a customizable 3-stop angle-of-incidence color ramp (Terminator, Midtone, Direct) to simulate subsurface scattering (SSS) or stylized color shifts.
        Toon & Steps: Enable discrete cel-shaded lighting bands (2 to 8 steps) with crisp specular and rim highlights.
    Light Tab:
        Key & Soft: Adjust key light intensity (up to 300% for intense daylight), pick light color, or check Soft for wide studio umbrella/softbox diffusion.
        Amb: Control ambient shadow fill brightness and color.
        Fill: Toggle a secondary fill light mirrored opposite the key light.
        Rim & Angle: Toggle a 360-degree grazing rim light with adjustable angle, intensity, and color (tip: set Angle near 90° to simulate ground bounce light).
    Contrast Tab: Preview Low, Medium, and High contrast color harmonies derived from your current base color and click any swatch to apply it.

Scene Presets

    Click + next to the preset dropdown to save your current base color, material finish, toon settings, falloff ramp, and full lighting rig to presets.json.
    Click - to delete any custom preset.
<img width="403" height="513" alt="Screenshot 2026-12-08 105519" src="https://github.com/user-attachments/assets/157cf01c-7b31-4504-9794-972e9f2ff7c0" />
<img width="405" height="517" alt="Screenshot 2026-12-08 105507" src="https://github.com/user-attachments/assets/37218cc9-1486-4e7d-8d49-7f564be64a37" />
<img width="406" height="515" alt="Screenshot 2026-12-08 105446" src="https://github.com/user-attachments/assets/79c671dc-d15c-4057-9392-5612f6adcb58" />
<img width="402" height="515" alt="Screenshot 2026-12-08 105426" src="https://github.com/user-attachments/assets/add41d69-27a2-45cf-83f8-fa8b465e1e57" />
<img width="406" height="516" alt="Screenshot 2026-12-08 105345" src="https://github.com/user-attachments/assets/70ef8462-06dc-485e-9ffa-2893848a960e" />
<img width="404" height="512" alt="Screenshot 2026-12-08 105325" src="https://github.com/user-attachments/assets/5a79775f-2014-4423-9413-ce39c9d3241e" />
<img width="405" height="514" alt="Screenshot 2026-12-08 105159" src="https://github.com/user-attachments/assets/df9f52b5-b25f-4a26-aa4c-103d2b485e7b" />
<img width="404" height="516" alt="Screenshot 2026-12-08 105106" src="https://github.com/user-attachments/assets/02ce873f-8af2-45d9-91e6-0837f3445cb9" />
<img width="407" height="517" alt="Screenshot 2026-12-08 105031" src="https://github.com/user-attachments/assets/de72077c-3423-4c86-a1e6-f41790a39b11" />
