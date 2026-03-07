# matcap-painter

Browser-based matcap painting tool with Three.js.

## Structure

```
index.html              # Entry point
js/
├── main.js             # App bootstrap
├── painter.js          # Canvas painting logic
├── brush.js            # Brush settings
├── layers.js           # Layer management
├── preview.js          # 3D preview with matcap
├── models.js           # 3D model loading
├── transform.js        # Model transform controls
├── matcap-picker.js    # Matcap texture selector
├── matcaps.js          # Matcap texture registry
├── color-chip.js       # Color palette
├── mode-controller.js  # Paint/view mode switching
├── toon-generator.js   # Toon shade generation
└── ui.js               # UI controls
assets/
├── matcaps/full/       # Full-res matcap PNGs
└── matcaps/thumb/      # Thumbnail JPGs
```

## Related Resources

- **Origin:** Migrated from `anju/web/matcap-painter`
