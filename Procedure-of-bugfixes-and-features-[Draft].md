Here is the testing process proposal for this project (Code is merged in pull requests only, so testers only need to test "pull request"):

1. Developers add label "verification-needed" for issues and pull requestt which require testing
### Question: Since only code is pushed in "pull request", how to handle "issues" which is "verification-needed"? Will a "pull request" fix several "issues"? if so, whether developers should link the "issues" in a "pull request"?
2. Developers change assignee to actual tester in the pull request when it is ready for test
3. Testers start testing. Testers remove label "verification-needed" andadd label "testing" in pull request and related issues
  * If the issues are fixed in topic branch code, testers approve the pull request. Testers remove "testing" and add "testing complete", and change assignee to developer. Go to step #4
  * If the issues are not fixed in topic branch code, testers remove “testing” label and add "verification-needed" and change assignee to developer for investigation. Go to step #2
4. Developers merge code to master branch and change assignee to tester
5. Testers verify the pull request in master branch 
  * If the issues are really fixed in master branch, testers add label "verified" in pull request and related issues. Testers close the related issues.
  * If the issues still exist, testers update the pull request comments and add "verified" in the pull request. Testers add "verification-needed" in the related issues.

### Question from Wei Wu: End users could see the issues were closed, but they could not know whether these issues were really fixed in the current published version or not. And they could not know when they can really get the fix. I think end users may be confused.
### Advice from Lihua Liu: Whether we can add version number in the fixed and closed issue to remind the end user which published version the issue is fixed in?
### Comments from Wei Wu: The real version number cannot be decided before publish. For example, current target version is v0.1.2. I pushed a fix and closed the issue with saying “fixed in v0.1.2”. But it doesn’t publish. Later a feature pushed. The final published version maybe v0.2.0. And, telling end-user it will be fixed in v0.2.0 is not quite meaningful as there’s no timeline for the release. End-user cannot expect when to get the fix. But the issue is closed so later there can be other user report it again so it will be confusing. I think we cannot close the issue until it fixed in end-user side.

