# iOS Pan Gesture

Drag a folder onto a trash can: a small UIKit example of `UIPanGestureRecognizer`.

![Swift](https://img.shields.io/badge/Swift-5-F05138) ![iOS](https://img.shields.io/badge/iOS-12.2%2B-000000) ![UI](https://img.shields.io/badge/UI-UIKit-2396F3)

## How it works

| Gesture state | What happens |
| --- | --- |
| `.began`, `.changed` | The folder follows the finger |
| `.ended` over the trash | The folder fades out |
| `.ended` anywhere else | The folder animates back to where it started |

The translation is reset after every update, so each callback moves the view only by the latest change:

```swift
let translation = sender.translation(in: view)
view.center = CGPoint(x: view.center.x + translation.x, y: view.center.y + translation.y)
sender.setTranslation(.zero, in: view)
```

`frame.intersects(_:)` detects the drop.

## Getting started

```bash
git clone https://github.com/m7amdelbana/IOSUIPanGesture.git
cd IOSUIPanGesture
open "UIPanGesture.xcodeproj"
```

Pick a simulator and press **⌘R**. To run on a device, choose your own team under **Signing & Capabilities**. All of the logic is in `UIPanGesture/ViewController.swift`.

> Written in 2019 as a learning sample. Some APIs and dependencies have newer versions today.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
