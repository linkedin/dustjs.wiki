# How to start?

Here are the steps to get you started.

## Step 1
### Get the code from github! 

For this, you will need a github account,? If you do not have one already, create one [here](https://github.com/signup/free). After creating your github account, fork the dust repository and get your own copy where you can play with it.

### How to get the code?

     git clone git://github.com/yourForkName/dustjs.git 

You will find the url easily at the top of the github page. You can use the http url if you haven't configured your ssh keys but we recommend to configure your ssh keys in github and use the ssh url)

## Step 2

### Start working!

What are you going to change in dustjs? are you going to fix a bug or develop a new feature? Either ways create a new branch. 

      git checkout -b "branchName"

## Step 3:

### Make the changes!

If you are writing new code for dustjs please don't forget to follow the js doc conventions. Ok you know nothing about js conventions, you could start reading [here](https://github.com/linkedin/idiomatic.js).

## Step 4:

### Push your changes!

  Well let's start by committing the changes locally.

  * Now show me the files changed

         git status

  * Now add each changed file to commit

         git add fileName`

  * Commit your changes locally

         git commit -m "this is a message that describes perfectly what I did"

If you fixed an issue with your changes and you want to close it, don't forget to mention the issue in the commit message. For example if you want to close the issue 123 you should add "GH-123".

  * Send the committed changes to your github repository`

        git push origin branchName` **(this is the name used in the Step 2)**

Follow to the next step just if you want to share your changes with the dust community.

## Step 5

### Create a pull request!

  Did you add unit tests for your changes?. If not, it is time to add them because we are not going to merge any pull request without unit tests and documentation. 

  If you don't know how to create unit test for dust, don't worry we have a real good wiki, beside you will find a readme file for test in the test folder.

  Now with the unit test created and passing, we only have to open your github dust page, and press the button "Pull request". 

  You will add a great description explaining:
 
    * Why you decide to implement this feature.
    * In which cases it will be useful.
    * How to use it (if it is needed) 

After that press the send button.

  Congratulation, you have sent your first pull request. 

# Contribute again !!
Are you planning to contribute again with dustjs-linkedin but your fork is legacy. Stop don't delete it, just update it!

## Step 1

### Add a new Remote

    git remote add remoteName repoUrl

## Step 2
    
### Fetch it

     git fetch remoteName

## Step 3
    
### Merge it into your current branch

     git merge remoteName/branchName

## Step 4
    
### Push it

     git push origin branchName 

## Step 5
    
Make your changes and then follow the steps mentioned above to share your changes. 

# Github tricks!

## Compare two branches.

You can easily diff two branches. Using a special url you can do a quick diff of the changes between two branches, see the list of commits, and which files have changed.

This is usefull when you want to have an overview of the work.The url to compare branches is : 
    RepoUrl/compare/branchName...AnotherBranchName
    
    https://github.com/jairodemorais/dustjs/compare/master...issue106