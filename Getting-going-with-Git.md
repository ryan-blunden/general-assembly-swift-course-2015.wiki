Learning Git can be hard. Hard and frustrating. This is because until you learn to think about source code control the way Git wants you to, it doesn't really make much sense.

Git is not something that you can learn in one class or even one month. It takes time to get your head around but as it's something that you will likely be working with every day, for the foreseeable future, it's worth investing the time to get to know it.

Below are some resources to help you on your journey with Git. 

**NOTE:** These resources DO NOT help you learning the GitHub application. These are resources specifically about Git itself. These resources though **will** help you understand exactly what the Github app is doing which will be inherently useful.

## Learning
* Git overview - https://rogerdudler.github.io/git-guide/
* Git overview with more detail - http://alistapart.com/article/get-started-with-git
* Writing good commit messages - http://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message
* Git Real - https://www.codeschool.com/courses/git-real
* https://devcenter.heroku.com/articles/gitignore

## Resources
 * Git Cheatsheet - http://www.ndpsoftware.com/git-cheatsheet.html#loc=stash;&sref=https://delicious.com/rybo/search/git
 * Getting Git Right - https://www.atlassian.com/git/
 * Git training materials from GitHub (zip format) - https://github.com/github/training-kit/releases/latest

## Someone who learn Git recently, Soren Frederiksen
Soren is (at time of writing) currently doing an Internship with RabbitBird, focussed on Web Application Development.

The first thing I got Soren to learn was Git and in order to help him learn, I got him to document his experience learning Git basics. You can find this below.

	-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-

	Github
	......

	by Soren Frederiksen
	February 19, 2015

	-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-

	Get Started with Git
	....................

	by Al Shaw
	November 2, 2010

	http://alistapart.com/article/get-started-with-git

		Why Git?
		,,,,,,,,

		- Backup
		- Aid to collaboration
		- Manage changes made by many users

	  Shell commands worth remembering
	  ,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

	  - brew install git = downloads latest version of Git (requires 
	                       Homebrew)

	  - git init         = turns current directory into a repository

	  - rm -rf .git      = turns current directory back into a normal 
	                       folder by removing the hidden ".git" folder 
	                       stored therein

	  - git clone git:   = duplicates the contents of the referenced
	    //git-address.     repository into the current directory,
	    git                creating a new repository in the process

	  - git clone        = Syntax for cloning to a remote server
	  username@host:
	  /path/to/reposit
	  ory

	  - git log          = returns a list of every commit, the commit's
	                       SHA1 hash, its author and its description

	  	Variations:
	  	  - git log --author=AuthorsName
	  	  - git log --pretty=oneline
	  	  - git log --graph --oneline --decorate --all
	  	  		(See as pretty ASCII art tree.)
	  	  - git log --name-status
	  	  		(See only files which have changed.)
	  	  - git log --help
	  	  		(See more possible parameters.)

	  - git diff         = returns what's changed in this version of
	                       the repository (additions are marked with 
	                       "+" and substractions with "-")

	  - git status			 = returns the status of your branch of the repo,
	                       whether it is up-to-date with the master
	                       branch and whether changes made have been
	                       staged or commited

	  - git add <file>   = adds a file to the stage, ready for commit-
	                       ment

	  - git checkout     = discards unstaged changes in current directory

	  - git checkout --  = replaces changes in your working tree with the
	    <filename>         last version stored in the HEAD (for the 
	                       particular file referenced)

	  - git commit       = commits staged changes

	  - git commit -am   = adds files to staging area and commits them
	    "message"          with the associated message

	  - git commit -m    = commits staged changes with the associated
	    "message"          message

	  - git branch       = allows you to view all branches of the 
	                       current repository

	  - git checkout -b  = creates a new "branch" to the current project
	    nameOfNewBranch    and switches focus to that branch

	  - git branch       = also creates a new branch
	    nameOfNewBranch

	  - git checkout     = switches focus to other branch specified
	    otherBranch

	  - git merge        = Merges two branches together
	    branchToBeMerged
	    WithCurrent

	  - git branch -d    = Deletes a branch
	    branchToDelete

	  - git checkout     = Reverts target file to state it was in at the 
	  last someFile        commit (with no undo - use with caution)

	  - git push         = Pushes changes you've made to local repository to
	    origin branch      the branch specified

	  - git remote add   = Connects repository to a remote server
	    origin <server>

	  - git push origin  = Pushes branch to remote server repository
	    <branch>

	  - git pull         = Updates local repository to the newest commit

	  - git diff         = Allows the user to preview changes that will result
	  <source_branch>      from a prospective
	  <target_branch>

	  - git tag 1.0.0    = Tag a software release (the 1b2e1d63ff stands for 
	    1b2e1d63ff         the first 10 characters of the commit id you   
	                       want to reference with your tag.)

	    	Example:

	    		git tag -a v0.1 d186e79

	    		"-a" stands for "annotated," allowing the user to provide
	    		additional information. These are recommended over the simpler,
	    		usually temporary tags. This tag will open a vim file, allowing
	    		the user to enter their annotation.

	    	Additional:

	    		- git tag   = lists all tags
	    		- git show  = shows the specified tag, annotation, contents
	    		  v0.1        of the related file and so on.

	  - git fetch origin = Drops all local changes and commits and fetches 
	    AND                latest history from the server and points local
	    git reset -hard    master branch at it.
	    origin/master

	  - git config       = Use colourful git output
	    color.ui true

	  - git blame        = Show what revision and author last modified each
	    <file>             line of a file

	  - git rm  <file>   = Removes files from the index or from the working 
	    -f (force)         tree and index
	    -r (recursive)

	  Definitions
	  ,,,,,,,,,,,

	  Init       - A command used to turn the current directory into
	               a new repository.
	 
	  Clone      - Duplicates the contents of a directory for manipulation
	               in the local repository or directory

	  Branch     - The creation of a new branch of a repository, which
	               can be merged or kept separate from the master
	               branch

	  SHA1 hash  - A unique string assigned to each commit

	  Interesting facts
	  ,,,,,,,,,,,,,,,,,

	  	"One big hunk of text"
	  	''''''''''''''''''''''
	  	"Git doesn’t actually see your code as discrete files; instead,
			it sees everything in your repository as just one big hunk of 
			text—that’s how it can keep track of diffs (and renames) across 
			files within a repository. Git’s “stupid” nature is part of its 
		  good design. This comes in handy when you’re working on two 
			different features that may happen to be in the same file, and 
			you want to break them into separate commits."

	  	Switching between branches changes files
	  	''''''''''''''''''''''''''''''''''''''''
	  	"Note that when you checkout a branch, the files in your working 
	  	directory will change in place to wherever the code happens to 
	  	be in that branch. By that, I mean that Git will actually “edit” 
	  	your files to match the versions in the branch you are checking 
	  	out, and you’ll see the changes “flip” in your text editor. 
	  	Nothing will be lost as long as it’s committed (in one branch 
	  	or another), just make sure you have saved files in your text 
	  	editor before checking out another branch as your non Git-aware 
	  	changes could be overwritten."

	  	Merging branches
	  	''''''''''''''''
	  	"Let’s suppose we finished our new feature on this new 
	  	development branch, and want to merge it into our master branch 
	  	(because it’s ready to ship). To merge, we always checkout the 
	  	branch we want to merge into and then merge the target branch 
	  	into it:

				prompt> git checkout master
				Switched to branch 'master'prompt> git merge development
				Updating d5c2ed1..9a66cbf
				Fast-forward
				newfile.txt |    3 ++-
			  1 files changed, 2 insertions(+), 1 deletions(-)"

	- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 

	Git - the simple guide
	......................

	by Roger Dudler
	November 2, 2010

	https://rogerdudler.github.io/git-guide/

	 "Three trees"
	 '''''''''''''

		 Your local repository consists of three "trees" maintained by git: 
		 	 - your Working Directory, which holds the actual files. 
		 	 - the Index, which acts as a staging area 
		 	 - the HEAD, which points to the last commit you've made.

	- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 

	Using .gitignore
	................

	November 5, 2014

	https://devcenter.heroku.com/articles/gitignore

	  Don't deploy superfluous files
	  ''''''''''''''''''''''''''''''

	  "The source code for your application, its dependencies, small 
	  static assets (CSS, images), and most config files should be 
	  checked into your Git repo for deploy to Heroku.

		"Anything else, such as log files, large static assets, or 
		SQLite database files should be ignored via one or more 
		.gitignore files in your repo. This will keep the slug size 
		down, speeding up the speed at which new dynos can be started."

		Key example
		'''''''''''

		"Let’s assume you need to ignore the contents of the log and 
		tmp directories. In this example, we’ll use the approach of 
		ignoring *.log within the log folder, and ignoring the tmp 
		folder altogether:
			
			"$ git rm -r -f log
			rm 'log/development.log'
			rm 'log/production.log'
			rm 'log/server.log'
			rm 'log/test.log'
			$ git rm -r -f tmp
			fatal: pathspec 'tmp' did not match any files

			$ mkdir log
			$ echo '*.log' > log/.gitignore
			$ git add log
			$ echo tmp >> .gitignore
			$ git add .gitignore
			$ git commit -m "ignored log files and tmp dir"

	- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 

	5 Useful Tips For A Better Commit Message
	.........................................

	by Caleb Thompson
	April 26, 2013

	http://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message

	  1. The first line of a commit message should always be 50 
	     characters or less.

	  2. To add spell checking, automatic wrapping and the recommended
	     72 (letter) columns to your commit messages, add this line to
	     your "~/.vimrc" file:

	       autocmd Filetype gitcommit setlocal spell textwidth=72

	     (The afforementioned is a settings file - a collection of 
	     preferences for vim. The "rc" in the above stands for
	     "Run Commands".)

	     If this file doesn't already exist, it will have to be
	     created. It's worth noting another edition of this file -
	     a system-created .vimrc, full of default settings - is found
	     in "/Users/soren/.vimrc". It's a bad idea to edit this for a
	     range of reasons. For more, see:

	     	 http://stackoverflow.com/questions/25273075/
	     	 editing-my-vimrc-file-on-a-mac

	  3. Do not use the 'git commit -m "message"' or 'git commit
	     --message="message"' flag. It encourages a bad mindset.
	     For example, this:

	     	  git commit -m "Fix login bug"

	     Is an order of magnitude less useful than this:

	        Redirect user to the requested page after login

					https://trello.com/path/to/relevant/card

					Users were being redirected to the home page after login, which 
					is less useful than redirecting to the page they had originally 
					requested before being redirected to the login form.

					* Store requested path in a session variable
					* Redirect to the stored location after successfully logging 
					in the user

	  4. In a git commit message, answer the following questions:

	  	- Why is this change necessary?
	  	- What side effects does this change have?

	  5. Consider making a link to the issue/story/card in the commit
	     message a standard for your project. This should be done as
	     the first paragraph after the summary, on line three.

	     	 This is the first paragraph.

	     	 https://and-the-url-to-the-relevant-issue-solved.com

	- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - 

	Extra Reading
	.............

		A Note About Hit Commit Messages
		,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

		by Tim Pope
		April 19, 2008

		http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html

		Tim Pope's entry is most useful for its "model Git commit message",
		copied below:

			Capitalized, short (50 chars or less) summary

			More detailed explanatory text, if necessary.  Wrap it to about 72
			characters or so.  In some contexts, the first line is treated as 
			the subject of an email and the rest of the text as the body.  The 
			blank line separating the summary from the body is critical (unless 
			you omit the body entirely); tools like rebase can get confused if 
			you run the two together.

			Write your commit message in the imperative: "Fix bug" and not 
			"Fixed bug" or "Fixes bug."  This convention matches up with commit 
			messages generated by commands like git merge and git revert.

			Further paragraphs come after blank lines.

			- Bullet points are okay, too

			- Typically a hyphen or asterisk is used for the bullet, followed 
			by a single space, with blank lines in between, but conventions 
			vary here

			- Use a hanging indent

		Linus Torvalds is Really Angry
		,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,

		by Linus Torvalds
		May 12, 2012

		https://github.com/torvalds/linux/pull/17#issuecomment-5659933

		The title - improvised by your author - says it all.

		Some of Linus's complaints about the Github web commit message
		interface are perhaps worth noting.

		What is Stashing?
		,,,,,,,,,,,,,,,,,

		http://git-scm.com/book/en/v1/Git-Tools-Stashing

		The article above outlines the following predicament...

			"Often, when you’ve been working on part of your project, 
			things are in a messy state and you want to switch branches 
			for a bit to work on something else. The problem is, you 
			don’t want to do a commit of half-done work just so you can 
			get back to this point later."

		... and proposes the following solution:

			"... the git stash command. Stashing takes the dirty state 
			of your working directory — that is, your modified tracked 
			files and staged changes — and saves it on a stack of 
			unfinished changes that you can reapply at any time."

		The thing to do in the situation above - to avoid both
		commiting and losing half-done work - is to the following:

			git stash

		This should output a message like the following, provided
		there are changes staged or unstaged and waiting on a
		commit.

			Saved working directory and index state WIP on master: 
			b75063c Add additional text line to readme as exercise
			HEAD is now at b75063c Add additional text line to 
			readme as exercise

		This renders our working directory "clean" - that is,
		without any changes staged or unstaged and waiting on
		a commit - resulting in the following output upon the
		input of the command "git status":

			git status
			# On branch master
			nothing to commit, working directory clean

		To see which stashes are stored, type:

			git stash list

		This should result in (for example):

			stash@{0}: WIP on master: 049d078 added the index file
			stash@{1}: WIP on master: c264051 Revert "added file_size"
			stash@{2}: WIP on master: 21d80a5 added number to log

		These stashes can be reapplied using the following commands:

			- First, if you want to apply to most recently stashed
			  change, you simply type:

			  	git stash apply

			- Second, if you want to apply a particular stash other
			  than the most recent, you simply type:

			  	git stash apply stash@{2}

			- Third, if you want to apply a stash AND restage the
			  contents of the change stashed, you include the following
			  "--index" option:

			  	git stash apply [ stash@{2} ] --index

		Upon doing so, you'll find Git modifies the files that were
		uncommited when the files were stashed. (Or find that Git
		has attempted to do so - the process can be unsuccessful and
		such stashes remain on the stash list.)

		To remove a stash from the stash list, one can type the 
		following:

			- First, to remove the stash from the list, type:

					git stash drop stash@{2}

			- Second, to apply a stash and then immediately drop it
			  from your statch, then type:

			  	git stash pop stash{2}

		To undo the application of a stash is complicated, but
		possible. What we need to do is:

			a) retrieve the patch associated with a stash, and
			b) apply it in reverse

		Thus:

			git stash show -p stash@{0} | git apply -R

		Or (if we don't specify a stash, the most recent is
		assumed):

			git stash show -p | git apply -R

		It's even post to write an alias for this command, so we
		need not write it out every time (the following is one line):

			git config --global alias.stash-unapply 
			'!git stash show -p | git apply -R'

		You can even make a branch from a stash. Thus:

			git stash branch testchanges

			Interesting Stash Facts
			'''''''''''''''''''''''

			"You can save a stash on one branch, switch to another 
			branch later, and try to reapply the changes."

			"You can also have modified and uncommitted files in your 
			working directory when you apply a stash — Git gives you 
			merge conflicts if anything no longer applies cleanly."

	-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-

	Challenges
	..........

	1. Commit all the files in your Quiz Fighter project, ensuring 
	   that files like .DS_Store from OS X are not included.

	   	  This was done without issue through sourceTree. Though the
	   	  directory concerned did contain a .DS_Store file, it seems
	   	  sourceTree is smart enough to ignore it.

	   	  If we were doing this manually or wanted to exclude files
	   	  that sourceTree didn't know to ignore, we would perform
	   	  this operation in three steps:

	   	  	1. First, we'd remove the files (or directories) 
	   	  	   concerned from the working tree and index of the 
	   	  	   git project.

	   	  	   We'd do this using the following command:

	   	  	     git rm -r -f excludedFile.txt

	   	  	   See the notes above and the following link for more
	   	  	   on what git rm and the options above do:

	   	  	     http://git-scm.com/docs/git-rm

	   	  	2. Second, we'd echo the names of the files concerned
	   	  	   and channel the results into our .gitignore file.

	   	  	   This will create or add to what is (effectively) a
	   	  	   list of files git knows the ignore.

	   	  	     echo excludedFile.txt > .gitignore

	   	  	3. Third, we stage and commit our changes to the 
	   	  	   .gitignore file:

	   	  	     git add .gitignore
	   	  	     git commit -m "Some commit message."

	2. Push the changes to master.

			 This was initially done through sourceTree, but, again,
			 it pays to know how to do these things from the command
			 line - indeed, it can be faster.

			 To push the commits described, one would type the 
			 following:

			   git push

	3. Make changes to several files (doesn’t matter what, adding 
	   a space will do) but only stage 1 of them for committing.

	     I fooled around with the readme and index.html files. The
	     readme - a file I was far more willing to meddle with -
	     had its changes staged...

	       git add README.md

	     ... and then commited ...

	       git commit

	4. Commit this staged file.

	     This was initially done through sourceTree, but to do it
	     using the command line, one would type the following:

	       git commit

	5. Push to master

	     These changes were pushed to the master by typing...

	       git push

	     ... and I later tried ...

	       git push origin

	     ... which also seemed to work.     

	6. Stash the files that have been changed.

	     To stash the files mentioned, simply type:

	       git stash

	7. Unstash these changes.

	     If "unstash" means to remove the changes from the stash
	     without applying them, then one types:

	       git stash drop 

	     ... or, if you want to specify the stash concerned ...

	       git stash drop stash@{2}

	     If "unstash" means to take the changes off the shelf and
	     apply them to one's project again, one type:

	       git stash apply

	     ... or, if you want to specify the stash concerned ...

	       git stash apply stash@{2}

	8. Revert the changes in one of the files, leaving the rest 
	   changed.

	     This question might be referring to the changes wrought
	     by the application of the stashes above, or it might be
	     entirely stash-unrelated.

	     First, I'm going to assume it is very much stash-related.

	     To undo the application of a stash is complicated, but
			 possible. What we need to do is:

				 a) retrieve the patch associated with a stash, and
				 b) apply it in reverse

			 Thus:

				 git stash show -p stash@{0} | git apply -R

			 Or (if we don't specify a stash, the most recent is
			 assumed):

				 git stash show -p | git apply -R

			 Second, I'm going to assume it is quite the opposite.

			 To undo changes made to a particular file - to be more 
			 exact, to revert said file back to the version stored in 
			 the head - one types the following:

			   git checkout revertThisFile.txt

	9. Commit the remaining files that have changes. Push to master.

	     To do so, type:

	       git commit

	10. Tag the current commit as “version 0.1”.

	      This can be done in sourceTree, but the more exciting way
	      to do it is from the command line.

	      First, one needs to find the first 10 characters of the 
	      commit ID we want to tag (in my case, "d186e79").

	      Second, we want to type the following:

	        git tag -a v0.1 d186e79

	      The "a" above prescribes an "annotated" tag, which is the
	      preferred kind, generally.

	11. Checkout the repository at the first commit version.

			  To do this, we first need to find the SHA1 hash for the 
			  initial commit (in our case, e8b79e7).

			  Next, to perform the checkout itself:

			    git checkout e8b79e7

	12. Then checkout the repository at HEAD.

	      To return the repository to its prior position, one would
	      type the following:

	        git checkout master

	-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-

	Resources
	.........

	  Getting Git Right
	  ,,,,,,,,,,,,,,,,,

	  by Atlassian

	  https://www.atlassian.com/git/

	  A mixture of tips and tutorials published by Australian
	  tech company Atlassian.

	  Git Cheatsheet
	  ,,,,,,,,,,,,,,

	  by NDP Software

	  http://www.ndpsoftware.com/git-cheatsheet.html#loc=stash;
	  &sref=https://delicious.com/rybo/search/git

	  An interactive cheatsheet for Git.

	-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-