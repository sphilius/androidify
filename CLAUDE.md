# Androidify - Project Documentation for Claude Code

## Project Overview

**Androidify on Android** is an open-source, production-grade Android application that rebuilds the classic Android bot maker using modern Google technologies. It enables users to create custom Android bot avatars using AI-powered image generation (Imagen) and text generation (Gemini). The app demonstrates best practices for building AI-driven Android experiences with Jetpack Compose, Firebase AI Logic SDK, CameraX, and Navigation 3.

**Repository:** Google Android open-source project
**License:** Apache License 2.0
**Status:** Beta/Active Development
**Target:** Android developers learning AI integration and modern Compose development

## Core Purpose & Features

### Primary Objectives
1. **Educational Reference**: Demonstrate how to build production-quality AI-driven Android apps using Google's latest technologies
2. **User Experience**: Allow users to create customized Android bot avatars through an intuitive camera-based flow
3. **Technology Showcase**: Implement best practices with Jetpack Compose, Gemini API, Imagen models, and CameraX

### Main Features Implemented
- **Camera Capture**: Advanced CameraX integration with rear camera support, zoom controls, tap-to-focus, and ML Kit pose detection
- **Bot Customization**: Color picker for customizing Android bot appearance
- **AI Generation**: Text prompts sent to Gemini API (with on-device Gemini Nano fallback) and image generation via Imagen
- **Results Display**: Beautiful result presentation with flippable cards, animations, and sharing capabilities
- **Navigation**: Single-activity Compose app with Navigation 3 routing
- **Remote Configuration**: Firebase Remote Config for feature flags and A/B testing
- **Error Handling**: Comprehensive error management with Crashlytics integration
- **Adaptive UI**: Responsive design supporting phones and tablets

## Architecture & Technical Stack

### Architecture Pattern
- **Multi-Module Architecture**: 11 Gradle modules with clear separation of concerns
  - 1 App module (entry point)
  - 4 Feature modules (home, camera, creation, results)
  - 4 Core modules (network, theme, util, testing)
  - 1 Data module (repositories and business logic)
  - 1 Benchmark module
  - Root build configuration

### Tech Stack
| Layer | Technology |
|-------|-----------|
| UI Framework | Jetpack Compose 2025.05.00 |
| Navigation | Navigation 3 (latest) |
| AI Services | Gemini API, Imagen model (via Firebase AI Logic SDK) |
| Camera | CameraX 1.5.0-SNAPSHOT with ML Kit 18.0.0-beta5 |
| Dependency Injection | Hilt 2.56.2 |
| State Management | ViewModel, Coroutines |
| Backend Integration | Firebase (Vertex AI, Remote Config, Crashlytics, AppCheck) |
| Image Loading | Coil 3.2.0 |
| Video Playback | Media3 1.6.1 |
| Code Quality | Spotless (auto-formatting), Lint, Robolectric tests |
| CI/CD | GitHub Actions with emulator tests |
| Build System | Gradle 8.x with Kotlin DSL (.kts files) |

### Key Dependencies
- **Kotlin:** 2.1.20 with Compose compiler
- **Android Gradle Plugin:** 8.9.1
- **Min SDK:** 26 | Target SDK: 36
- **Java Version:** 17

## What's Been Accomplished

### Recent Work (Past 10 commits)
1. **Animated Zoom Controls** (PR #8 - Latest)
   - Added easing animations to zoom button controls
   - Improved visual feedback for zoom interactions
   - Updated camera screenshot tests

2. **Viewfinder Configuration Fixes** (PR #7)
   - Fixed configuration change handling for camera preview
   - Replaced workarounds with proper solutions
   - Improved stability on device rotations

3. **Backstack Navigation** (PR #6)
   - Implemented proper back stack handling for camera navigation
   - Fixed navigation transitions between screens

4. **Dependency Updates** (PR #5)
   - Updated all major dependencies to latest versions
   - Improved compatibility with latest AGP and Gradle

5. **Tabletop Mode Fix** (PR #4)
   - Fixed blank camera preview when switching to tabletop mode
   - Addressed device form factor edge cases

6. **Test Infrastructure** (PR #3)
   - Implemented screenshot tests across features
   - Fixed instrumented test execution in CI/CD

### Completed Features
- ✅ Modern Compose UI with Material 3 theming
- ✅ Advanced CameraX with custom controls (zoom, tap-to-focus)
- ✅ AI text generation (Gemini with Nano fallback)
- ✅ AI image generation (Imagen model)
- ✅ Bot customization with color picker
- ✅ Results display with animations and sharing
- ✅ Firebase integration (Vertex AI, Remote Config, Crashlytics, AppCheck)
- ✅ Multi-device support (phones and tablets)
- ✅ Comprehensive testing (unit, instrumented, screenshot)
- ✅ CI/CD pipeline with automated testing
- ✅ Code quality tools (Spotless, Lint)
- ✅ Adaptive UI and responsive layouts

## Known Issues & Limitations

### Current Limitations
1. **Fine-Tuned Imagen Model Not Yet Available**
   - Currently using standard Imagen model
   - Results may not perfectly match classic Android bot aesthetic
   - Fine-tuned version promised for summer 2025

2. **Firebase Setup Required**
   - App requires `google-services.json` from Firebase project
   - Vertex AI, Remote Config, and AppCheck must be enabled
   - Not functional without proper Firebase configuration

3. **Emulator Testing**
   - Instrumented tests use x86 emulator (slower than physical devices)
   - Camera preview may have quirks on emulator

### What Hasn't Worked
- **Initial Camera Preview Issues**: Workarounds implemented, now fixed with proper solutions
- **Instrumented Test Flakiness**: Resolved by switching emulator architecture and optimization

## Module Dependencies & Structure

```
App Module (entry point)
├── Depends on: home, camera, creation, results features
├── Depends on: core modules (theme, network, util)
└── Manages: MainActivity, navigation setup, app initialization

Feature Modules (independent but coordinated)
├── feature:home (594 lines) - Home screen, About screen
├── feature:camera (CameraX + ML Kit) - Camera capture, pose detection
├── feature:creation (946 lines) - Bot customization, color picker
└── feature:results (433 lines) - Results display, sharing

Core Modules (shared infrastructure)
├── core:network (Firebase, Vertex AI, Remote Config)
├── core:theme (Material 3, custom components, animations)
├── core:util (helpers, graphics, layout utilities)
└── core:testing (test runners, mocks, fake repositories)

Data Module (business logic layer)
├── TextGenerationRepository - Gemini API integration
├── ImageGenerationRepository - Imagen integration
├── InternetConnectivityManager
└── ConfigProvider for feature flags
```

## Testing Coverage

### Test Infrastructure
- **Test Files:** 10+ test modules across features
- **Types:** Unit tests (JVM), Instrumented tests (device), Screenshot tests
- **Test Runner:** Custom `AndroidifyTestRunner` with Hilt support
- **Mocks:** Firebase, RemoteConfig, AI services

### Recent Test Improvements
- Screenshot tests for all major screens (home, camera, creation, results)
- Updated CameraScreenshotTest after camera changes
- CI/CD automatically runs all tests

## CI/CD Pipeline

**GitHub Actions Workflow** (`.github/workflows/build_and_test.yml`)

**Job 1: Build, Test, and Lint**
- Compile debug APK
- Run Spotless code formatting (auto-fixes + commits)
- Run screenshot test validation
- Execute unit tests
- Run lint checks
- Upload artifacts

**Job 2: Instrumentation Tests**
- Set up API level 26 emulator (x86)
- Build test APK
- Run connected tests
- Upload test reports

## Development Workflow

### Local Development
1. Clone repository: `git clone`
2. Create Firebase project and download `google-services.json`
3. Place JSON in `app/google-services.json`
4. Enable Vertex AI, Remote Config, and AppCheck in Firebase
5. Open in Android Studio (Koala or later)
6. Build and run: `gradlew assembleDebug`

### Build Commands
```bash
# Build debug APK
./gradlew assembleDebug

# Run all tests
./gradlew test

# Run screenshot tests
./gradlew validateDebugScreenshotTest

# Apply code formatting
./gradlew spotlessApply

# Build release APK
./gradlew assembleRelease
```

### Git Workflow
- Development on feature branches
- PRs require code review (all submissions reviewed)
- Automated CI checks must pass before merge
- Spotless auto-formatting applied to commits
- Uses conventional commit messages

## Next Steps & Roadmap

### High Priority (Next Sprint)
1. **Fine-Tuned Imagen Model Integration**
   - Await release of Androidify-specific fine-tuned model
   - Update image generation to use fine-tuned version
   - Improve output quality and Android bot aesthetic

2. **Performance Optimization**
   - Implement baseline profiles for faster app startup
   - Profile and optimize slow screens
   - Reduce memory footprint

### Medium Priority (Future Sprints)
1. **Enhanced Customization**
   - Additional bot styling options (poses, accessories)
   - More granular color customization
   - Pattern/texture options

2. **Social Features**
   - Share bot creations to social media with pre-configured text
   - Gallery of user-created bots (if backend added)
   - Collaborative bot creation

3. **Offline Support**
   - Cache previously generated results
   - Offline mode for viewing saved bots
   - Queue prompts for when connection returns

### Lower Priority (Later)
1. **Accessibility Improvements**
   - Voice input for bot creation
   - Screen reader optimization
   - High contrast theme option

2. **Platform Expansion**
   - Tablet-specific layouts (already partially implemented)
   - Foldable device support

3. **Analytics & Insights**
   - Track popular bot customizations
   - Monitor generation failure rates
   - User engagement metrics

## Known TODOs in Code

- Waiting on fine-tuned Imagen model release
- Possible improvements to camera animation smoothness
- Further CI/CD optimization (build time reduction)
- Additional edge case handling for device configurations

## Code Quality Standards

### Current Practices
- ✅ Automated code formatting (Spotless)
- ✅ Lint checks in CI/CD
- ✅ Screenshot tests for UI stability
- ✅ Unit tests for business logic
- ✅ Type-safe Kotlin with nullability checks
- ✅ Hilt dependency injection for testability
- ✅ Coroutines for async operations
- ✅ Proper error handling and logging

### Contribution Requirements
- Must pass all CI/CD checks
- Code formatting must be applied (Spotless)
- New features should include tests
- Google CLA required for contributions
- Follows Google's Open Source Community Guidelines

## Important Files

| File | Purpose |
|------|---------|
| `settings.gradle.kts` | Module configuration (11 modules) |
| `build.gradle.kts` | Root build configuration |
| `gradle/libs.versions.toml` | Centralized dependency versions (145+) |
| `app/build.gradle.kts` | App module specific configuration |
| `.github/workflows/build_and_test.yml` | CI/CD pipeline |
| `spotless/` | Code formatting rules |
| `core/network/src/main/res/xml/remote_config_defaults.xml` | Firebase Remote Config defaults |
| `app/google-services.json` | Firebase config (user-supplied) |

## Setup for Firebase (Required)

1. Create Firebase project at https://firebase.google.com
2. Enable Vertex AI in Firebase
3. Generate `google-services.json` and replace placeholder in `app/`
4. Enable AppCheck (recommended)
5. Configure Remote Config with settings from `remote_config_defaults.xml`
6. Optional: Set font name in `gradle.properties`:
   ```
   fontName="Roboto Flex"
   ```

## Performance Notes

### Build Optimization
- Gradle cache enabled
- Parallel builds enabled
- Configuration cache enabled
- 4GB heap allocated for Gradle daemon
- R class optimization enabled

### App Optimization
- Baseline profiles for faster startup (benchmark module)
- Image loading optimized with Coil
- Lazy composition in Compose
- Memory-efficient camera streaming

## Future Considerations

- **Scaling:** If user-generated bot gallery added, consider:
  - Backend API design
  - Image storage solution (Cloud Storage)
  - Database for metadata (Firestore)

- **Analytics:** Could integrate Firebase Analytics for:
  - Popular customizations
  - Conversion funnel tracking
  - Error rate monitoring

- **Monetization Options:** (if desired)
  - Premium customization packs
  - Custom model fine-tuning service
  - Subscription for advanced features

## Community & Support

- **License:** Apache 2.0 (permissive)
- **Contributions:** Open to community (CLA required)
- **Issues:** Track bugs and feature requests on GitHub
- **Blog Post:** Full technical deep-dive at Android Developers Blog (link in README)

---

**Last Updated:** 2025-11-16
**Branch:** `claude/add-project-documentation-01DSWxpv7iArAt41ipixWiqh`
**Latest Commit:** `0668a13` (Merge PR #8: Animated zoom buttons)

