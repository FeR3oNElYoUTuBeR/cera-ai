# cera-ai

Source for the Cera AI Android app (Flutter).

The project travels as `project.zip` at the repo root. The workflow in
`.github/workflows/android-release.yml` unzips it, builds a release APK on
GitHub's runners, and attaches it to a release. The build is signed with the
debug key so it installs on a phone without a keystore in the repo.
