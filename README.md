# MuslimKidsLearningApp (fixed, fresh Flutter skeleton)

This is a fresh Flutter project skeleton prepared to be compatible with
modern Flutter (V2+) and Android Gradle embedding. It includes:

- `lib/main.dart` — placeholder app entry (replace with your app code)
- `pubspec.yaml` — with common dependencies (edit as needed)
- `assets/` — placeholder assets folder
- `.github/workflows/flutter_apk_build.yml` — GitHub Actions workflow to build APK and upload as artifact
- `README.md` — this file

**How to use**
1. Unzip and open the folder in terminal/VS Code.
2. Replace `lib/` with your actual app code (copy your `lib/`, `assets/`, and `pubspec.yaml` if you have one).
3. Run `flutter pub get`.
4. Test locally: `flutter build apk --release`.
5. Initialize git and push to your GitHub repo. Actions will run on push to `main`.
