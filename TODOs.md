
## TODO soon

- [ ] set up very simple parsing to get account name completion from a
      dedicated file
- [ ] try to extend the method of file_picker for our uses
- [ ] improve the addition of rows UI

## TODO later

- [ ] add some tests
- [ ] add linting workflow suggestions
- [ ] improve selection of currencies, so users can search if they're
      not sure the three letter code, for example Mexican Peso is MXN.
- [ ] try suggestion widget
- [ ] add parser code
- [ ] dropdown picker for account names
- [ ] continue efforts on user configurability of ledger location
- [ ] add notes on how to add a language to localizations
- currency issues
  - [ ] make widget resize to that of contained text
  - [ ] qwerty option
  - [ ] decimal separator
  - [ ] combined amount and currency field
  - [ ] transpose amount and currency fields
    - [x] in settings
    - [ ] automatically based on symbol vs name
    - [ ] with drag and drop
    - [ ] with an option in data entry UI
- [ ] maybe try https://pub.dev/packages/currency_icons or https://pub.dev/packages/country_icons
- [ ] add tests
- [ ] start an ios branch
- [ ] research if there's better logging idioms than `print`
      - some idiomatic might be described at https://medium.com/flutter-community/debugprint-and-the-power-of-hiding-and-customizing-your-logs-in-dart-86881df05929
- [ ] research how fastlane might benefit project in early stages
- [ ] work on cli, to make working on parser easier
- [ ] allow user to make templates for faster data entry of common purchases
- [ ] add localization for Chinese, Russian, as desire is raised

## partially done

- [ ] clean up code in add transaction form

## DONE (or partially done) but not yet on master

- [x] update details of project to that of current `flutter create`
      template
- [x] migrate to androidx
- [x] clarify issue with androix and url_launcher, confirm if
      reproducible on other machines. ideal might be if tested in a
      docker image for reproducibility.
      https://github.com/flutter/flutter/issues/28813
- [ ] refactor repo to contain flutter project, cli project, file
      parsing project. ensure this refactoring is compatible with
      f-droid, package managers, etc.
- [ ] work on parser
- [x] parse account directives
- [x] add es_MX localization

## DONE but not yet on fdroid

- [x] make default currency configurable

## rebasing

- [x] add pubspec.lock
- [x] ios files
- [x] migrate to androidx
- [x] new flutter create
- [x] remove version constraints
- [x] switch permission package
- [x] android suggests updating gradle
