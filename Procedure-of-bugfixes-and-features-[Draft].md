Here is the testing process proposal for this project (Code is merged in pull requests only, so testers only need to test "pull request"):

1. Developers add label "verification-needed" for issues and pull requests which require testing
### Question: Since only code is pushed in "pull request", how to handle "issues" which is "verification-needed"? Will a "pull request" fix several "issues"? if so, whether developers should link the "issues" in a "pull request"?
2. Developers change assignee to actual tester in the pull request when it is ready for test
3. Testers start testing and add label "testing" in pull requests
  * If the issues are fixed in topic branch code, testers approve the pull request. Testers remove "testing" and add "testing complete", and change assignee to developer. Go to step #4
  * If the issues are not fixed in topic branch code, testers remove “testing” label and change assignee to developer for investigation. Go to step #2
4. Developers merge code to master branch and change assignee to tester
5. Testers verify the pull request in master branch 
  * If the issues are really fixed in master branch, testers close the issues and pull requests, and add label "verified" in pull request and related issues.
  * If the issues still exist, testers update the pull request comments and change assignee to developer for investigation. Go to step #2