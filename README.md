root@ubuntu:~$ git config --global user.name "Nguyen Van A" 
root@ubuntu:~$ git config --global user.email "nguyenvana@example.com"
root@ubuntu:~$ git config --global init.defaultBranch main
root@ubuntu:~$ mkdir du-an-log 
root@ubuntu:~$ cd du-an-log 
root@ubuntu:~/du-an-log$ git init
Initialized empty Git repository in /root/du-an-log/.git/
root@ubuntu:~/du-an-log$ echo "# Du an quan ly ma nguon" > README.md
root@ubuntu:~/du-an-log$ git add README.md
root@ubuntu:~/du-an-log$ git commit -m"Initial commit with README.md"
[main (root-commit) d048378] Initial commit with README.md
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
root@ubuntu:~/du-an-log$ echo "console.log('Phan ban 1.0');" > app. js
root@ubuntu:~/du-an-log$ echo "console.log('Phien ban 1.0');" > app.js
root@ubuntu:~/du-an-log$ git add app.js
root@ubuntu:~/du-an-log$ git commit -m "Add app.js base script"
[main d1d820d] Add app.js base script
 1 file changed, 1 insertion(+)
 create mode 100644 app.js
root@ubuntu:~/du-an-log$ echo "Cap nhat tai lieu huong dan" >> README.md
root@ubuntu:~/du-an-log$ echo "function fixBug() { return true; }" >> app.js
root@ubuntu:~/du-an-log$ git add .
root@ubuntu:~/du-an-log$ git commit -m "fix: resolve critical issue in app.js and update README"
[main 2a81b2f] fix: resolve critical issue in app.js and update README
 3 files changed, 3 insertions(+)
 create mode 100644 app.
root@ubuntu:~/du-an-log$ git checkout -b feature/login
Switched to a new branch 'feature/login'
root@ubuntu:~/du-an-log$ echo "function login() { return true: }" > login.js
root@ubuntu:~/du-an-log$ git add login.js
root@ubuntu:~/du-an-log$ git commit -m "feat: add login feature"
[feature/login 44530f7] feat: add login feature
 1 file changed, 1 insertion(+)
 create mode 100644 login.js
root@ubuntu:~/du-an-log$ git checkout main 
Switched to branch 'main'
root@ubuntu:~/du-an-log$ echo "const  VERSION = '1.1.0;" >> cofig.js
root@ubuntu:~/du-an-log$ git add config.js
fatal: pathspec 'config.js' did not match any files
root@ubuntu:~/du-an-log$ echo "const VERSION = '1.1.0;" >> config.js
root@ubuntu:~/du-an-log$ git add config.js
root@ubuntu:~/du-an-log$ git commit -m "Chinh sua file config va phien ban"
[main b3d51af] Chinh sua file config va phien ban
 1 file changed, 1 insertion(+)
 create mode 100644 config.js
root@ubuntu:~/du-an-log$ git marege feature/login -m "Marge branch feature/login into main"
git: 'marege' is not a git command. See 'git --help'.

The most similar command is
        merge
root@ubuntu:~/du-an-log$ git merge feature/login -m "Merge branch feature/login into main"
Merge made by the 'ort' strategy.
 login.js | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 login.js
root@ubuntu:~/du-an-log$ git log
commit f4a93e921e82a928f543acb8208fa20666009125 (HEAD -> main)
Merge: b3d51af 44530f7
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:56:28 2026 +0000

    Merge branch feature/login into main

commit b3d51af6bbe0ef9d7e3e03143e9998daa79f8337
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:54:26 2026 +0000

    Chinh sua file config va phien ban

commit 44530f776a2e1ca8738bdbe05413143833443c81 (feature/login)
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:51:18 2026 +0000

    feat: add login feature

commit 2a81b2f510fe3947eae29168bbdb5da2aee58c34
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:49:13 2026 +0000

    fix: resolve critical issue in app.js and update README

commit d1d820db04c4c3c5482ac4fdbfdf8cf5b94632ea
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:46:19 2026 +0000

    Add app.js base script

commit d048378c2325371acdc03ee3efb8b34f6339d9b1
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:44:14 2026 +0000

    Initial commit with README.md
root@ubuntu:~/du-an-log$ git log -n 3
commit f4a93e921e82a928f543acb8208fa20666009125 (HEAD -> main)
Merge: b3d51af 44530f7
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:56:28 2026 +0000

    Merge branch feature/login into main

commit b3d51af6bbe0ef9d7e3e03143e9998daa79f8337
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:54:26 2026 +0000

    Chinh sua file config va phien ban

commit 44530f776a2e1ca8738bdbe05413143833443c81 (feature/login)
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:51:18 2026 +0000

    feat: add login feature
root@ubuntu:~/du-an-log$ git log --stat -n 2
commit f4a93e921e82a928f543acb8208fa20666009125 (HEAD -> main)
Merge: b3d51af 44530f7
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:56:28 2026 +0000

    Merge branch feature/login into main

commit b3d51af6bbe0ef9d7e3e03143e9998daa79f8337
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:54:26 2026 +0000

    Chinh sua file config va phien ban

 config.js | 1 +
 1 file changed, 1 insertion(+)
root@ubuntu:~/du-an-log$ git log -p -n 1
commit f4a93e921e82a928f543acb8208fa20666009125 (HEAD -> main)
Merge: b3d51af 44530f7
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:56:28 2026 +0000

    Merge branch feature/login into main
root@ubuntu:~/du-an-log$ git log --oneline
f4a93e9 (HEAD -> main) Merge branch feature/login into main
b3d51af Chinh sua file config va phien ban
44530f7 (feature/login) feat: add login feature
2a81b2f fix: resolve critical issue in app.js and update README
d1d820d Add app.js base script
d048378 Initial commit with README.md
root@ubuntu:~/du-an-log$ git log --graph --oneline
*   f4a93e9 (HEAD -> main) Merge branch feature/login into main
|\  
| * 44530f7 (feature/login) feat: add login feature
* | b3d51af Chinh sua file config va phien ban
|/  
* 2a81b2f fix: resolve critical issue in app.js and update README
* d1d820d Add app.js base script
* d048378 Initial commit with README.md
root@ubuntu:~/du-an-log$ git log --oneline --decorate
f4a93e9 (HEAD -> main) Merge branch feature/login into main
b3d51af Chinh sua file config va phien ban
44530f7 (feature/login) feat: add login feature
2a81b2f fix: resolve critical issue in app.js and update README
d1d820d Add app.js base script
d048378 Initial commit with README.md
root@ubuntu:~/du-an-log$ git log --graph --oneline --decorate --all
*   f4a93e9 (HEAD -> main) Merge branch feature/login into main
|\  
| * 44530f7 (feature/login) feat: add login feature
* | b3d51af Chinh sua file config va phien ban
|/  
* 2a81b2f fix: resolve critical issue in app.js and update README
* d1d820d Add app.js base script
* d048378 Initial commit with README.md
root@ubuntu:~/du-an-log$ git log --since="1 hour ago" --oneline
f4a93e9 (HEAD -> main) Merge branch feature/login into main
b3d51af Chinh sua file config va phien ban
44530f7 (feature/login) feat: add login feature
2a81b2f fix: resolve critical issue in app.js and update README
d1d820d Add app.js base script
d048378 Initial commit with README.md
root@ubuntu:~/du-an-log$ git log --since"2026-01-01" --util="today" --oneline
fatal: unrecognized argument: --since2026-01-01
root@ubuntu:~/du-an-log$ git log --author="Nguyen Van A" --oneline
f4a93e9 (HEAD -> main) Merge branch feature/login into main
b3d51af Chinh sua file config va phien ban
44530f7 (feature/login) feat: add login feature
2a81b2f fix: resolve critical issue in app.js and update README
d1d820d Add app.js base script
d048378 Initial commit with README.md
root@ubuntu:~/du-an-log$ git log --grep="fix" --oneline
2a81b2f fix: resolve critical issue in app.js and update README
root@ubuntu:~/du-an-log$ git log --grep="README" --oneline
2a81b2f fix: resolve critical issue in app.js and update README
d048378 Initial commit with README.md
root@ubuntu:~/du-an-log$ git log --oneline -- app.js
2a81b2f fix: resolve critical issue in app.js and update README
d1d820d Add app.js base script
root@ubuntu:~/du-an-log$ git log -p -- README.md
commit 2a81b2f510fe3947eae29168bbdb5da2aee58c34
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:49:13 2026 +0000

    fix: resolve critical issue in app.js and update README

diff --git a/README.md b/README.md
index 9f40911..07f5036 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,2 @@
 # Du an quan ly ma nguon
+Cap nhat tai lieu huong dan

commit d048378c2325371acdc03ee3efb8b34f6339d9b1
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:44:14 2026 +0000

    Initial commit with README.md

diff --git a/README.md b/README.md
new file mode 100644
index 0000000..9f40911
--- /dev/null
+++ b/README.md
@@ -0,0 +1 @@
+# Du an quan ly ma nguon
root@ubuntu:~/du-an-log$ git show a1b2c3
fatal: ambiguous argument 'a1b2c3': unknown revision or path not in the working tree.
Use '--' to separate paths from revisions, like this:
'git <command> [<revision>...] -- [<file>...]'
root@ubuntu:~/du-an-log$ git show HEAD
commit f4a93e921e82a928f543acb8208fa20666009125 (HEAD -> main)
Merge: b3d51af 44530f7
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:56:28 2026 +0000

    Merge branch feature/login into main

root@ubuntu:~/du-an-log$ git show HEAD~1
commit b3d51af6bbe0ef9d7e3e03143e9998daa79f8337
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:54:26 2026 +0000

    Chinh sua file config va phien ban

diff --git a/config.js b/config.js
new file mode 100644
index 0000000..be5919b
--- /dev/null
+++ b/config.js
@@ -0,0 +1 @@
+const VERSION = '1.1.0;
root@ubuntu:~/du-an-log$ git show --stat HEAD
commit f4a93e921e82a928f543acb8208fa20666009125 (HEAD -> main)
Merge: b3d51af 44530f7
Author: Nguyen Van A <nguyenvana@example.com>
Date:   Thu Dec 17 11:56:28 2026 +0000

    Merge branch feature/login into main

 login.js | 1 +
 1 file changed, 1 insertion(+)
root@ubuntu:~/du-an-log$ git show HEAD~1:README.md
# Du an quan ly ma nguon
Cap nhat tai lieu huong dan
root@ubuntu:~/du-an-log$ git log --since"7 days ago" --grep="fix" --oneline
fatal: unrecognized argument: --since7 days ago
root@ubuntu:~/du-an-log$ git log --oneline | tail -n 1
d048378 Initial commit with README.md
root@ubuntu:~/du-an-log$ git show <MA_HASH_COUNT_DAU_Tien>
bash: syntax error near unexpected token `newline'
root@ubuntu:~/du-an-log$ git log --since="7 days ago" --grep="fix" --oneline
2a81b2f fix: resolve critical issue in app.js and update README
root@ubuntu:~/du-an-log$ git log --oneline | tail -n 1
d048378 Initial commit with README.md
root@ubuntu:~/du-an-log$ git show <MÃ_HASH_COMMIT_U                   
bash: MMÃ_HASH_COMMIT_U: No such file or directory
root@ubuntu:~/du-an-log$ git show <MA_HASH_COMMIT_DAU_TIEN>
bash: syntax error near unexpected token `newline'
