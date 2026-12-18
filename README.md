# Browser-Local Photo Privacy & Canvas Optimization Guide

Technical notes and reference links for **100% client-side HTML5 Canvas image privacy**—redacting faces, eyes, text, and license plates while automatically stripping embedded smartphone EXIF and GPS metadata with zero server uploads.

**Live Browser-Local Suite:** [Blur Faces in Photos Online](https://blurfacesinphotos.com/)

---

## Why HTML5 Canvas Redaction Protects Privacy

1. **Zero cloud transmission:** Decoding images via `URL.createObjectURL()` and drawing into an in-memory `<canvas>` keeps sensitive portraits, ID scans, and documents strictly inside local browser RAM.
2. **Automatic EXIF & GPS scrubbing:** Exporting a fresh pixel buffer via `canvas.toBlob()` strips camera model tags, capture timestamps, and GPS coordinates automatically.
3. **Irreversible pixel overwriting:** Solid black censor bars and high-radius pixelation overwrite original pixel values permanently before saving.

---

## Browser-Local Privacy & Photo Utilities

- **Face & Identity Redaction:** [Blur Faces in Photos](https://blurfacesinphotos.com/) · [Blur Eyes & Black Censor Bar](https://blurfacesinphotos.com/blur-eyes) · [Pixelate Face](https://blurfacesinphotos.com/pixelate-face) · [Censor Photo](https://blurfacesinphotos.com/censor-photo)
- **Scene & Document Masking:** [Blur Background](https://blurfacesinphotos.com/blur-background) · [Blur Text in Image](https://blurfacesinphotos.com/blur-text) · [Blur License Plate](https://blurfacesinphotos.com/blur-license-plate) · [Remove EXIF Data](https://blurfacesinphotos.com/remove-exif)
- **Optimization & Protection:** [Compress Image Online](https://blurfacesinphotos.com/compress-image) · [PNG / JPG / WebP Image Converter](https://blurfacesinphotos.com/image-converter) · [Resize Image](https://blurfacesinphotos.com/resize-image) · [Crop Image](https://blurfacesinphotos.com/crop-image) · [Add Custom Photo Watermark](https://blurfacesinphotos.com/add-watermark)
