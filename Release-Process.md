Documenting here the release process

## Directives

* decisionengine and decisionengine_modules will have concurrent quarterly release series. Release series:
  * Have a change in major and/or minor version number 
  *  Include new features
  *  Have a dedicated branch in the repository
* Only bug fixes are ported to the release branch
* Bugfix releases will result in increased patch version number
* Bugfix releases of decisionengine and decisionengine_modules are independent
* Each time two release series are supported N and N-1
* Release version tags are 3 numbers separated by dots (major.minor.patch)
* Release series branches are the first 2 numbers of the included release versions, dot separated (major.minor)

## Making a new release

1. Add or edit the release notes in `doc/source/release_notes/`. There is one file per release series. 
    Release notes should include: name, date, a summary with what is new and important notes for operators or users, 
    list of GitHub issues resolved, list of commits
1. Before a release, the code should pass all the CI tests (code in the main repository should always do)
1. Tag the software in the current branch with the release version for a release candidate, e.g. 1.5.1.rc1
1. Build the distribution (RPMs) and the documentation (GitHub pages)
1. Test the release/candidate
    * Communicate that the release/candidate is ready for testing
    * The package should be installed in a clean host and should start correctly
    * Tests may take a few days
1. Get the release notes reviewed/approved
    * Send an email to the board to review/approve the release notes
1. Apply changes and iterate (from the beginning) if needed

1. Once the release notes are approved and the release passes the basic test cut the release: tag the software with the release version, e.g. 1.5.1, and cut the release as above
1. Advertise the new release
    * Send an email to the stakeholders' list to announce the release  

1. After a release has been cut, the release candidates tags can be removed


## Additional steps for a new release series

After cutting and testing the release candidates as described above in the master branch, during step 8, tag the new release series in master, e.g. 1.5.0, and branch the release series branch off that, e.g. 1.5. The release build can happen in either master or the release branch, which should be identical at this point.
