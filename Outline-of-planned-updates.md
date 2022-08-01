Plan may be to work on updating project from last release, so that
maintenance can be continued from last Android release, and recent
Flutter.

This may take some time to decide how to address multiple issues
preventing such an update, and the process of getting project to work
with recent Flutter.

May start notes here on what sort of commits will be planned, possibly
filling out motivation for each step.

- Add Makefile to conveniently satisfy linting by installing packages and updating version
- Update **/.pubspec.lock files after pub get
- Apply dart format --fix
- Apply lints
- Bump flutter_typeahead versions
- Recreate cone_android/android to satisfy v2 embedding
- Update shared preferences
