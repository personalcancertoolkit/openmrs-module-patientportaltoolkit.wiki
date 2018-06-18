How to Release
- Create a new branch from the github interface through master branch with 1.x or 2.x and so on.
- Prepare the branch for release by changing 1.0-SNAPSHOT to 1.0
- Tag the release by `git tag -a 1.0 -m 'Personal Cancer Toolkit 1.0'`
- Push the tags to Origin `git push origin --tags`
- Prepare for maintenance releases - Create a commit 1.1-SNAPSHOT for maintenance updates.
Done!

Release Notes:

Version 1.0 - 
- First fully featured release of Personal Cancer Toolkit