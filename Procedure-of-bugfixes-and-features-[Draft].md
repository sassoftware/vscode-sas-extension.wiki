Here is the testing process proposal for this project (Code is megrged in pull requests only):

1. Developers or testers add label "verification-needed" for issues and pull requests which require testing
2. Testers change assignee to actual tester in the pull request
3. Tester start testing and add label "testing" in pull requests
4. Once testing is completed, testers remove "testing" and add "testing complete"
5. Tester changes assignee to developer
6. Developers merge code
7. Testers verify the issue and add label "verified"