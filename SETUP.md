
A few notes on setting up an environment for cone development

- go do the flutter install
  - which includes:
    - install flutter
    - install android-sdk
    - install android studio and let it install android-sdk for you
    - install an emulator
      - which includes:
        - some confusing avd stuff
- go to cone directory and try `flutter build apk`


- androidx headaches:
  - if you want to avoid androidx, make sure none of the pub packages
    you need are versions after _they_ migrated to androidx
  - if you want to migrate to androidx, maybe make a branch to
    experiment, and open Android Studio in the subdirectory `android/`
    and select "migrate to androidx" or whatever


If you get in any terrible issues with these setups, empty your tears
into a docker instance
