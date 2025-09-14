# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5prealpha2] - 2025-09-13

### Updated
- **Major Gradle upgrade**: Upgraded from Gradle 4.10 to Gradle 8.9
- **Android Gradle Plugin**: Updated from version 3.5.3 to 8.12.3
- **Android SDK versions**:
  - compileSdkVersion: 29 → 36 (Android 10 → Android 16)
  - targetSdkVersion: 29 → 36 (Android 10 → Android 16)
  - minSdkVersion: 14 → 21 (Android 4.0 → Android 5.0, required by NDK 28.x)
- **Java compatibility**: Updated to Java 17 (from implicit Java 8)
- **NDK version**: Explicitly set to version 28.2.13676358 with 16KB page size support
- **CMake optimizations**: Added architecture-specific compiler optimizations for ARMv8, ARMv7, x86_64, and x86

### Added
- **Namespace declaration**: Added explicit namespace "edu.cmu.pocketsphinx" for AGP 8.x compatibility
- **Java compile options**: Added explicit sourceCompatibility and targetCompatibility settings
- **Permission annotation**: Added @SuppressLint("MissingPermission") to AudioRecord usage

### Fixed
- **Task definition**: Modernized SWIG task definition from legacy `task swig` to `tasks.register('swig')` for Gradle 8.x compatibility
- **Task dependencies**: Updated task dependency declaration to use modern `tasks.named().configure{}` syntax
- **Lint errors**: Resolved AudioRecord permission-related lint errors
- **NDK configuration**: Removed deprecated ndk.dir from local.properties, now using explicit ndkVersion in build.gradle

### Removed
- **Deprecated settings**: Removed ndk.dir from local.properties (replaced by explicit ndkVersion)
- **Optional sdk.dir**: Removed sdk.dir from local.properties (now uses ANDROID_HOME environment variable)

### Technical Notes
- Build system now requires Java 17 or higher
- Minimum Android version increased to API 21 due to NDK requirements
- SWIG task updated to use modern Gradle task configuration API
- All builds now pass lint checks and compile successfully with latest toolchain

### Notes
- The version of PocketSphinx for this project should be the older one (commit #e40da77) for compatibility