Features add but waiting to make it into release (could be held up at fdroid, etc)

- [x] Set file location to `Documents/cone/.cone.ledger.txt`
- [x] Fix/improve field validation

Features I hope to add soon (or notes on issues):

- [ ] add logging to prevent print statements from being committed to history
  - Hmm, maybe good starting place: https://flutter.dev/docs/testing/debugging
- [ ] create some dropdown or completion for inputting the account name in data entry form
- [ ] When validating for a single posting, and it is not yet a virtual posting, offer to make it so
- [ ] view contents of ledger file
- [ ] prompt for an editor to edit ledger file
- [ ] allow user to set where ledger file is located, named
- [ ] parse ledger file enough to get account names for faster data entry
- [ ] add ability to add `account blah` directive to ledger file
- [ ] reconsider the security of using ledger file in external private storage (`Android/data/info.tangential.cone/files/.cone.ledger.txt`). Idea was to allow Syncthing to sync this data, but then one shouldn't keep very private ledger information there. Perhaps default should be to write to private storage. Then what sort of export or sync options will be easiest to program, versus being accessible to many users.
- Another approach to accessing directories: https://pub.dartlang.org/documentation/flutter_android/latest/android_content/Context-class.html
