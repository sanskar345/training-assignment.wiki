# What is Git --

Git is a Distributed Version Control System.

The mechanism that Git uses for this checksumming is called a SHA-1 hash. This is a 40-character string composed of hexadecimal characters (0–9 and a–f) and calculated based on the contents of a file or directory structure in Git. A SHA-1 hash looks something like this:

24b9da6552252987aa493b52f8696cd6d3b00373
You will see these hash values all over the place in Git because it uses them so much. In fact, Git stores everything in its database not by file name but by the hash value of its contents.

## The Three States

Pay attention now — here is the main thing to remember about Git if you want the rest of your learning process to go smoothly. Git has three main states that your files can reside in: modified, staged, and committed:

* Modified means that you have changed the file but have not committed it to your database yet.

* Staged means that you have marked a modified file in its current version to go into your next commit snapshot.

* Committed means that the data is safely stored in your local database.

## Git Config

Checking Your Settings
If you want to check your configuration settings, you can use the git config --list command to list all the settings Git can find at that point.

You can also check what Git thinks a specific key’s value is by typing git config <key>:

$ git config user.name
John Doe

## Getting Help

If you ever need help while using Git, there are three equivalent ways to get the comprehensive manual page (manpage) help for any of the Git commands:

$ git help <verb>
$ git <verb> --help
$ man git-<verb>
For example, you can get the manpage help for the git config command by running this:

$ git help config

n addition, if you don’t need the full-blown manpage help, but just need a quick refresher on the available options for a Git command, you can ask for the more concise “help” output with the -h option, as in:

$ git add -h

## Getting a Git Repository
Getting a Git Repository
You typically obtain a Git repository in one of two ways:

You can take a local directory that is currently not under version control, and turn it into a Git repository, or

You can clone an existing Git repository from elsewhere.

In either case, you end up with a Git repository on your local machine, ready for work.

Initializing a Repository in an Existing Directory
If you have a project directory that is currently not under version control and you want to start controlling it with Git, you first need to go to that project’s directory. If you’ve never done this, it looks a little different depending on which system you’re running:

for Windows:

$ cd C:/Users/user/my_project
and type:

$ git init
This creates a new subdirectory named .git that contains all of your necessary repository files — a Git repository skeleton. At this point, nothing in your project is tracked yet. See [Git Internals](https://git-scm.com/book/en/v2/ch00/ch10-git-internals) for more information about exactly what files are contained in the .git directory you just created.

If you want to start version-controlling existing files (as opposed to an empty directory), you should probably begin tracking those files and do an initial commit. You can accomplish that with a few git add commands that specify the files you want to track, followed by a git commit:

$ git add *.c
$ git add LICENSE
$ git commit -m 'Initial project version'
We’ll go over what these commands do in just a minute. At this point, you have a Git repository with tracked files and an initial commit.

Cloning an Existing Repository
If you want to get a copy of an existing Git repository — for example, a project you’d like to contribute to — the command you need is git clone. If you’re familiar with other VCSs such as Subversion, you’ll notice that the command is "clone" and not "checkout". This is an important distinction — instead of getting just a working copy, Git receives a full copy of nearly all data that the server has. Every version of every file for the history of the project is pulled down by default when you run git clone. In fact, if your server disk gets corrupted, you can often use nearly any of the clones on any client to set the server back to the state it was in when it was cloned (you may lose some server-side hooks and such, but all the versioned data would be there — see [Getting Git on a Server](https://git-scm.com/book/en/v2/ch00/_getting_git_on_a_server) for more details).

You clone a repository with git clone <url>. For example, if you want to clone the Git linkable library called libgit2, you can do so like this:

$ git clone https://github.com/libgit2/libgit2
That creates a directory named libgit2, initializes a .git directory inside it, pulls down all the data for that repository, and checks out a working copy of the latest version. If you go into the new libgit2 directory that was just created, you’ll see the project files in there, ready to be worked on or used.

If you want to clone the repository into a directory named something other than libgit2, you can specify the new directory name as an additional argument:

$ git clone https://github.com/libgit2/libgit2 mylibgit
That command does the same thing as the previous one, but the target directory is called mylibgit.

## Recording Changes to the Repository

![](https://git-scm.com/book/en/v2/images/lifecycle.png)

### Checking the Status of Your Files

The main tool you use to determine which files are in which state is the git status command.

$ git status

## Tracking New Files

In order to begin tracking a new file, you use the command git add. To begin tracking the README file, you can run this:

$ git add README
If you run your status command again, you can see that your README file is now tracked and staged to be committed:

$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)

    new file:   README


You can tell that it’s staged because it’s under the “Changes to be committed” heading. If you commit at this point, the version of the file at the time you ran git add is what will be in the subsequent historical snapshot. You may recall that when you ran git init earlier, you then ran git add <files> — that was to begin tracking files in your directory. The git add command takes a path name for either a file or a directory; if it’s a directory, the command adds all the files in that directory recursively.

## Staging Modified Files

git command for staging -- Staging Modified Files - git add

## Short Status

While the git status output is pretty comprehensive, it’s also quite wordy. Git also has a short status flag so you can see your changes in a more compact way. If you run git status -s or git status --short you get a far more simplified output from the command:

$ git status -s
 M README
MM Rakefile
A  lib/git.rb
M  lib/simplegit.rb
?? LICENSE.txt

New files that aren’t tracked have a ?? next to them, new files that have been added to the staging area have an A, modified files have an M and so on. There are two columns to the output — the left-hand column indicates the status of the staging area and the right-hand column indicates the status of the working tree. So for example in that output, the README file is modified in the working directory but not yet staged, while the lib/simplegit.rb file is modified and staged. The Rakefile was modified, staged and then modified again, so there are changes to it that are both staged and unstaged.


## Ignoring Files

Often, you’ll have a class of files that you don’t want Git to automatically add or even show you as being untracked. These are generally automatically generated files such as log files or files produced by your build system. In such cases, you can create a file listing patterns to match them named .gitignore. Here is an example .gitignore file:

$ cat .gitignore
*.[oa]
*~
The first line tells Git to ignore any files ending in “.o” or “.a” — object and archive files that may be the product of building your code. The second line tells Git to ignore all files whose names end with a tilde (~), which is used by many text editors such as Emacs to mark temporary files. You may also include a log, tmp, or pid directory; automatically generated documentation; and so on. Setting up a .gitignore file for your new repository before you get going is generally a good idea so you don’t accidentally commit files that you really don’t want in your Git repository.

The rules for the patterns you can put in the .gitignore file are as follows:

Blank lines or lines starting with # are ignored.

Standard glob patterns work, and will be applied recursively throughout the entire working tree.

You can start patterns with a forward slash (/) to avoid recursivity.

You can end patterns with a forward slash (/) to specify a directory.

You can negate a pattern by starting it with an exclamation point (!).

Glob patterns are like simplified regular expressions that shells use. An asterisk (*) matches zero or more characters; [abc] matches any character inside the brackets (in this case a, b, or c); a question mark (?) matches a single character; and brackets enclosing characters separated by a hyphen ([0-9]) matches any character between them (in this case 0 through 9). You can also use two asterisks to match nested directories; a/**/z would match a/z, a/b/z, a/b/c/z, and so on.

Here is another example .gitignore file:

# ignore all .a files
*.a

# but do track lib.a, even though you're ignoring .a files above
!lib.a

# only ignore the TODO file in the current directory, not subdir/TODO
/TODO

# ignore all files in any directory named build
build/

# ignore doc/notes.txt, but not doc/server/arch.txt
doc/*.txt

# ignore all .pdf files in the doc/ directory and any of its subdirectories
doc/**/*.pdf

## Viewing Your Staged and Unstaged Changes
If the git status command is too vague for you — you want to know exactly what you changed, not just which files were changed — you can use the git diff command.

## Committing Your Changes
Now that your staging area is set up the way you want it, you can commit your changes. Remember that anything that is still unstaged — any files you have created or modified that you haven’t run git add on since you edited them — won’t go into this commit. They will stay as modified files on your disk. In this case, let’s say that the last time you ran git status, you saw that everything was staged, so you’re ready to commit your changes. The simplest way to commit is to type git commit:

$ git commit
$ git commit -m "Story 182: fix benchmarks for speed"

## Removing Files
To remove a file from Git, you have to remove it from your tracked files (more accurately, remove it from your staging area) and then commit. The git rm command does that, and also removes the file from your working directory so you don’t see it as an untracked file the next time around.

Another useful thing you may want to do is to keep the file in your working tree but remove it from your staging area. In other words, you may want to keep the file on your hard drive but not have Git track it anymore. This is particularly useful if you forgot to add something to your .gitignore file and accidentally staged it, like a large log file or a bunch of .a compiled files. To do this, use the --cached option:

$ git rm --cached README
You can pass files, directories, and file-glob patterns to the git rm command. That means you can do things such as:

$ git rm log/\*.log
Note the backslash (\) in front of the *. This is necessary because Git does its own filename expansion in addition to your shell’s filename expansion. This command removes all files that have the .log extension in the log/ directory. Or, you can do something like this:

$ git rm \*~
This command removes all files whose names end with a ~.

## Moving Files
Unlike many other VCSs, Git doesn’t explicitly track file movement. If you rename a file in Git, no metadata is stored in Git that tells it you renamed the file. However, Git is pretty smart about figuring that out after the fact — we’ll deal with detecting file movement a bit later.

Thus it’s a bit confusing that Git has a mv command. If you want to rename a file in Git, you can run something like:

$ git mv file_from file_to
and it works fine. In fact, if you run something like this and look at the status, you’ll see that Git considers it a renamed file:

$ git mv README.md README
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

    renamed:    README.md -> README

## Viewing the Commit History
After you have created several commits, or if you have cloned a repository with an existing commit history, you’ll probably want to look back to see what has happened. The most basic and powerful tool to do this is the git log command.

<html>
<body>
<!--StartFragment-->

Option | Description
-- | --
-p | Show the patch introduced with each commit.
--stat | Show statistics for files modified in each commit.
--shortstat | Display only the changed/insertions/deletions line from the --stat command.
--name-only | Show the list of files modified after the commit information.
--name-status | Show the list of files affected with added/modified/deleted information as well.
--abbrev-commit | Show only the first few characters of the SHA-1 checksum instead of all 40.
--relative-date | Display the date in a relative format (for example, “2 weeks ago”) instead of using the full date format.
--graph | Display an ASCII graph of the branch and merge history beside the log output.
--pretty | Show commits in an alternate format. Option values include oneline, short, full, fuller, and format (where you specify your own format).
--oneline | Shorthand for --pretty=oneline --abbrev-commit used together.

<!--EndFragment-->
</body>
</html>


## Undoing Things

## Undoing Things
At any stage, you may want to undo something. Here, we’ll review a few basic tools for undoing changes that you’ve made. Be careful, because you can’t always undo some of these undos. This is one of the few areas in Git where you may lose some work if you do it wrong.

One of the common undos takes place when you commit too early and possibly forget to add some files, or you mess up your commit message. If you want to redo that commit, make the additional changes you forgot, stage them, and commit again using the --amend option:

$ git commit --amend

As an example, if you commit and then realize you forgot to stage the changes in a file you wanted to add to this commit, you can do something like this:

$ git commit -m 'Initial commit'
$ git add forgotten_file
$ git commit --amend
You end up with a single commit — the second commit replaces the results of the first.

## Unstaging a Staged File
The next two sections demonstrate how to work with your staging area and working directory changes. The nice part is that the command you use to determine the state of those two areas also reminds you how to undo changes to them. For example, let’s say you’ve changed two files and want to commit them as two separate changes, but you accidentally type git add * and stage them both. How can you unstage one of the two? The git status command reminds you:

$ git add *
$ git status
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

    renamed:    README.md -> README
    modified:   CONTRIBUTING.md
Right below the “Changes to be committed” text, it says use git reset HEAD <file>…​ to unstage. So, let’s use that advice to unstage the CONTRIBUTING.md file:

$ git reset HEAD CONTRIBUTING.md
Unstaged changes after reset:
M	CONTRIBUTING.md
$ git status
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

    renamed:    README.md -> README

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

    modified:   CONTRIBUTING.md
The command is a bit strange, but it works. The CONTRIBUTING.md file is modified but once again unstaged.

## Unmodifying a Modified File
What if you realize that you don’t want to keep your changes to the CONTRIBUTING.md file? How can you easily unmodify it — revert it back to what it looked like when you last committed (or initially cloned, or however you got it into your working directory)? Luckily, git status tells you how to do that, too. In the last example output, the unstaged area looks like this:

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

    modified:   CONTRIBUTING.md
It tells you pretty explicitly how to discard the changes you’ve made. Let’s do what it says:

$ git checkout -- CONTRIBUTING.md
$ git status
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

    renamed:    README.md -> README
You can see that the changes have been reverted.

## Remote

## Adding Remote Repositories
We’ve mentioned and given some demonstrations of how the git clone command implicitly adds the origin remote for you. Here’s how to add a new remote explicitly. To add a new remote Git repository as a shortname you can reference easily, run git remote add <shortname> <url>:

$ git remote
origin
$ git remote add pb https://github.com/paulboone/ticgit
$ git remote -v
origin	https://github.com/schacon/ticgit (fetch)
origin	https://github.com/schacon/ticgit (push)
pb	https://github.com/paulboone/ticgit (fetch)
pb	https://github.com/paulboone/ticgit (push)
Now you can use the string pb on the command line in lieu of the whole URL. For example, if you want to fetch all the information that Paul has but that you don’t yet have in your repository, you can run git fetch pb:

$ git fetch pb
remote: Counting objects: 43, done.
remote: Compressing objects: 100% (36/36), done.
remote: Total 43 (delta 10), reused 31 (delta 5)
Unpacking objects: 100% (43/43), done.
From https://github.com/paulboone/ticgit
 * [new branch]      master     -> pb/master
 * [new branch]      ticgit     -> pb/ticgit
Paul’s master branch is now accessible locally as pb/master — you can merge it into one of your branches, or you can check out a local branch at that point if you want to inspect it. We’ll go over what branches are and how to use them in much more detail in [Git Branching](https://git-scm.com/book/en/v2/ch00/ch03-git-branching).

## Pushing to Your Remotes
When you have your project at a point that you want to share, you have to push it upstream. The command for this is simple: git push <remote> <branch>. If you want to push your master branch to your origin server (again, cloning generally sets up both of those names for you automatically), then you can run this to push any commits you’ve done back up to the server:

$ git push origin master
This command works only if you cloned from a server to which you have write access and if nobody has pushed in the meantime. If you and someone else clone at the same time and they push upstream and then you push upstream, your push will rightly be rejected. You’ll have to fetch their work first and incorporate it into yours before you’ll be allowed to push. See [Git Branching](https://git-scm.com/book/en/v2/ch00/ch03-git-branching) for more detailed information on how to push to remote servers.

## Inspecting a Remote
If you want to see more information about a particular remote, you can use the git remote show <remote> command. If you run this command with a particular shortname, such as origin, you get something like this:

$ git remote show origin
* remote origin
  Fetch URL: https://github.com/schacon/ticgit
  Push  URL: https://github.com/schacon/ticgit
  HEAD branch: master
  Remote branches:
    master                               tracked
    dev-branch                           tracked
  Local branch configured for 'git pull':
    master merges with remote master
  Local ref configured for 'git push':
    master pushes to master (up to date)

## Renaming and Removing Remotes
You can run git remote rename to change a remote’s shortname. For instance, if you want to rename pb to paul, you can do so with git remote rename:

$ git remote rename pb paul
$ git remote
origin
paul
It’s worth mentioning that this changes all your remote-tracking branch names, too. What used to be referenced at pb/master is now at paul/master.

If you want to remove a remote for some reason — you’ve moved the server or are no longer using a particular mirror, or perhaps a contributor isn’t contributing anymore — you can either use git remote remove or git remote rm:

$ git remote remove paul
$ git remote
origin
Once you delete the reference to a remote this way, all remote-tracking branches and configuration settings associated with that remote are also deleted.


## Branching -- 

## Creating a New Branch

What happens when you create a new branch? Well, doing so creates a new pointer for you to move around. Let’s say you want to create a new branch called testing. You do this with the git branch command:

$ git branch testing
This creates a new pointer to the same commit you’re currently on.

How does Git know what branch you’re currently on? It keeps a special pointer called HEAD. Note that this is a lot different than the concept of HEAD in other VCSs you may be used to, such as Subversion or CVS. In Git, this is a pointer to the local branch you’re currently on. In this case, you’re still on master. The git branch command only created a new branch — it didn’t switch to that branch.

ou can easily see this by running a simple git log command that shows you where the branch pointers are pointing. This option is called --decorate.

$ git log --oneline --decorate

## Switching Branches

To switch to an existing branch, you run the git checkout command. Let’s switch to the new testing branch:

$ git checkout testing
This moves HEAD to point to the testing branch.

## Deleting a Branch 

command git branch -d branchName

## Basic Merging

$ git checkout master
Switched to branch 'master'
$ git merge iss53

## Git Merge Conflicts

<html>
<body>
<!--StartFragment--><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Anything that has merge conflicts and hasn’t been resolved is listed as unmerged. Git adds standard conflict-resolution markers to the files that have conflicts, so you can open them manually and resolve those conflicts. Your file contains a section that looks something like this:</p></div><div class="listingblock" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-html" data-lang="html" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">&lt;&lt;&lt;&lt;&lt;&lt;&lt; HEAD:index.html
&lt;div id="footer"&gt;contact : email.support@github.com&lt;/div&gt;
=======
&lt;div id="footer"&gt;
 please contact us at support@github.com
&lt;/div&gt;
&gt;&gt;&gt;&gt;&gt;&gt;&gt; iss53:index.html</code></pre></div></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">This means the version in<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">HEAD</code><span> </span>(your<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">master</code><span> </span>branch, because that was what you had checked out when you ran your merge command) is the top part of that block (everything above the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">=======</code>), while the version in your<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">iss53</code><span> </span>branch looks like everything in the bottom part. In order to resolve the conflict, you have to either choose one side or the other or merge the contents yourself. For instance, you might resolve this conflict by replacing the entire block with this:</p></div><div class="listingblock" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-html" data-lang="html" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">&lt;div id="footer"&gt;
please contact us at email.support@github.com
&lt;/div&gt;</code></pre></div></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">This resolution has a little of each section, and the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">&lt;&lt;&lt;&lt;&lt;&lt;&lt;</code>,<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">=======</code>, and<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">&gt;&gt;&gt;&gt;&gt;&gt;&gt;</code><span> </span>lines have been completely removed. After you’ve resolved each of these sections in each conflicted file, run<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">git add</code><span> </span>on each file to mark it as resolved. Staging the file marks it as resolved in Git.</p></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">If you want to use a graphical tool to resolve these issues, you can run<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">git mergetool</code>, which fires up an appropriate visual merge tool and walks you through the conflicts:</p></div><div class="listingblock" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">$ git mergetool

This message is displayed because 'merge.tool' is not configured.
See 'git mergetool --tool-help' or 'git help config' for more details.
'git mergetool' will now attempt to use one of the following tools:
opendiff kdiff3 tkdiff xxdiff meld tortoisemerge gvimdiff diffuse diffmerge ecmerge p4merge araxis bc3 codecompare vimdiff emerge
Merging:
index.html

Normal merge conflict for 'index.html':
  {local}: modified file
  {remote}: modified file
Hit return to start merge resolution tool (opendiff):</code></pre></div></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">If you want to use a merge tool other than the default (Git chose<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">opendiff</code><span> </span>in this case because the command was run on a Mac), you can see all the supported tools listed at the top after “one of the following tools.” Just type the name of the tool you’d rather use.</p></div><div class="admonitionblock note" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

Note | If you need more advanced tools for resolving tricky merge conflicts, we cover more on merging in Advanced Merging.
-- | --


</div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">After you exit the merge tool, Git asks you if the merge was successful. If you tell the script that it was, it stages the file to mark it as resolved for you. You can run<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">git status</code><span> </span>again to verify that all conflicts have been resolved:</p></div><div class="listingblock" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">$ git status
On branch master
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:

    modified:   index.html</code></pre></div></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">If you’re happy with that, and you verify that everything that had conflicts has been staged, you can type<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">git commit</code><span> </span>to finalize the merge commit. The commit message by default looks something like this:</p></div><div class="listingblock" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">Merge branch 'iss53'

Conflicts:
    index.html
#
# It looks like you may be committing a merge.
# If this is not correct, please remove the file
#	.git/MERGE_HEAD
# and try again.


# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
# On branch master
# All conflicts fixed but you are still merging.
#
# Changes to be committed:
#	modified:   index.html
#</code></pre></div></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">If you think it would be helpful to others looking at this merge in the future, you can modify this commit message with details about how you resolved the merge and explain why you did the changes you made if these are not obvious.</p></div><!--EndFragment-->
</body>
</html>Anything that has merge conflicts and hasn’t been resolved is listed as unmerged. Git adds standard conflict-resolution markers to the files that have conflicts, so you can open them manually and resolve those conflicts. Your file contains a section that looks something like this:

<<<<<<< HEAD:index.html
<div id="footer">contact : email.support@github.com</div>
=======
<div id="footer">
 please contact us at support@github.com
</div>
>>>>>>> iss53:index.html
This means the version in HEAD (your master branch, because that was what you had checked out when you ran your merge command) is the top part of that block (everything above the =======), while the version in your iss53 branch looks like everything in the bottom part. In order to resolve the conflict, you have to either choose one side or the other or merge the contents yourself. For instance, you might resolve this conflict by replacing the entire block with this:

<div id="footer">
please contact us at email.support@github.com
</div>
This resolution has a little of each section, and the <<<<<<<, =======, and >>>>>>> lines have been completely removed. After you’ve resolved each of these sections in each conflicted file, run git add on each file to mark it as resolved. Staging the file marks it as resolved in Git.

If you want to use a graphical tool to resolve these issues, you can run git mergetool, which fires up an appropriate visual merge tool and walks you through the conflicts:

$ git mergetool

This message is displayed because 'merge.tool' is not configured.
See 'git mergetool --tool-help' or 'git help config' for more details.
'git mergetool' will now attempt to use one of the following tools:
opendiff kdiff3 tkdiff xxdiff meld tortoisemerge gvimdiff diffuse diffmerge ecmerge p4merge araxis bc3 codecompare vimdiff emerge
Merging:
index.html

Normal merge conflict for 'index.html':
  {local}: modified file
  {remote}: modified file
Hit return to start merge resolution tool (opendiff):
If you want to use a merge tool other than the default (Git chose opendiff in this case because the command was run on a Mac), you can see all the supported tools listed at the top after “one of the following tools.” Just type the name of the tool you’d rather use.

Note
If you need more advanced tools for resolving tricky merge conflicts, we cover more on merging in [Advanced Merging](https://git-scm.com/book/en/v2/ch00/_advanced_merging).

After you exit the merge tool, Git asks you if the merge was successful. If you tell the script that it was, it stages the file to mark it as resolved for you. You can run git status again to verify that all conflicts have been resolved:

$ git status
On branch master
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:

    modified:   index.html
If you’re happy with that, and you verify that everything that had conflicts has been staged, you can type git commit to finalize the merge commit. The commit message by default looks something like this:

Merge branch 'iss53'

Conflicts:
    index.html
#
# It looks like you may be committing a merge.
# If this is not correct, please remove the file
#	.git/MERGE_HEAD
# and try again.


# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
# On branch master
# All conflicts fixed but you are still merging.
#
# Changes to be committed:
#	modified:   index.html
#
If you think it would be helpful to others looking at this merge in the future, you can modify this commit message with details about how you resolved the merge and explain why you did the changes you made if these are not obvious.

<html>
<body>
<!--StartFragment--><h2 id="_branch_management" style="margin: 20px 0px 0px; font-weight: bold; color: rgb(241, 78, 50); text-rendering: optimizelegibility; font-size: 18px; line-height: 44px; box-sizing: border-box; font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Branch Management</h2><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Now that you’ve created, merged, and deleted some branches, let’s look at some branch-management tools that will come in handy when you begin using branches all the time.</p></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">The<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">git branch</code><span> </span>command does more than just create and delete branches. If you run it with no arguments, you get a simple listing of your current branches:</p></div><div class="listingblock" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">$ git branch
  iss53
* master
  testing</code></pre></div></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Notice the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">*</code><span> </span>character that prefixes the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">master</code><span> </span>branch: it indicates the branch that you currently have checked out (i.e., the branch that<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">HEAD</code><span> </span>points to). This means that if you commit at this point, the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">master</code><span> </span>branch will be moved forward with your new work. To see the last commit on each branch, you can run<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">git branch -v</code>:</p></div><div class="listingblock" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">$ git branch -v
  iss53   93b412c Fix javascript issue
* master  7a98805 Merge branch 'iss53'
  testing 782fd34 Add scott to the author list in the readme</code></pre></div></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">The useful<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">--merged</code><span> </span>and<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">--no-merged</code><span> </span>options can filter this list to branches that you have or have not yet merged into the branch you’re currently on. To see which branches are already merged into the branch you’re on, you can run<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">git branch --merged</code>:</p></div><div class="listingblock" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">$ git branch --merged
  iss53
* master</code></pre></div></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Because you already merged in<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">iss53</code><span> </span>earlier, you see it in your list. Branches on this list without the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">*</code><span> </span>in front of them are generally fine to delete with<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">git branch -d</code>; you’ve already incorporated their work into another branch, so you’re not going to lose anything.</p></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">To see all the branches that contain work you haven’t yet merged in, you can run<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">git branch --no-merged</code>:</p></div><div class="listingblock" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">$ git branch --no-merged
  testing</code></pre></div></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">This shows your other branch. Because it contains work that isn’t merged in yet, trying to delete it with<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">git branch -d</code><span> </span>will fail:</p></div><div class="listingblock" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">$ git branch -d testing
error: The branch 'testing' is not fully merged.
If you are sure you want to delete it, run 'git branch -D testing'.</code></pre></div></div><div class="paragraph" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">If you really do want to delete the branch and lose that work, you can force it with<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">-D</code>, as the helpful message points out.</p></div><div class="admonitionblock tip" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

Tip | The options described above, --merged and --no-merged will, if not given a commit or branch name as an argument, show you what is, respectively, merged or not merged into your current branch.You can always provide an additional argument to ask about the merge state with respect to some other branch without checking that other branch out first, as in, what is not merged into the master branch?$ git checkout testing $ git branch --no-merged master   topicA   featureB
-- | --


</div><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3 id="_changing_a_branch_name" style="margin: 0px; font-weight: bold; color: rgb(78, 68, 60); text-rendering: optimizelegibility; line-height: 33px; font-size: 16px; box-sizing: border-box; font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Changing a branch name</h3><div class="admonitionblock caution" style="box-sizing: border-box; color: rgb(78, 68, 60); font-family: &quot;Roboto Slab&quot;, &quot;DejaVu Serif&quot;, Georgia, &quot;Times New Roman&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(252, 252, 250); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

Caution | Do not rename branches that are still in use by other collaborators. Do not rename a branch like master/main/mainline without having read the section "Changing the master branch name".
-- | --


</div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Rename your local<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">master</code><span> </span>branch into<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">main</code><span> </span>with the following command:</p></div><div class="listingblock" style="box-sizing: border-box;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">$ git branch --move master main</code></pre></div></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">There’s no local<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">master</code><span> </span>branch anymore, because it’s renamed to the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">main</code><span> </span>branch.</p></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">To let others see the new<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">main</code><span> </span>branch, you need to push it to the remote. This makes the renamed branch available on the remote.</p></div><div class="listingblock" style="box-sizing: border-box;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">$ git push --set-upstream origin main</code></pre></div></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Now we end up with the following state:</p></div><div class="listingblock" style="box-sizing: border-box;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">$ git branch --all
* main
  remotes/origin/HEAD -&gt; origin/master
  remotes/origin/main
  remotes/origin/master</code></pre></div></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Your local<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">master</code><span> </span>branch is gone, as it’s replaced with the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">main</code><span> </span>branch. The<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">main</code><span> </span>branch is present on the remote. However, the old<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">master</code><span> </span>branch is still present on the remote. Other collaborators will continue to use the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">master</code><span> </span>branch as the base of their work, until you make some further changes.</p></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Now you have a few more tasks in front of you to complete the transition:</p></div><div class="ulist" style="box-sizing: border-box;"><ul style="padding: 0px; margin: 15px 0px 15px 40px; list-style: disc; box-sizing: border-box;"><li style="line-height: 16.8px; box-sizing: border-box; margin-top: 5px; font-family: sans-serif; font-size: 1em; text-indent: 0px;"><p style="margin: 5px 0px 11px; font-size: 1em; line-height: 16.8px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Any projects that depend on this one will need to update their code and/or configuration.</p></li><li style="line-height: 16.8px; box-sizing: border-box; margin-top: 5px; font-family: sans-serif; font-size: 1em; text-indent: 0px;"><p style="margin: 5px 0px 11px; font-size: 1em; line-height: 16.8px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Update any test-runner configuration files.</p></li><li style="line-height: 16.8px; box-sizing: border-box; margin-top: 5px; font-family: sans-serif; font-size: 1em; text-indent: 0px;"><p style="margin: 5px 0px 11px; font-size: 1em; line-height: 16.8px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Adjust build and release scripts.</p></li><li style="line-height: 16.8px; box-sizing: border-box; margin-top: 5px; font-family: sans-serif; font-size: 1em; text-indent: 0px;"><p style="margin: 5px 0px 11px; font-size: 1em; line-height: 16.8px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Redirect settings on your repo host for things like the repo’s default branch, merge rules, and other things that match branch names.</p></li><li style="line-height: 16.8px; box-sizing: border-box; margin-top: 5px; font-family: sans-serif; font-size: 1em; text-indent: 0px;"><p style="margin: 5px 0px 11px; font-size: 1em; line-height: 16.8px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Update references to the old branch in documentation.</p></li><li style="line-height: 16.8px; box-sizing: border-box; margin-top: 5px; font-family: sans-serif; font-size: 1em; text-indent: 0px;"><p style="margin: 5px 0px 11px; font-size: 1em; line-height: 16.8px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">Close or merge any pull requests that target the old branch.</p></li></ul></div><div class="paragraph" style="box-sizing: border-box;"><p style="margin: 0px 0px 11px; font-size: 14px; line-height: 22px; user-select: text !important; box-sizing: border-box; font-family: sans-serif; text-indent: 0px;">After you’ve done all these tasks, and are certain the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">main</code><span> </span>branch performs just as the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">master</code><span> </span>branch, you can delete the<span> </span><code style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 1px solid rgb(245, 245, 245); box-sizing: border-box;">master</code><span> </span>branch:</p></div><div class="listingblock" style="box-sizing: border-box;"><div class="content" style="box-sizing: border-box;"><pre class="highlight" style="overflow: auto; font-family: monospace; font-size: 0.9em; background: rgb(238, 238, 238); border: 1px solid rgb(239, 238, 230); border-radius: 3px; color: rgb(51, 51, 51); display: block; line-height: 15.12px; margin: 10px 0px; padding: 2px; box-sizing: border-box;"><code class="language-console" data-lang="console" style="font-family: monospace; font-size: 1em; border-radius: 3px; display: inline; padding: 0px; margin-bottom: 1em; overflow: auto; line-height: 18px; color: rgb(51, 51, 51); background: rgb(238, 238, 238); border: 0px; box-sizing: border-box;">$ git push origin --delete master</code></pre></div></div></div><!--EndFragment-->
</body>
</html>

## Git Rebase

With the rebase command, you can take all the changes that were committed on one branch and replay them on a different branch.

## Reset and Revert

### git reset

* git reset is used when we want to unstage a file and bring our changes back to the working directory. git reset can also be used to remove commits from the local repository.

 command - git reset HEAD <filename>

* 1. git reset –soft HEAD~1 – This command will remove the commit but would not unstage a file. Our changes still would be in the staging area.
* 1. git reset –mixed HEAD~1 or git reset HEAD~1 – This is the default command that we have used in the above example which removes the commit as well as unstages the file and our changes are stored in the working directory.
* 1. git reset –hard HEAD~1 – This command removes the commit as well as the changes from your working directory. This command can also be called destructive command as we would not be able to get back the changes so be careful while using this command.

### Points to keep in mind while using git reset command –

> If our commits are not published to remote repository , then we can use git reset.
> Use git reset only for removing commits that are present in our local directory and not in remote directory.
> We cannot remove a specific commit with the help of git reset , for ex : we cannot say that we want to remove the second commit or the third commit , we can only remove latest commit or latest 2 commits … latest N commits.(HEAD~n) [n here means n recent commits that needs to be deleted].


### git revert

* git revert is used to remove the commits from the remote repository. Since now our changes are in the working directory, let’s add those changes to the staging area and commit them.

command - git revert <commit id of the commit that needs to be removed>

Points to keep in mind – 

* Using git revert we can undo any commit , not like git reset where we could just remove “n” recent commits.


<html>
<body>
<!--StartFragment--><h3 style="box-sizing: border-box; margin: 24px 0px; padding: 0px; border: 0px; font-size: 18.72px; vertical-align: baseline; clear: both; word-break: break-word; color: rgb(255, 255, 255); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: 0.162px; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(19, 20, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; text-align: center;">Difference Table</h3><figure class="table" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; display: block; text-align: justify; color: rgb(255, 255, 255); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(19, 20, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

git checkout | git reset | git revert
-- | -- | --
Discards the changes in the working repository. | Unstages a file and bring our changes back to the working directory. | Removes the commits from the remote repository.
Used in the local repository. | Used in local repository. | Used in the remote repository.
Does not make any changes to the commit history. | Alters the existing commit history, | Adds a new commit to the existing commit history.
Moves HEAD pointer to a specific commit. | Discards the uncommitted changes. | Rollbacks the changes which we have committed.
Can be used to manipulate commits or files. | Can be used to manipulate commits or files. | Does not manipulate your commits or files.

</figure><!--EndFragment-->
</body>
</html>

## Cherry Pick

* git cherry-pick is a powerful command that enables arbitrary Git commits to be picked by reference and appended to the current working HEAD. Cherry picking is the act of picking a commit from a branch and applying it to another. git cherry-pick can be useful for undoing changes. For example, say a commit is accidently made to the wrong branch. You can switch to the correct branch and cherry-pick the commit to where it should belong.

### How to use git cherry pick
To demonstrate how to use git cherry-pick let us assume we have a repository with the following branch state:

    a - b - c - d   Main
         \
           e - f - g Feature
git cherry-pick usage is straight forward and can be executed like:

git cherry-pick commitSha

In this example commitSha is a commit reference. You can find a commit reference by using git log. In this example we have constructed lets say we wanted to use commit `f` in main. First we ensure that we are working on the main branch.

git checkout main

Then we execute the cherry-pick with the following command:

git cherry-pick f

Once executed our Git history will look like:

    a - b - c - d - f   Main
         \
           e - f - g Feature
The f commit has been successfully picked into the main branch

## Merge conflicts

* Merging and conflicts are a common part of the Git experience. Conflicts in other version control tools like SVN can be costly and time-consuming. Git makes merging super easy. Most of the time, Git will figure out how to automatically integrate new changes.

* Conflicts generally arise when two people have changed the same lines in a file, or if one developer deleted a file while another developer was modifying it. In these cases, Git cannot automatically determine what is correct. Conflicts only affect the developer conducting the merge, the rest of the team is unaware of the conflict. Git will mark the file as being conflicted and halt the merging process. It is then the developers' responsibility to resolve the conflict.

### Git commands that can help resolve merge conflicts
* General tools
git status
The status command is in frequent use when a working with Git and during a merge it will help identify conflicted files.

git log --merge
Passing the --merge argument to the git log command will produce a log with a list of commits that conflict between the merging branches.

git diff
diff helps find differences between states of a repository/files. This is useful in predicting and preventing merge conflicts.

* Tools for when git fails to start a merge
git checkout
checkout can be used for undoing changes to files, or for changing branches

git reset --mixed
reset can be used to undo changes to the working directory and staging area.

* Tools for when git conflicts arise during a merge
git merge --abort
Executing git merge with the --abort option will exit from the merge process and return the branch to the state before the merge began.

git reset
Git reset can be used during a merge conflict to reset conflicted files to a know good state

## Stashing

* git stash temporarily shelves (or stashes) changes you've made to your working copy so you can work on something else, and then come back and re-apply them later on. Stashing is handy if you need to quickly switch context and work on something else, but you're mid-way through a code change and aren't quite ready to commit.

* Stashing your work -- The git stash command takes your uncommitted changes (both staged and unstaged), saves them away for later use, and then reverts them from your working copy.

* Re-applying your stashed changes -- You can reapply previously stashed changes with git stash pop

* Viewing stash diffs -- You can view a summary of a stash with git stash show

* Cleaning up your stash -- If you decide you no longer need a particular stash, you can delete it with git stash drop.

## Git Remote

* The git remote command lets you create, view, and delete connections to other repositories. Remote connections are more like bookmarks rather than direct links into other repositories. Instead of providing real-time access to another repository, they serve as convenient names that can be used to reference a not-so-convenient URL

* The git remote command is one piece of the broader system which is responsible for syncing changes. Records registered through the git remote command are used in conjunction with the git fetch, git push, and git pull commands. These commands all have their own syncing responsibilities which can be explored on the corresponding links.

* Viewing git remote configurations - git remote 
* List the remote connections you have to other repositories -- git remote -v

Creating and modifying git remote configurations -- 

* git remote add <name> <url>

* git remote rm <name>

* git remote rename <old-name> <new-name>

## Pull & Push

### git pull

* The git pull command is used to fetch and download content from a remote repository and immediately update the local repository to match that content. Merging remote upstream changes into your local repository is a common task in Git-based collaboration work flows. The git pull command is actually a combination of two other commands, git fetch followed by git merge. In the first stage of operation git pull will execute a git fetch scoped to the local branch that HEAD is pointed at. Once the content is downloaded, git pull will enter a merge workflow. A new merge commit will be-created and HEAD updated to point at the new commit.

git pull <remote> 

### git push

* The git push command is used to upload local repository content to a remote repository. Pushing is how you transfer commits from your local repository to a remote repo. It's the counterpart to git fetch, but whereas fetching imports commits to local branches, pushing exports commits to remote branches. Remote branches are configured using the git remote command. Pushing has the potential to overwrite changes, caution should be taken when pushing.

### Git push usage
* git push <remote> <branch>
* Push the specified branch to , along with all of the necessary commits and internal objects. This creates a local branch in the destination repository. To prevent you from overwriting commits, Git won’t let you push when it results in a non-fast-forward merge in the destination repository.

* git push <remote> --force
Same as the above command, but force the push even if it results in a non-fast-forward merge. Do not use the --force flag unless you’re absolutely sure you know what you’re doing.

* git push <remote> --all
Push all of your local branches to the specified remote.

* git push <remote> --tags
Tags are not automatically pushed when you push a branch or use the --all option. The --tags flag sends all of your local tags to the remote repository.

## GitHub & GitLab

### GitLab

GitLab is a repository hosting manager tool that is developed by GitLab Inc and is used for the software development process. It provides a variety of management by which we can streamline our collaborative workflow for completing the software development lifecycle. It also allows us to import the repository from Google Code, Bitbucket, etc. 
Following are some features of GitLab: 

* Open-source community edition repository management platform.
* Easy Maintaining of a repository on a server.
* Offers tools like Group Milestones, Time Tracking and Issue Tracker, etc. for effective development.
* More Spontaneous User interface and authentication features.
* User Permission and Branch protection are enhanced.

### GitHub

GitHub is a repository hosting service tool that features collaboration and access control. It is a platform for programmers to fix bugs together and host open-source projects. GitHub is designed for the developers and to help them track their changes into a project through the repository. 
Following are some features of GitHub: 

* Specifies milestones and labels to the projects.
* Comparison view between branches is allowed.
* GitHub Pages allows us to publish and host websites within GitHub.
* Syntax highlight feature.
* It allows third-party API integrations for bug tracking and cloud hosting.

## Merge Request / Pull requests

Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch.

## Forking

A fork is a copy of a repository that you manage. Forks let you make changes to a project without affecting the original repository. You can fetch updates from or submit changes to the original repository with pull requests.



 


