# git-practice 

Manya M@LAPTOP-QPI2SSFH UCRT64 ~ (main)
$ mkdir manya
mkdir: cannot create directory ‘manya’: File exists

Manya M@LAPTOP-QPI2SSFH UCRT64 ~ (main)
$ mkdir git

Manya M@LAPTOP-QPI2SSFH UCRT64 ~ (main)
$ cd git

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (main)
$ git init
Initialized empty Git repository in C:/Users/Manya M/git/.git/

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ vi manya.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git add .

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git commit -m "file created"
[master (root-commit) f56fda5] file created
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 manya.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git log
commit f56fda55d43c455ccb7d92a5e4c5fec928000c27 (HEAD -> master)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:31:39 2026 +0530

    file created

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ vi vidhya.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git add .

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git commit -m "file created"
[master fa323ce] file created
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 vidhya.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git status
On branch master
nothing to commit, working tree clean

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git log
commit fa323ce530581f591d1c432202500632f92486af (HEAD -> master)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:33:23 2026 +0530

    file created

commit f56fda55d43c455ccb7d92a5e4c5fec928000c27
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:31:39 2026 +0530

    file created

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git branch new

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git branch
* master
  new

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git checkout new
Switched to branch 'new'

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ vi manya.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ git add .
warning: in the working copy of 'manya.txt', LF will be replaced by CRLF the next time Git touches it

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ git commit -m "edited a file"
[new e4e1925] edited a file
 1 file changed, 1 insertion(+)

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ git checkout master
Switched to branch 'master'

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git merge new
Updating fa323ce..e4e1925
Fast-forward
 manya.txt | 1 +
 1 file changed, 1 insertion(+)

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git log
commit e4e19252036488a239fcb7df7e88f79a8d0f0c4d (HEAD -> master, new)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:36:39 2026 +0530

    edited a file

commit fa323ce530581f591d1c432202500632f92486af
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:33:23 2026 +0530

    file created

commit f56fda55d43c455ccb7d92a5e4c5fec928000c27
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:31:39 2026 +0530

    file created

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (master)
$ git checkout new
Switched to branch 'new'

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ vi manya.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ git stash
Saved working directory and index state WIP on new: e4e1925 edited a file

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ git stash apply
On branch new
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   manya.txt

no changes added to commit (use "git add" and/or "git commit -a")

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ git status
On branch new
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   manya.txt

no changes added to commit (use "git add" and/or "git commit -a")

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ git add .

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ git status
On branch new
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   manya.txt


Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ git commit -m "stash changed"
[new d3706b6] stash changed
 1 file changed, 1 insertion(+), 1 deletion(-)

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ git log
commit d3706b6f18aac6767efb4d0236cf5e482a50d0cd (HEAD -> new)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:41:24 2026 +0530

    stash changed

commit e4e19252036488a239fcb7df7e88f79a8d0f0c4d (master)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:36:39 2026 +0530

    edited a file

commit fa323ce530581f591d1c432202500632f92486af
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:33:23 2026 +0530

    file created

commit f56fda55d43c455ccb7d92a5e4c5fec928000c27
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:31:39 2026 +0530

    file created

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ cd manya2557
bash: cd: manya2557: No such file or directory

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ cd manya
bash: cd: manya: No such file or directory

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ mkdir hlo

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git (new)
$ cd hlo

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git init
Initialized empty Git repository in C:/Users/Manya M/git/hlo/.git/

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ vi mh.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git add .

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git commit -m "file created"
[master (root-commit) 6240cd4] file created
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 mh.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git log
commit 6240cd478f6a77c2304be841de2763b6131dfaf5 (HEAD -> master)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:47:56 2026 +0530

    file created

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ vi mk.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git add .

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git commit -m "created a file"
[master ea2869a] created a file
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 mk.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git log
commit ea2869a9748cfbb02124d37a6f40a5ec279f1684 (HEAD -> master)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:48:48 2026 +0530

    created a file

commit 6240cd478f6a77c2304be841de2763b6131dfaf5
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:47:56 2026 +0530

    file created

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git branch new

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git branch
* master
  new

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git checkout new
Switched to branch 'new'

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ vi mh.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git add .
warning: in the working copy of 'mh.txt', LF will be replaced by CRLF the next time Git touches it

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git commit -m "changes commited"
[new 4b61f44] changes commited
 1 file changed, 1 insertion(+)

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git log
commit 4b61f443a1f79576b142faf2e549ea326c8c5bd5 (HEAD -> new)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:50:12 2026 +0530

    changes commited

commit ea2869a9748cfbb02124d37a6f40a5ec279f1684 (master)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:48:48 2026 +0530

    created a file

commit 6240cd478f6a77c2304be841de2763b6131dfaf5
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:47:56 2026 +0530

    file created

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git checkout master
Switched to branch 'master'

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git merge new
Updating ea2869a..4b61f44
Fast-forward
 mh.txt | 1 +
 1 file changed, 1 insertion(+)

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git log
commit 4b61f443a1f79576b142faf2e549ea326c8c5bd5 (HEAD -> master, new)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:50:12 2026 +0530

    changes commited

commit ea2869a9748cfbb02124d37a6f40a5ec279f1684
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:48:48 2026 +0530

    created a file

commit 6240cd478f6a77c2304be841de2763b6131dfaf5
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:47:56 2026 +0530

    file created

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (master)
$ git checkout new
Switched to branch 'new'

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ vi mh.txt

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git stash
Saved working directory and index state WIP on new: 4b61f44 changes commited

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git stash apply
On branch new
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   mh.txt

no changes added to commit (use "git add" and/or "git commit -a")

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git status
On branch new
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   mh.txt

no changes added to commit (use "git add" and/or "git commit -a")

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git add .

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git status
On branch new
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   mh.txt


Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git commit -m "stash changed"
[new a64d451] stash changed
 1 file changed, 1 insertion(+), 1 deletion(-)

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git log
commit a64d451dd98a79cefa7c25e09ec36f957c7a105d (HEAD -> new)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:52:58 2026 +0530

    stash changed

commit 4b61f443a1f79576b142faf2e549ea326c8c5bd5 (master)
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:50:12 2026 +0530

    changes commited

commit ea2869a9748cfbb02124d37a6f40a5ec279f1684
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:48:48 2026 +0530

    created a file

commit 6240cd478f6a77c2304be841de2763b6131dfaf5
Author: Manya2557 <manyamanjunatha8@gmail.com>
Date:   Wed Dec 2 05:47:56 2026 +0530

    file created

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ cd clone
bash: cd: clone: No such file or directory

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git clone https://github.com/manya2557/student-details
Cloning into 'student-details'...
warning: You appear to have cloned an empty repository.

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git clone ^[[200~https://github.com/manya2557/Lists_practice~
Cloning into 'Lists_practice~'...
fatal: protocol '?[200~https' is not supported

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ git clone https://github.com/manya2557/Lists_practice
Cloning into 'Lists_practice'...
warning: You appear to have cloned an empty repository.

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ cd ^C

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ cd List_practice
bash: cd: List_practice: No such file or directory

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo (new)
$ cd Lists_practice

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo/Lists_practice (main)
$ git fetch origin

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo/Lists_practice (main)
$ git rebase origin
fatal: invalid upstream 'origin'

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo/Lists_practice (main)
$ git rebase origin
fatal: invalid upstream 'origin'

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo/Lists_practice (main)
$ git log
fatal: your current branch 'main' does not have any commits yet

Manya M@LAPTOP-QPI2SSFH UCRT64 ~/git/hlo/Lists_practice (main)
$
