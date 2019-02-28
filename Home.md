Features add but waiting to make it into release (could be held up at fdroid, etc)

- [x] Set file location to `Documents/cone/.cone.ledger.txt`
- [x] Fix/improve field validation

Features implemented in other branches

- [x] view contents of ledger file
- [x] prompt for an editor to edit ledger file
  does not prompt, simple opens system's plain text editor

Features we hope to add soon (or notes on issues):

- [ ] the issue with flutter, androidx, etc, is becoming a bit
      difficult, so I'd like to explore reproducibility in Docker very
      soon.
- [ ] try Pierre's suggestions at
    https://gitlab.com/fdroid/fdroiddata/merge_requests/4533#note_145863735,
    "I recently discovered that pub get is not needed because build
    apk already calls it automatically (see !3644 (comment 145272571))
    so I think you can safely remove this line."
- [ ] try to reproduce issues with contributing, `simple_permissions`
  - much thanks to <redacted> for locating this issue
  - [ ] try nuking flutter's .pub-cache to see if reproducible
  - [ ] this could be related to flutter's instructions on how to use
        androidx, especially the message about no such files, or
        switching to `android/` directory
  - [ ] the solution may also be to use a different plugin
- [ ] try `fdroid build` to experiment with builds and project layouts
- [ ] create some dropdown or completion for inputting the account
      name in data entry form
  - [ ] parse ledger file enough to get account names for faster data
        entry
  - [ ] Try to create some convenient workflow for hacking on the
        ledger parser while using it both in the flutter app, and the
        cone cli.
          - I wonder if we can just build the cli with the flutter sdk
          - Or do we need to somehow share or split out the parser.
              - This might help
                https://www.dartlang.org/tools/pub/dependencies#dependency-sources
                https://www.dartlang.org/guides/libraries/create-library-packages
- [ ] add ability to add `account blah` directive to ledger file
- [ ] add logging to prevent print statements from being committed to
      history
  - Hmm, maybe good starting place:
    https://flutter.dev/docs/testing/debugging
- [ ] consider trying some dockerized flutter toolchain, to show
      reproducibility of builds
- [ ] Try to shorten the sequence of events in submitting to f-droid
      For example, can we test their build process, and potentially
      push verifiable images?
- [ ] When validating for a single posting, and it is not yet a
      virtual posting, offer to make it so
- [ ] allow user to set where ledger file is located, named
- [ ] consider tools like fastlane
- [ ] TAB key should go to next field, when entering data with
      physical keyboard
- [ ] reconsider the security of using ledger file in external private
      storage
      (`Android/data/info.tangential.cone/files/.cone.ledger.txt`).
      Idea was to allow Syncthing to sync this data, but then one
      shouldn't keep very private ledger information there. Perhaps
      default should be to write to private storage. Then what sort of
      export or sync options will be easiest to program, versus being
      accessible to many users.
- [ ] attempt to emulate many of the options and filters available in
      ledger-cli & co., so that it reinforces understanding of those
      tools
- [ ] update list of mobile apps to pta.org
- Another approach to accessing directories:
  https://pub.dartlang.org/documentation/flutter_android/latest/android_content/Context-class.html
- irc convo:
  - "I think it would be cool to build in some graphs to show how
      account balances have changed over time or track net worth"
  - "definitely"
  - "i have a bunch of expense tracking apps downloaded to phone, and
    i've seen things like this"
  - "Yeah, YNAB had it"
  - "I've read a little and you can use ledger w/ gnuplot to do it on
    your computer"

fdroid checkupdates I believe, not sure if some internal state picked up 1.0, though. Maybe you could switch to a v0.1 tag scheme, but I would propose to talk to BubuIIC or _hc for that first
