## 1. Hello Git

Git is a software that allows you to keep track of changes made to a project over time. Git works by recording the changes you make to a project, storing those changes, then allowing you to reference them as needed. Probably you have it already installed (check it via `git --version`), otherwise just follow these [steps](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

Let's create a folder called `git_HandsOn` and move to it. Then, you can use your favourite text editor (e.g. `nano` or `vim`) to create a python3 script called `seqClass.py` with the following content: 

```python
#!/usr/bin/env python

import sys, re
from argparse import ArgumentParser

parser = ArgumentParser(description = 'Classify a sequence as DNA or RNA')
parser.add_argument("-s", "--seq", type = str, required = True, help = "Input sequence")

if len(sys.argv) == 1:
    parser.print_help()
    sys.exit(1)

args = parser.parse_args()

if re.search('^[ACGTU]+$', args.seq):
    if re.search('T', args.seq):
        print ('The sequence is DNA')
    elif re.search('U', args.seq):
        print ('The sequence is RNA')
    else:
        print ('The sequence can be DNA or RNA')
else:
    print ('The sequence is not DNA nor RNA')
```

(Ensure that you have istalled python3 and that the `python` command points to it by typing `python --version`. Otherwise run `sudo apt install python3` followed by `sudo apt install python-is-python3`)

Imagine that you have written this simple script to determine whether a sequence is RNA or DNA. To use it, you can try:

```shell
python seqClass.py -s AGTG
# The sequence is DNA
python seqClass.py -s ACGUA
# The sequence is RNA
```
However, you realize it has some flaws that you would like to fix:

```shell
python seqClass.py -s agtg
# The sequence is not DNA nor RNA
python seqClass.py -s UTUT
# The sequence is DNA
```

We will learn the basics of Git by using it to keep track of the changes done in this simple python script. 

## 2. Basic Git workflow

###  git init 

Now that we have started working on our script, let’s turn the `git_HandsOn` directory into a Git project. We do this using:

```shell
git init
```
The word _init_ means _initialize_. The command sets up all the tools Git needs to begin tracking changes made to the project.  

___Task 1:___ Initialize an empty Git repo in the `git_HandsOn` folder. Notice the message `Initialized empty Git repository in: /path/to/git_hands_on/.git/`. Explore the content of the `.git` folder.  

### git status
As you modify `seqClass.py`, you will be changing the contents of the working directory. You can check the status of those changes with:
 
```shell
git status
```
___Task 2:___ Check the status of the `git_HandsOn` project. In the output, notice the file in red under _untracked_ files. _Untracked_ means that Git sees the file but has not started tracking changes yet.

___Hint:___ Review the basic Git workflow in our [slides](https://docs.google.com/presentation/d/1NSdcUfEMoIstWBQibAjilGwoFR3n82w6DtPn-6iJUYk/edit?usp=sharing)!  

### git add

In order for Git to start tracking `seqClass.py`, the file needs to be added to the staging area.
We can add a file to the staging area with:

```shell
git add <file>
```

___Task 3:___ Add `seqClass.py` to the staging area and check the status of the project. In the output, notice that Git indicates the changes to be committed with `new file: seqClass.py` in green text. Here Git tells us the file was added to the staging area.

___Hint:___ You can use `git add <file1> <file2>` to add more than one file to the staging area. To add all the files use `git add *`.

### git commit
A commit permanently stores changes from the staging area inside the repository. To commit the changes in your file(s) you can use:

```shell
git commit -m "user-defined message"
```

If it is the first time that you make a Git commit, you may be asked to modify some configuration options (see below), please do it as requested. 

```
*** Please tell me who you are

Run
  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.
```

Note that you do not need to specify your _real_ name and e-mail address.

___Task 4:___ Make your first commit!  
___Hint:___ You can add a brief (maximum 50 char) message, in quotes, using the option `-m`. You can use `git status` to make sure there is nothing else to commit.

### git diff

Remember that we wanted fix some flaws in our script. Among them, it seems not to deal well with lower-case sequences. Let's fix it by converting to upper-case the input sequence. Now the script should look like:

```python
#!/usr/bin/env python

import sys, re
from argparse import ArgumentParser

parser = ArgumentParser(description = 'Classify a sequence as DNA or RNA')
parser.add_argument("-s", "--seq", type = str, required = True, help = "Input sequence")

if len(sys.argv) == 1:
    parser.print_help()
    sys.exit(1)

args = parser.parse_args()

args.seq = args.seq.upper()                 # Note we just added this line
if re.search('^[ACGTU]+$', args.seq):
    if re.search('T', args.seq):
        print ('The sequence is DNA')
    elif re.search('U', args.seq):
        print ('The sequence is RNA')
    else:
        print ('The sequence can be DNA or RNA')
else:
    print ('The sequence is not DNA nor RNA')
```
Notice that now this should work properly:

```shell
python seqClass.py -s agtg
```

Since the file is tracked, we can check the differences between the working directory and the staging area with:  

```shell
git diff <file>
```

___Task 5:___ use this command to check the difference between the working directory and the staging area. 
Changes to the file are marked with a `+` and are indicated in green. Then commit the changes in `seqClass.py`.  
___Hint:___ Remember you should add the changes to the staging area before _committing_ using `git add <file>`. 

### git log

Often with Git, you'll need to refer back to an earlier version of a project. Commits are stored chronologically in the repository and can be viewed with: 

```shell
git log
```
___Task 6:___ log a list of your commits. In the output, notice 1) a 40-character code, called a SHA, that uniquely identifies the commit (in orange), 2) the commit author, 3) the date and time of the commit and 4) the commit message.  
___Hint:___ You may need to type `q` to exit the `log` mode.

## 3. Backtracking
When working on a Git project, sometimes we make changes that we want to get rid of. Git offers a few eraser-like features that allow us to undo mistakes during project creation. 

### The HEAD commit
In Git, the commit you are currently on is known as the HEAD commit. In many cases, the most recently made commit is the HEAD commit. To see the HEAD commit, enter:

```shell
git show HEAD
``` 

The output of this command will display everything the git log command displays for the HEAD commit, plus all the file changes that were committed.

___Task 6:___ Display the last commit using `git show HEAD`.   
___Hint:___ You can actually substitute 'HEAD' by any commit using the first characters of its SHA.

### git checkout

What if you decided to make a change in your script, but then realized you wanted to discard that change?
You could rewrite the line how it was originally, but what if you forgot the exact wording? The command:

```shell
git checkout HEAD <file>
```
will restore the file in your working directory to look exactly as it did when you last made a commit. 

___Task 7:___ Edit your script to modify the message it prints when the sequence is not RNA nor DNA. Monitor the change using `git status`. Then, undo it using `git checkout`.   
__Hint:__ You can actually substitute HEAD by any commit using the first characters of its SHA.

At this stage, you may also find useful commands such as `git rm` or `git clean` (review our [slides](https://docs.google.com/presentation/d/1NSdcUfEMoIstWBQibAjilGwoFR3n82w6DtPn-6iJUYk/edit?usp=sharing)).

A much more general use of this command allows you to __check out an old version__ of your working directory (`git checkout <SHA>`) or a file (`git checkout <SHA> <file>`). You can return to `master` using `git checkout master`. Try it!
 
### git reset 

What if, before you commit, you accidentally delete an important line from your script? Unthinkingly, you add the file to the staging area. However, you do not want to commit this change! You can unstage that file from the staging area using:

```shell
git reset HEAD <file>
```
___Task 8:___ Remove any line from your script. Then, add the changes to the staging area, and undo this action using `git reset`. Use `git status` to monitor these steps.
___Hint:___ This command resets the file in the staging area to be the same as the HEAD commit. It does not discard file changes from the working directory, it just removes them from the staging area, so you will need to use `git checkout` to recover the erased line in your working directory!. 

### git revert   
Still, if you carry out a change, stage and commit, and then decide that you do not want this edit anymore, you can still revert the change using

```shell
git revert HEAD
```
The new commit is an inverse of the last commit. This technicaly _undoes_ the last commit, although it still exists in the history.

___Task 9:___ Edit your script to modify the help message, stage it and commit. Then use `git revert` to _undo_ your commit.  
__Hint:__ You will be asked to add a message for this action. __Leave the default message and close the editor.__ You can use `git log` to check that `git revert` worked properly. Note that `git revert` __does__ discard file changes from the working directory. (You can actually revert any commit using its SHA). Remember that you can also use `git reset` to remove the last commit (see our [slides](https://docs.google.com/presentation/d/1NSdcUfEMoIstWBQibAjilGwoFR3n82w6DtPn-6iJUYk/edit?usp=sharing)). Which is the difference from git revert? Additionally, you can fix a commit using `git commit -amend` (see our [slides](https://docs.google.com/presentation/d/1NSdcUfEMoIstWBQibAjilGwoFR3n82w6DtPn-6iJUYk/edit?usp=sharing)).

## 4. Branching

### git branch

Up to this point, you have worked with a single Git branch called `master`. Git allows us to create branches to experiment with different versions of a project. Imagine you want to add new features to `seqClass.py`. You could create a new branch and make the changes to that branch only, without affecting the `master` branch.

You can check on which branch you are using

```shell
git branch
```

and create a new branch with

```shell
git branch <branch name>
```

___Task 10:___ Create a new branch named `motif` and check on which branch you are located.  
___Hint:___ the * (asterisk) indicates which branch you are on. 

Currently, the `master` and `motif` branches are identical: they share the same exact commit history. You can switch to the new branch with

```shell
git checkout <branch name>
```

___Task 11:___ Switch branch to `motif`. Verify that you switched branches succesfully and that the commit history of both branches is identical.
___Hint:___ Remember other uses of `git checkout`, such as travelling through the commit history or undoing unstaged changes in the working directory. You may also need to use `git branch` and `git log`. 

Once you switch branch, you are able to make commits on `motif` without impact on `master`.

Imagine that you want to add new functionality to `seqClass.py`: you want it to be able to find simple motifs in our sequences, besides printing the type of molecule (DNA or RNA). 

___Task 12:___ Modify `seqClass.py` to add this new feature, by appending the following code to the end of the script:

```python
if args.motif:
    args.motif = args.motif.upper()
    print(f'Motif search enabled: looking for motif "{args.motif}" in sequence "{args.seq}"... ', end = '')
    if re.search(args.motif, args.seq):
        print("FOUND")
    else:
        print("NOT FOUND")
```

Add also a new `parser.add_argument` line below the existing one parsing the sequence argument:

```python
parser.add_argument("-m", "--motif", type = str, required = False, help = "Motif")
```

Stage and commit the changes in branch `motif`.

You can check that it worked by running, for instance:

```shell
python seqClass.py -s actg
# The sequence is DNA
python seqClass.py -s actg -m tg
# The sequence is DNA
# Motif search enabled: looking for motif 'TG' in sequence 'ACTG'... FOUND
```

### git merge

As you believe that this new feature of `seqClass.py` is very useful, you aim to update `master` with the changes you made to `motif`. `motif` would be the _giver_ branch (it provides the changes) and `master` the _receiver_ branch (it accepts those changes). You can do using it using

```shell
git merge <branch name>
```

___Task 12:___ Switch again to the `master` branch and merge your `motif` branch back to `master`.  
___Hint:___ Notice the output: The merge is a _fast forward_, as there is a _linear path_ from the tip of `master` to `motif`. You can use `git log` to check that the commit history is again identical for both branches.

However, imagine that before merging the `motif` branch, you made some changes in `master`. To simulate this scenario, let's introduce changes in both branches.

___Task 13:___ In the `master` branch, modify the message that `seqClass.py` prints when it __finds__ the motif, add and commit the changes. Then, switch to the `motif` branch and modify the message that `seqClass.py` prints when it __does not find__ the motif, add and commit the changes. Finally, merge the `motif` branch back into `master`.  

___Hint:___ Notice this is a 3-way merge: there is not a linear path and therefore a dedicated commit will be used to join the two histories. 

But what would happen if we modify exactly the same line in both branches and then try to merge them?

___Task 14:___  Repeat the previous task but modifying in both cases the message that `seqClass.py` prints when it __finds__ the motif.  

___Hint:___ When merging, you should get the following error:

```
CONFLICT (content): Merge conflict in seqClass.py
Automatic merge failed; fix conflicts and then commit the result.
```

You have made commits on separate branches that alter the same line in conflicting ways. Now, when you try to merge `motif` into `master`, Git does not know which version of the file to keep! This is called ___merge conflict___, and should be resolved manually. 

In the text editor, look at `seqClass.py`. Git uses markings to indicate the HEAD (`master`) version of the file and the `motif` version of the file, like this:

```
<<<<<<< HEAD 
master version of line 
======= 
motif version of line 
>>>>>>> motif
```

Git asks us which version of the file to keep: the version on `master` or the version on `motif`. We will keep the version on `motif`. 

___Task 15:___ Delete the content of the line as it appears in the `master` branch as well as all Git's special markings including the words `HEAD` and `motif`. Then save the file, add and commit your changes.

In Git, branches are usually a mean to an end. You create them to work on a new project feature, but the final goal is to merge that feature back into the `master` branch. After the branch has been integrated into `master`, it has served its purpose and can be deleted. 

___Task 16:___ Delete the `motif` branch.  

___Hint:___ You can use `git branch -d <branch name>` for that.


## 5. Working with remote repositories

Even if during this course we will work just with one collaborator (that's yourself!), it is important to introduce the concept of the _remote repository_. Essentially, _remote repositories_ are versions of your project that are hosted somewhere so that they are accessible to you and your collaborators from different locations. This _somewhere_ is usually the Internet, but it can also be your local machine. For us, it will be our GitHub repository. GitHub provides a more user-friendly manner to browse your commits and have a look at the changes in your files. Before continuing with the hands-on, please create a [GitHub](https://github.com/) account.

### Create a repository on GitHub
Create an empty repository in your GitHub account named `git_HandsOn`. Make sure that it is a _public_ repository and _does not_ contain a `README.md`. Make it a remote repository for the local repository you have been working with, using:

```shell
git remote add origin https://github.com/username/git_HandsOn
git push -u origin master
```
Notice you should substitute _username_ in the previous command with your actual user name. This step needs to be done only once. You will be prompted to introduce your GitHub username and a [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) (you need to create one, please choose *classic*) as password. When done, you will be able to see your repository at GitHub! 

### git push

When you commit the changes in your file(s), this action takes place in the local repository. However, you often want to update those changes in your remote repository. You can do so with:

```shell
git push
```
___Task 17:___ Edit your script to add some comment lines explaining what every piece of code does, stage it and commit. Then push the commits to your remote repository. The changes will be visible at GitHub.


### git pull

Even if we will not deal with collaborative projects during this course, it may happen that you make some commits through the GitHub webpage (yes, you can do it too!). In that case, these commits would be stored in your GitHub repository, but not in your local repository. Thus, you need to update your local repository accordingly using:

```shell
git pull
```

___Task 18:___ Through the GitHub webpage, add a README.md file explaining the usage of the script `seqClass.py` and commit. It can contain just a line, or something more elaborated. Then, `pull` the commit to your local repository.

___Hint:___ If you want to learn more about _Markdown_ language you can have a look at this [cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet). Notice that you would not be able able to push any change made at local level before pulling the changes from your GitHub repo.

### git clone

You can get a local copy of other people's public GitHub repositories using:

```shell
git clone https://github.com/username/repo
```

___Task 20:___ Clone the `ggsashimi` repository from `guigolab`. 


## 6. Exercises

___Exercise 1:___ 
- Make a new branch called `fix` and move to it.
- **Fix** the `seqClass.py` script so that it is able to classify correctly **any** RNA or DNA sequence.
- Merge the `fix` branch back to `master`.
- Make sure you **add comments** to explain your changes.
- Stage and commit the changes on `master` in your local repository.
- Push your commits on `master` to your GitHub repository. 
- Stage, commit and push your changes in the `fix` branch to your GitHub repository. 
- Together with a classmate, collaborate using Git and GitHub to create and modify a python script that computes, given a DNA or RNA sequence, the percentage of each nucleotide.