# Contributing to PixelBoard Pro

Thank you for your interest in contributing to **PixelBoard Pro**! Contributions, bug reports, device compatibility feedback, and pull requests are welcome.

## How to Contribute

1. **Fork the repository** on GitHub and create a new branch from `main`.
2. **Make your changes** cleanly in `pixelboard-patches/` or `website/`.
3. **Test locally:**
   - Run `./gradlew test` inside `pixelboard-patches/` to verify patch compilation and unit tests.
   - Optionally build and test an APK using `./build.sh -r input/gboard.apk`.
4. Open a Pull Request describing what you changed, why, and which Gboard version / Android device you tested on.

## Reporting Bugs & Feature Requests

- Open an issue at [GitHub Issues](https://github.com/instodia/PixelBoard-Pro/issues).
- Include your **Android version**, **device model**, **Gboard version**, and any relevant logs (`adb logcat`).

## License

By contributing, you agree that your contributions will be licensed under the **GNU General Public License v3.0 (GPLv3)** (see [LICENSE](LICENSE)).
