## How to run a Coverity Scan

### Steps
* Change your branch to the coverity_scan branch: `git checkout coverity_scan`
* Rebase the branch with the master branch: `git rebase master`
* __There will be merge issues.__  If the auto-merge process that git performs encounters an issue, you will be informed of a merge conflict.