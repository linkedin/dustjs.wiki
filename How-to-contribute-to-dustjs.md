# how to contribute to dustjs

# Contribute :)

Are you planning to contribute with dustjs-linkedin? well here you will find all the steps to start working.

## First:

### Get the code from github! 

  For this, you will need a github account,? If you do not have one already, create one [here](https://github.com/signup/free).

  After creating your github account, fork the dust repository and get your own copy where you can play with it.

### how to get the code?

  git clone YourDustRepoUrl (You will find the url easily at the top of the github page. You can use the http url if you haven't configured your ssh keys but we recommend to configure your
  ssh keys in github and use the ssh url)

## Second:

### Start working!

What are you going to change in dustjs? are you going to fix a bug or develop a new feature? Either ways create a new branch. 

`git checkout -b "branchName"`

## Third:

### Make the changes!

  If you are writing new code for dustjs please don't forget to follow the js doc conventions. Ok you know nothing about js conventions, 
  you could start reading [this](https://github.com/linkedin/idiomatic.js).

## Fourth:

### Push your changes!

  If you are reading this is because i am dead, I am joking :p, if you are reading this is because you have finished your changes and you want to push them.

  Well let's start by committing the changes locally.

`//show me the files changed`

`git status`

`//add each changed file to commit`

`git add fileName`

`//commit your changes locally`

`git commit -m "this is a really impressive message that describes perfectly what I did"`


if you fixed an issue with your changes and you want to close it, don't forget to mention the issue in the commit message. For example if you want to close the issue 123 you should add "GH-123".

`//send the committed changes to your github repository`

`git push origin branchName` **(this is the name used in the step two)**

Follow to the next step just if you want to share your amazing new features with the dust community.

## Fifth:

### Create a pull request!

  Did you add unit tests for your changes?. If not, it is time to add them because we are not going to merge any pull request without unit tests and documentation. 
  we are not joking now, don't send a pull request without unit tests because it will be closed inmediately.

  If you don't know how to create unit test for dust, don't worry we have a real good wiki, beside you will find a readme file for test in the test folder.

  Now with the unit test created and passing, we only have to open your github dust page, and press the button "Pull request". 

  You will add a great description explaining:
 
    * why you decide to implement this feature.

    * In which cases it will be useful.

    * How to use it (if it is needed) 

After that press the send button.

  Congratulation, you have sent your first pull request. 

# Contribute again :) :)
Are you planning to contribute again with dustjs-linkedin but your fork is legacy. Stop don't delete it, just update it!

## First:

### Add a new Remote

`git remote add remoteName repoUrl`

## Second:
    
### Fetch it

`git fetch remoteName`

## Third
    
### Merge it into your current branch

`git merge remoteName/branchName`

## Fourth
    
### Push it

`git push origin branchName`

## Fifth
    
Make your changes and then follow the steps mentioned above to share your changes. 

# Github tricks!

## Compare two branches.

You can easily diff two branches. Using a special url you can do a quick diff of the changes between two branches, see the list of commits, and which files have changed.

This is usefull when you want to have an overview of the work.

The url to compare branches is : **RepoUrl/compare/branchName...AnotherBranchName**

**Example**: https://github.com/jairodemorais/dustjs/compare/master...issue106
