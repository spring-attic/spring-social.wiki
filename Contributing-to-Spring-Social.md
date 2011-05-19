p. Suppose that you've been developing with Spring Social and want to work with us to make it better. That's great! We can't wait to see what you come up with!

p. Fortunately, because Spring Social's source is hosted in GitHub, you're empowered to work on your changes and then submit them for consideration to be merged into the master branch. Unlike other version control systems where submitting changes involves creating a patch file, with Git you perform your work in your own clone of the repository and then send a request for your work to be merged. Here's how:

h1. Step-by-step (the short version)

# Fork the project on GitHub (click the Fork button )
# Clone your fork locally (<code>$ git clone --recursive git@github.com:you/spring-social.git</code>)
# cd into your local repository (<code>$ cd spring-social</code>)
# Link with the upstream repository (<code>$ git remote add upstream git://github.com/spring-social/spring-social.git</code>)
# Create a branch for your work (<code>$ git checkout -b my-work</code>). Choose a name more appropriate to the work you're doing than "my-work".
# Develop on your branch (not on master!)
# Commit changes to the branch (<code>$ git add . ; git commit -m 'commit message'</code>)
# Sync up with upstream to keep your working copy's master branch and issue branch up to date: (<code>$ git fetch upstream; git checkout master; git rebase upstream/master; git checkout my-work; git rebase master</code>)
# Repeat steps 6-8 until your work is complete
# Push your changes to GitHub (<code>$ git push origin my-work</code>)
# Send us a pull request on GitHub (click the Pull Request button)

h1. Step-by-step (the long version)

p. If you're new to git and GitHub, you may need to do some additional setup to get started. Here's a more detailed version of the instructions to help you get started with GitHub.

h2. Create an account on GitHub and setup your SSH public key

p. Create a free account on GitHub and log in. 

p. In order for you to be able to push changes from your machine to GitHub, you'll need to register an SSH public key with GitHub. Follow "GitHub's setup instructions":http://help.github.com/key-setup-redirect to create and setup SSH keys.

h2. Fork the Spring Social project repository

p. When you work on the Spring Social code, you will be working on your own personal copy of the repository by forking the main repository. 

To create your own fork of the project go to "Spring Social's GitHub page"::http://github.com/SpringSource/spring-social and click the "Fork" button near the top of the screen.

h2. Clone your GitHub fork to your development machine

p. Run a clone command against your GitHub fork (substituting your GitHub account name for "you"):

<pre>
<code>
$ git clone --recursive git@github.com:you/spring-social.git 
</code>
</pre>

p. That downloads your copy of Spring Social to a git repository on your development machine. 

p. The --recursive option is important. It tells git to also pull in some custom Gradle build code that's in a separate project. The build will not work without the build code. If you forget to use the --recursive option, you can manually pull in the build code:

<pre>
<code>
$ git submodule init
$ git submodule update
</code>
</pre>

p. Change directory into the new spring-social directory. From there you can build the project: <code>$ gradlew build</code>

h2. Create an branch for your work

p. Before you start working on a new feature or bugfix, create a new branch in your local repository that's dedicated to that one change. For example, suppose you want to fix a provider sign-in problem. Then you might create a branch named "provider-signin-fix" like this:

<pre>
<code>
$ git checkout -b provider-signin-fix
</code>
</pre>

h2. Keep Your Repository Up to Date

p. While you work on your changes, changes will accumulate on the Spring Social master that you originally cloned from. So that you can get the latest updates, you'll need to setup the main Spring Social repository as a remote:

<pre>
<code>
$ git remote add upstream git://github.com/spring-social/spring-social.git
</code>
</pre>

p. To verify that the "upstream" remote repository was added...

<pre>
<code>
$ git remote
</code>
</pre>

p. You should see "upstream" listed there along with "origin".

h2. Write some code

p. Edit, build, and test the changes on your development machine. Be sure to write tests for your work!

p. When your work is ready, commit the changes:

<pre>
<code>
$ git add <filename>
$ git commit -m 'Fixed provider sign-in problem' 
</code>
</pre>

p. You'll need to use git add for each file that you created or modified. You can also use <code>git add .</code> to add all files, but be careful to not add anything you don't want shared.

p. Now you can push your new branch to GitHub:

<pre>
<code>
$ git push origin provider-signin-fix
</code>
</pre>

p. You should be able to log into your GitHub account, switch to the branch, and see that your changes have been committed. Then click the Pull button to request that your commits get merged into the Spring Social development trunk.  

h2. Sync up with the main repository

p. Every so often as you work on your changes, you should sync up with the main repository to make sure that you're changes are compatible with the latest state of the Spring Social project:

<pre>
<code>
$ git fetch upstream
$ git checkout master
$ git rebase upstream/master
$ git checkout provider-signin-fix
$ git rebase master
</code>
</pre>

p. You'll definitely need to sync up with the main repository before you finish and submit a pull request. But we recommend that you sync up more often, especially if your work involves several files and/or takes a long time to complete. Doing so will minimize the hassle of resolving conflicts.

p. Should a conflict occur, you'll need to resolve it. Edit the files in conflict and resolve the differences. The conflicts are clearly marked in the files. Then test the changes and commit them.

h2. Send Spring Social a pull request on github

p. After pushing your changes to your GitHub repository and once you're ready to submit your changes to be merged into the Spring Social master, click the "Pull Request" button.

p. Github will notify us about your change. After we review it, we'll either merge it into the master or comment on it with suggestions.

