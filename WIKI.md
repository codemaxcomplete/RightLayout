# RightLayout Developer Wiki

This document serves as the central hub for architecture, component relationships, and contribution workflows.

## 📐 Architecture Overview
RightLayout is a native macOS application built with Swift and SwiftUI. It runs invisibly in the background, monitoring keyboard input, detecting wrong-layout typing in real-time, and applying instantaneous corrections using an on-device CoreML model.

### High-Level Design
- **Platform**: macOS 13.0+ (Ventura)
- **Language**: Swift 5.10+ (Strict Concurrency enabled)
- **Package Manager**: Swift Package Manager (SPM)
- **ML Framework**: CoreML (on-device, zero network requests)
- **Architecture Pattern**: Modular SPM with clear separation between `Engine`, `UI`, `Settings`, and `Tools`.

### Core Modules
| Module | Path | Responsibility |
|--------|------|----------------|
| `RightLayout` | `RightLayout/Sources/` | Core SwiftPM library containing all business logic |
| `├─ Engine` | `.../Engine/` | Correction pipeline, language detection, layout mapping, confidence routing |
| `├─ UI` | `.../UI/` | SwiftUI menu bar interface, settings windows, status indicators |
| `├─ Settings` | `.../Settings/` | UserDefaults persistence, behavior presets, personalization |
| `RightLayoutApp` | `RightLayout/AppEntry/` | Application entry point, lifecycle management, permission requests |
| `Tools/CoreMLTrainer` | `Tools/CoreMLTrainer/` | Python pipeline for training and exporting `.mlmodel` files |
| `Tools/NgramTrainer` | `Tools/NgramTrainer/` | Python scripts for generating n-gram frequency datasets |

## 🧩 Component Diagram
mermaid
graph TD
    User((User)) -->|Types| InputMonitor[Input Monitor / Event Tap]
    InputMonitor -->|Raw Keystrokes| Engine[Correction Engine]
    
    subgraph RightLayout Library
        Engine -->|Buffer & Tokenize| Tokenizer[Text Tokenizer]
        Tokenizer -->|Candidate String| CoreML[CoreML Classifier]
        CoreML -->|Language Probabilities| Confidence[Confidence Router]
        Tokenizer -->|Layout Mapping| LayoutMapper[Layout Mapper]
        Confidence -->|Decision| LayoutMapper
        LayoutMapper -->|Corrected Text| Replacer[Text Replacer]
        Replacer -->|Clipboard API / Accessibility| Output[Target App]
        
        Engine -.->|Logs & Verifier| Logger[Correction Logger]
        Logger -.->|Trains/Updates| Personalization[Personalization Engine]
        Personalization -.->|Undo Memory| Confidence
    end
    
    Output -->|Visible Text| User
    
    SettingsUI[SwiftUI Settings] -->|Read/Write| Personalization
    SettingsUI -->|Config| Engine
    
    CoreMLManager[CoreML Model Manager] -->|Loads .mlmodel| CoreML
    
    class User,Output fill:#f9f,stroke:#333,stroke-width:2px
    class Engine,CoreML,Confidence,Tokenizer,LayoutMapper,Replacer fill:#bbf,stroke:#333,stroke-width:2px
    class SettingsUI,Personalization,Logger fill:#dfd,stroke:#333,stroke-width:2px
```

### Data Flow
1. **Input Capture**: System event tap monitors keystrokes.
2. **Buffering**: Keystrokes are buffered into words/tokens.
3. **Detection**: CoreML classifier analyzes token character distribution to detect wrong layout.
4. **Mapping**: If confidence exceeds threshold, `LayoutMapper` translates characters to the target layout.
5. **Replacement**: Corrected text replaces original text via Accessibility API / clipboard restoration.
6. **Learning**: User undoes trigger personalization adjustments for future decisions.

## 🤝 Contribution Workflow
### 1. Getting Started
```bash
# Fork & Clone
git clone https://github.com/your-username/RightLayout.git
cd RightLayout

# Build & Test
swift build
swift test
```
**Requirements**: macOS 13+, Xcode 15+, Swift 5.9+

### 2. Development Setup
- Open `Package.swift` in Xcode, or use `VS Code` with Swift extension.
- The app requires **Accessibility Permissions** to run. Grant these in System Settings > Privacy & Security > Accessibility when prompted during development.
- Use `./rightlayout.sh` for release builds and local testing utilities.

### 3. Branching & PR Strategy
- `main` is protected. All changes go through Pull Requests.
- Create feature branches: `feature/add-german-support`, `fix/clipboard-race-condition`
- Run tests before pushing: `swift test`
- PRs should include:
  - Clear description of changes
  - Steps to reproduce/verify
  - Screenshots/GIFs for UI changes
  - Test coverage for engine logic

### 4. Adding a New Language
1. **Dataset Preparation**: Add raw typing data to `data/raw/` (follow existing format).
2. **Train N-grams**: Run `Tools/NgramTrainer/train_unigrams.py` and `train_ngrams.py`.
3. **Train CoreML Model**: Use `Tools/CoreMLTrainer/` Python pipeline to generate `.mlmodel`.
4. **Integrate**: Add language code to `Engine/LanguageDetection/SupportedLanguages.swift`.
5. **Test**: Add fuzzing & unit tests in `RightLayout/Tests/`.
6. **PR**: Submit with dataset, model, and engine updates.

### 5. Code Quality
- Enable **Strict Concurrency** (`Sendable` compliance required).
- Follow existing naming conventions.
- Comment complex confidence routing or layout mapping logic.
- Keep dependencies minimal (current project has zero external SPM dependencies).

### 6. Release Process
Maintainers handle releases via GitHub Actions:
- Trigger `Release` workflow manually or via version bump.
- Workflow builds `.pkg`, signs (if configured), creates GitHub tag, and publishes release.
- Release notes should be added to `releases/notes/vX.X.md`.

---
*Have questions? Open a [Discussion](https://github.com/chernistry/RightLayout/discussions) or check [CONTRIBUTING.md](CONTRIBUTING.md).*