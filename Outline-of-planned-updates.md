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
- Remove usage of flutter_typeahead's closeSuggestionBoxControllers
- Update flutter_typeahead bounds from ^4.0.0 to ^5.0.0, to fix null check errors
- Switch from -a java to -a kotlin
- Remove `always_specify_types` from cone_android
- Try to switch from flutter_typeahead to Autocomplete
- Try to convert uri_picker to use `file_picker_writable` and `file_chooser`
