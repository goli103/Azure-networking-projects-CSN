# Checkpoint2 Submission


- **COURSE INFORMATION:CSN400**
- **STUDENT’S NAME: Golnaz**
-
-  

---
### Table of Contents
- [Part A - Adding Files using Local Repository](#part-a---adding-files-using-local-repository)
- [Part B - The difference between git status and git log](#part-b---the-difference-between-git-status-and-git-log)
- [Part C - Branching and merging Branches](#part-c---branching-and-merging-branches)
- [Part D - Git Branching strategies](#part-d---git-branching-strategies)

----
### Part A - Adding Files using Local Repository
### Part B - The difference between git status and git log

_When we inspect the Repo with git status we are actually inspecting if there are files that has not been tracked or to
check the stage sate of the changes or in simpler words if any changes remained to handle to keep up to date th file
uptodate, this command will guide us it also shows the branch we are working. this is while the git log shows the
history of the changes with -n and the number we can have a look at the latest commit changes in history_
examples_
```$ git status
On branch main
Your branch is up to date with 'origin/main

nothing to commit, working tree clean`
```
git log example :


The result of `git log -n 5`

```commit 29303f26fbfbff7580fb08e804157e42c16fe27d (HEAD -> main, origin/main, origin/HEAD)
Merge: 3833d69 4244f32
Author: localGolnazRastegarpanah-Seneca <GolnazRastegarpanah@Seneca.ca>
    Date: Thu May 25 05:00:53 2023 -0400

    Merge branch 'main' of https://github.com/173480211-myseneca/CSN400-Capstone

 commit 3833d6981ac9aad8071fbc12ae0ed5d722666646
Author: localGolnazRastegarpanah-Seneca <GolnazRastegarpanah@Seneca.ca>
Date: Thu May 25 04:59:09 2023 -0400
```
As can be seen in the examples the git log show the history of the latest commit changes in a hash value while
in the git staus the git tracks the file changes for the steps done and if any thing needs to be done.

### Part C - Branching and merging Branches
- embeding git log file script_ Output of `git log -n 5`
```
commit 88aef7794a79684d7ad6c5cf4214596de15be391 (HEAD -> main, origin/main, origin/HEAD)
Author: localGolnazRastegarpanah-Seneca <grastegarpanah@myeneca.ca>
Date:   Fri May 26 08:35:31 2023 -0400

    added the embeded git log -n 5 again due to change to font

commit d506a295e8ede772983e6238afa73ba156507847
Author: localGolnazRastegarpanah-Seneca <grastegarpanah@myeneca.ca>
Date:   Fri May 26 08:23:17 2023 -0400

    some font change

commit 8376c152ad599904326ca2e2d174fc78c61a4ec9
Author: localGolnazRastegarpanah-Seneca <grastegarpanah@myeneca.ca>
Date:   Fri May 26 08:21:26 2023 -0400

some font change

commit c56bb8c1260f0a2cb7702ea0fc70a82d24d85221
Author: localGolnazRastegarpanah-Seneca <grastegarpanah@myeneca.ca>
Date:   Fri May 26 08:19:40 2023 -0400

    some font change

commit 74a585ac0b200648d6f0cd1acab483ff313466bf
Author: localGolnazRastegarpanah-Seneca <grastegarpanah@myeneca.ca>
Date:   Fri May 26 08:16:30 2023 -0400

    some font change
(END)
```
### Part D - Git Branching strategies

- **The differences between develope branch and main branch** -

The develop branch is used for the ongoing course of developing platform so that bugs can be
fixed before entering the main branch, therfore on the successful completion of developing
part it can be merged backninto main branch.

- **The three supporting branches and The function of each of these supporting branches.**
The three main supporting branches are Develop, relaese and Hotfix branches.Develop branch can work as a platform for working flow to work on the project and files before
 being used in the main branch. The release branch is used when the develop branch is ready
to be released . and the hot fix Branch used when a critical and importent ceme into the way
and needs to be fixed as soon as possible it is created from main branch and when fixes are
made is merged back into main branch._

- **The best practices in working with release branches**
The practices of applying a release branch is to create it from the point the bugs are fixed
from a developing branch and it should be available publically.              
