1. Make pull request methods descriptive. Every significant change in the pull request should be described so that it is documented and reviewers know what to look for when reviewing. Small changes do not need to be mentioned explicitly.

2. Keep pull requests small and simple. A pull request should generally address one, or a few related issues. This makes it easier to review the pull request, and document the changes.

3. Pull requests should link to at least one issue that it is solving. 

4. If your pull request creates changes to the device file (i.e. a class is renamed), you need to regenerate the device files and include them in the pull request!

5. Test your code before submitting a pull request! It is unsafe to merge untested code even if you think it will work without testing. Creating unit tests for any changes is a good idea. 

6. Before issuing a pull request, sync with the main repository and address any conflicts that may exist.   

7. The following tests should be completed before a PR is issued: 
  - add to this list as we create tests for it...
  - TODO: integrate testing with github pull requests