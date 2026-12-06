<p align="center"><a href="https://izzetemre.github.io/face-detector/"><img src="install.svg" alt="Install in TheMachine" width="260" height="52"></a></p>

# Face detector

Detects human faces in camera images. It finds faces; it does not recognize who they are.

A plugin for the TheMachine smart camera app.

## Install

Tap the button above on your phone. Or open TheMachine, go to Plugins, New plugin, and paste this link:

```
https://github.com/izzetemre/face-detector
```

The app shows what the plugin detects, its size and license before it downloads the model.

## Files

| File | Size | |
|---|---|---|
| `plugin.json` | | Plugin manifest |
| `model.tflite` | 14.1 MB | SHA-256 `0264e21bcb875ba1…` |

## Notes

- Preview release. It has not been tested for long periods on real devices; accuracy on your camera may differ.
- Faces can be personal data in many countries. Follow the rules where you use it.
- Small, distant and turned-away faces are often missed.
- The model is an Ultralytics YOLO model, licensed under AGPL-3.0.

## License

AGPL-3.0, see [LICENSE](LICENSE).
