Here is the testing process proposal for this project (Code is merged in pull requests only, so testers only need to test "pull request"):

1. Developers add label "verification-needed" for issues and pull requests which are ready for testing.
2. Developers link issues which are to be fixed in the pull request
3. Developers change assignee to tester (Zhirong Liu or Sonny’s tester) in the pull request.
4. Testers start testing. Testers remove label "verification-needed" and add label "testing" in pull request and related issues
  * If the issues are fixed in topic branch code, testers approve the pull request. Testers remove label "testing" and add label "test complete", then change assignee to developer. Go to step #5
  * If the issues are not fixed in topic branch code, testers remove “testing” label and add "verification-needed" and change assignee to developer for investigation. Go to step #3
5. Developers merge code to master branch and change assignee to tester
6. Testers verify the pull request in master branch 
  * If the issues are really fixed in master branch, testers remove label “test complete” and add label "verified" in pull request and related issues. Testers DO NOT close the related issues so that the end users could know that the current version does not contain the fix to these issues.
  * If the issues still exist, testers update the pull request comments and remove label “test complete” and add label "verified" in the pull request and fixed issues. Testers remove label "test complete" in issues which are not fixed so that they can be fixed in other pull requests.
7. After the version is published, testers close the fixed issues.
