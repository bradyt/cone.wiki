
# A few notes on setting up an environment for cone development

- go do the flutter install
  - which includes:
    - install flutter
    - install android studio (see android docs if you want to avoid)
    - install an emulator (optional)
      - which includes:
        - some confusing avd stuff
- go to cone directory and try `flutter build apk`
- if your computer has plenty of CPU and RAM, you can probably use an
  Android emulator, otherwise, try
  - enable adb on your device
  - either use a USB, or get the ip address of your phone and do `adb
    connect <ip-address>:5555`
- `flutter run`


# AndroidX headaches:

  - if you want to avoid androidx, make sure none of the pub packages
    you need are versions after _they_ migrated to androidx
  - if you want to migrate to androidx, maybe make a branch to
    experiment, and open Android Studio in the subdirectory `android/`
    and select "migrate to androidx" or whatever


# Notes on pushing new version to fdroid

- run fdroid executable from git
- fetch upstream, merge master
- update fdroiddata/metadata/info.tangential.cone.yml
- https://gitlab.com/fdroid/fdroiddata/blob/master/CONTRIBUTING.md#building-it
