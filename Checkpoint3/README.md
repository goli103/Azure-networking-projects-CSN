
**Checkpoint3 Submission**
   - **COURSE INFORMATION:CSN400**
   - **STUDENT’S NAME: Golnaz   

 **Table of contents**

   - [Part A - Managing Conflicts - Overwrite Remote Changes](#part-a---managing-conflicts---overwrite-remote-changes)
  
     - [part 1 - Conflict error log](#part-1---conflict-error-log)
     - [Part 1 - Conflict overwrite log](#part-1---conflict-overwrite-log)
     
   - [Part B - Managing Conflicts - Reset Local Commit Head](#part-b---managing-conflicts---reset-local-commit-head)
     - [Question - 2](#question---2)
     - [Log files - 2](#log-files---2)
     - [part 2 - conflict error log](#part-2---conflict-error-log)
     - [Part 2 - pull error log](#part-2---pull-error-log)
     - [part 2 - pull success log](#part-2---pull-success-log)
     - [part 2 - reset head log](#part-2---reset-head-log)
  - [Part C - Managing Conflicts - Merge Editor](#part-c---managing-conflicts---merge-editor)
    - [Log files - 3](#log-files---3)
    - [part 3 - pull conflict log](#part-3---pull-conflict-log)
    - [part 3 - status log](#part-3---status-log)
    - [The conflict resolusion Screenshot](#the-conflict-resolusion-screenshot)
  - [PartD - Collaboration and Creating Pull Request](#partd---collaboration-and-creating-pull-request)
    - [pull request summary](#pull-request-summary)
      
-----


### **Part A - Managing Conflicts - Overwrite Remote Changes**

  **Question 1**

  ``` 
 What is the color of the text after you forcefully overwrite remote with local changes? Green
```
 **Log files** 

### **part 1 - Conflict errorlog**

```
Pushing to https://github.com/173480211-myseneca/CSN400-Capstone.git
To https://github.com/173480211-myseneca/CSN400-Capstone.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/173480211-myseneca/CSN400-Capstone.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```
### **part 1 - Conflict overwrite log**

<details>
<summary><b>Collapsing part1-conflict-overwrite.log</b></summary>


```
POST git-receive-pack (17393 bytes)
remote: Resolving deltas:   0% (0/31)        
remote: Resolving deltas:   3% (1/31)        
remote: Resolving deltas:   6% (2/31)        
remote: Resolving deltas:   9% (3/31)        
remote: Resolving deltas:  12% (4/31)        
remote: Resolving deltas:  16% (5/31)        
remote: Resolving deltas:  19% (6/31)        
remote: Resolving deltas:  22% (7/31)        
remote: Resolving deltas:  25% (8/31)        
remote: Resolving deltas:  29% (9/31)        
remote: Resolving deltas:  32% (10/31)        
remote: Resolving deltas:  35% (11/31)        
remote: Resolving deltas:  38% (12/31)        
remote: Resolving deltas:  41% (13/31)        
remote: Resolving deltas:  45% (14/31)        
remote: Resolving deltas:  48% (15/31)        
remote: Resolving deltas:  51% (16/31)        
remote: Resolving deltas:  54% (17/31)        
remote: Resolving deltas:  58% (18/31)        
remote: Resolving deltas:  61% (19/31)        
remote: Resolving deltas:  64% (20/31)        
remote: Resolving deltas:  67% (21/31)        
remote: Resolving deltas:  70% (22/31)        
remote: Resolving deltas:  74% (23/31)        
remote: Resolving deltas:  77% (24/31)        
remote: Resolving deltas:  80% (25/31)        
remote: Resolving deltas:  83% (26/31)        
remote: Resolving deltas:  87% (27/31)        
remote: Resolving deltas:  90% (28/31)        
remote: Resolving deltas:  93% (29/31)        
remote: Resolving deltas:  96% (30/31)        
remote: Resolving deltas: 100% (31/31)        
remote: Resolving deltas: 100% (31/31), completed with 1 local object.        
Pushing to https://github.com/173480211-myseneca/CSN400-Capstone.git
To https://github.com/173480211-myseneca/CSN400-Capstone.git
 + 1aaa0d4...894071f main -> main (forced update)
updating local tracking ref 'refs/remotes/origin/main'

```
</details>

### **Part B - Managing Conflicts - Reset Local Commit Head**

### **Question - 2**

```
 What is the color of the text after you forcefully overwrite remote with local changes?
 it is Green with  git pull  it became Maroon
```

### **Log files - 2**
### **part 2 - conflict error log**
   ```
Pushing to https://github.com/173480211-myseneca/CSN400-Capstone.git
To https://github.com/173480211-myseneca/CSN400-Capstone.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/173480211-myseneca/CSN400-Capstone.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
    
   ```
### **Part 2 - pull error log**
  
   ```
   POST git-upload-pack (196 bytes)
POST git-upload-pack (983 bytes)
From https://github.com/173480211-myseneca/CSN400-Capstone
   894071f..eb65f1f  main        -> origin/main
 = [up to date]      feat-emojis -> origin/feat-emojis
Auto-merging Checkpoint3/conflict-resolution/index.html
CONFLICT (content): Merge conflict in Checkpoint3/conflict-resolution/index.html
Automatic merge failed; fix conflicts and then commit the result. 
```
### **part 2 - pull success log**
```
POST git-upload-pack (196 bytes)
From https://github.com/173480211-myseneca/CSN400-Capstone
 = [up to date]      main        -> origin/main
 = [up to date]      feat-emojis -> origin/feat-emojis
Updating 894071f..eb65f1f
Fast-forward
 Checkpoint3/conflict-resolution/index.html | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

### **part 2 - reset head log**
```
HEAD is now at 894071f modifies style color in index.html to green
commit 894071f6f41b4d5c6202506ced8108dacb8e0a27
Author: localGolnazRastegarpanah-Seneca <grastegarpanah@myeneca.ca>
Date:   Thu Jun 1 16:44:04 2023 -0400

    modifies style color in index.html to green
```
### **Part C - Managing Conflicts - Merge Editor**
### **Log files - 3**

### **part 3 - pull conflict log** 

```
POST git-upload-pack (375 bytes)
POST git-upload-pack (968 bytes)
From https://github.com/173480211-myseneca/CSN400-Capstone
 * branch            feat-body-text -> FETCH_HEAD
 * [new branch]      feat-body-text -> origin/feat-body-text
Auto-merging Checkpoint3/conflict-resolution/index.html
CONFLICT (content): Merge conflict in Checkpoint3/conflict-resolution/index.html
Automatic merge failed; fix conflicts and then commit the result.

```
### **part 3 - status log**

```

On branch main
Your branch is up to date with 'origin/main'.

All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
	modified:   Checkpoint3/conflict-resolution/index.html

```

### **The conflict resolusion Screenshot**

<img src="images/index.html_conflict resolve.JPG"
title="conflict resolution"
 style="float: left; margin-right: 10px;" /> 

----


### **PartD - Collaboration and Creating Pull Request**
  
### **pull request summary** 


_Screenshot 1_

<img src="images/partD-pull request-1.jpg"
title="pull request s-1"
 style="float: left; margin-right: 10px;" />   


----

_Screenshot 2_

<img src="images/part D-pullrequest-2.JPG"
title="pull request s-2"
 style="float: left; margin-right: 10px;" /> 
 
 -----
 
