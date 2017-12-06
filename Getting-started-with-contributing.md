# Introduction
## Intended Audience
If you are already acquainted with git and github procedures, this page is possibly not for you.

But if this is your first contact to github and development under git, you might want to go through these first steps to learn how a simple contribution can be made to Metamath.

## Get-Modify-Put
In good, ol' times you simply downloaded a file, modified it, and then put it somehow back again as a contribution. Guess what! It is not that simple any more. Collaboration of dozens of contributors across all continents in a timely fashion make repository/version management tools like git indispensable.

This tutorial will show you the bare steps necessary to perform a simple get-modify-put cycle under this environment, starting from scratch. This is enough for occasional contributions, one-time fixes, and other small bandwidth actions. Once you have successfully contributed, you might want to learn how to act more efficiently, but that is beyond the scope of this article.

## Prerequisites
You will need
1. An e-mail address;
2. An internet connection with a download volume of ca. 1 GB;
3. A Linux operating system on your computer;
4. (Possibly) An administrative account to install new software;
5. A usual internet browser installed;
6. 1 GB of free hard disk storage;
7. Roughly 2 hours of time. The download of the repository (several hundred of MB) will hopefully go unattended, but your internet connection may be blocked for some time.

# Glossary explanations
## Repository
The files Metamath consists of are organized in a directory. But unlike a common directory, a git repository contains beside the files also history information about how the files developed into their current state. Moreover, a file may exist in parallel in several versions, for example, in the original state, and one being modified under work. All this extra information accumulates to a current size of several hundred megabytes. We will later go and download a Metamath repository, so be prepared to set aside sufficient resources to do so.
## Branch
The original files of Metamath (called "master") cannot be modified by normal contributors. In a development environment your modifications could too easily overwrite meanwhile contributions of others and vice versa. Instead you work on a snapshot of the Metamath files copied for your own purposes. This copying creates an independent branch of Metamath usually named after you. Note that this branch can go out of sync to its original, if either you modify your branch, or the master gets modified by others. The process of syncing is called "merging" in git lingo. Updating the "master" with your contributions is done in a final step via a "pull request". You ask a maintainer of the project to merge the master with your modified branch. You are not entitled to do it right away, and the maintainer may reject your request, or postpone its application to a later time.
## Git
The open source program "git" manages a downloaded repository. On your file system a repository appears as a simple directory. The file contents are initially those of the latest version; but you can order git to show an older state, or the modified version of another contributor instead.

In order to contribute, you must have git installed. If it is not already available, in many Linux distributions you need administrative rights to add it.
## Github 
Github, Inc. is a web-based service, hosting repositories of many open-source projects, among them being Metamath. You must be registered with Github as a user to use their services. Strictly speaking, you need the account only to be able to contribute to a repository.

# Preparations
## Step 1: Verify git is installed
On a terminal/console issue the command
`git version`
If you receive an answer like this
`git version 2.7.4`
you can go on with step 2.

### Step 1a: Install git
You need to install git. Follow the instructions of your Linux distribution. On Debian based distributions
`sudo apt-get install git`
will usually do. This is where you need your administrative rights.

## Step 2: Sign in to Github
Open the page [Home page of set.mm](https://github.com/metamath/set.mm) in a different browser tab than this page, so that you can easily switch between this tutorial and web pages described herein.

If you find your icon on the top right corner of the page, and a click on it reveals your user name, you are already signed in and can continue with step 3.

Otherwise, if you already have a Github account, sign in using your credentials.
Else
### Step 2a: Create a Github account
Click on Sign up to create a new account and follow the steps. You need to enter an email address somewhere. This address is not only used during account registration, but later in communication with others commenting on your contributions, and in notifications such as a maintainer accepting your pull request.