GitHub actions?
Circle CI?
Travis CI?

Pull Request (Continuous Integration):
* Build
* Test
* Static code analysis
* Library analysis
* Pull request checks complete, ready to merge

On merge to main (Continuous Delivery):
* Build
* Library analysis
* (Release as development build?)
* If all other steps have completed, store build artifact for potential release

Production (Continuous Deployment):
* Retrieve latest development build artifact
* Library analysis?
* Release


Plan for a team size of 1-5
