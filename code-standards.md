GIT
---
1. Commit name starts with ID of concerned task. It's represented by (usually) a one-element list: [53]. When it's not related to any task then it's empty list: []
2. Commit message should have about 50 characters
3. Currently master branch is used for development. It may change after the first release
4. Repo is [hosted on github](https://github.com/alchrabas/exeris)

Code format
-----------
1. Default python formatter from pycharm is used, it's PEP compliant
2. I'm not using 'x = var1 or var2' construct. I prefer more explicit 'x = var1 if var1 else var2' or 'x = var2; if var1: x = var1'