Our pre-release freeze phase has three steps:
Soft Freeze:
- The implementation of new feature development has come to an end.
- Open commits continue in order to deal with broken code (old and new).
- Open commits also continue for all doc work, including test and example codes.

--> Triggers the following actions:
Collect Release Notes (RNs).
Review and fix "Public ESMF Methods Not Tested".
 
Hard Freeze:
- No more open commits. All commits require prior email to the esmf_core list.
- Focus is 100% on getting the code and documentation stable for the release.

--> Triggers the following actions:
Prepare API change spreadsheet.
Collect Known Bugs (KBs) (at same time review notes for all test platforms on nightly report table)
Handing out the hard-freeze tag to application collaborators for sanity testing. This would cover unexpected build or run failures, and bit-for-bit changes.
 
Tag Freeze:
- We expect no more commits before the release goes out.
- The release tag is placed on the HEAD of TRUNK.
- Silverio changes the test scripts to start using the release tag and starts collecting the reports for the supported platforms table.

--> Triggers the following actions:
Python interface (ESMP/ESMPy) needs to be tagged, and Silverio starts using this tag in the Python API test scripts.
UTCs need to be tagged, and Silverio starts using this tag in the test scripts.
EDs need to be tagged, and Silverio starts using this tag in the test scripts.
NUOPC/Protos need to be tagged, and Silverio starts using this tag in the test scripts.

These three steps are idealistic, and there will always be some unexpected issue(s) to deal with. Still, having a common understanding of the ideal freeze phases gives us something to shoot for. ☺

This document does not replace the release protocol documents that Silverio maintains for internal and public releases.The focus here is on the commit policies during the freeze phases.

The area below is used to coordinate and navigate through the pre-release freeze phases of the upcoming release. We’ll push finished releases down in the document and thereby create a freeze history for past releases.
