
Learning Tracking : Git and # parallel programming 


*Topics

-Git/Virtual Environment

-Github wiki


*Achieved

-Clone: Using "clone" from Github repo to our file folder (destination) and open in VScode

-KEY ON VScode to download Clone : Ctrl+Shift+P , then patse the clone link

-Use Command prompt to run code , clicking the warning sign on the left down 

-you have to get in to the file that you cloned by using "cd directory_name"

-RUN "python python_file_name.py" and ENTER 

-Use Git on my desktop and learning some significant keys

-Use keys to create file from "Git Bash"

-Using "git init" key to create "Local Git Repository" 

-Using "git status" to check untracked/tracked files status




And I'm moving this to Git Wiki and take some notes on


Self Learning 1 : Beginner Git & Github Course  "https://youtu.be/X3bQzBhRMKQ"

1.If I make a team project on git server. I can do the project offine and separately on my local computer , this is called "Clone".

2.Then, I can update(sync) on the server using Pull/Merge/Push

3.Git can track versions. If there's new members , they can back using or debugging any of old versions.

4.Key for Git bash (Local)

4.1 checking version : git --version

4.2 clear : clear

4.3 configuration : [key] git config --list

(-Git will display the current configuration settings for the repository.

 -Include user-specific configuration values ex. user's name and email

 -Repository-specific configuration values ex. the remote repository URLs, branch configurations)

4.4 setting User's name and user's email
-name : git config --global user.name "your_user_name"

-email : git config --global user.email "your_user_email" 

5.Git Workflow

5.1 (Working Directory , untracked by Git) Create a Project folder and files : You can use Git Bash to create project files 

(optional)(Working Directory , untracked by Git) Open the project folder on text editor , I use "VS code" as a text editor

5.2 (Working Directory , tracked by Git) Git init : 

 - Using Git to check or inspect the project files informations such as locations

 - Continue to next steps
 
 -Open "Git Bash" At the same project folder to use as a command line 
 
 [Key] git init 

 -it shows "(master)" in git bash command line

 -it shows a folder name ".git" in our project folder 

 -Before we use "git init" , still doesn't track any files

 -After we use "git init" , "start" the fist step to track files 
 
 -But git status still show as untracked files

 -meaning we have created "Git repository" on our "local" 

 [Key] git status

 -show files status , if there's any "tracked file"

5.3 staging area

 - We just create and use the "staging" area to temporarily work like editing codes , editing versions 

 - But still haven't decided to "perminantly" committed to "Local repository" yet

 [key] git add file_name.file
 
 -Adding the file we choose to staging area (the logal git repository we created)

 -But still not perminantly 

 -Status : tracked file

 -To store editing histories and versions (I still don't understand) 

 [key] git rm --cached file_name.file

 -To remove the file we added from staging area

 [key] git add .

 -To add all the file to "staging area"

 [key] git add *.file

 -Ex. git add *.txt : means add all the .txt file to the staging area

5.4 Local repository

 [key] git commit 

 -To "confirm" the files we "added" , the versions, **the perminantly editing history** from staging area to the local repository

 -You can check the position on branch (such as "master") and the committed files details/id in log later on (using [key] git log)

 [key] git commit -m "message you want to write in the log"

 -To commit with writing message in log

 [key] git log

 -To visit the history about what we've done on the local repo folder 

 -such as add files which is permanantly here and showed up after you commit

 -You can check the position on branch (such as "master") and the committed files details/id in log later on

 [key] git status

 -now, we have commit all the added files , let's check status anfd it say

  "$ git status

  On branch master

  nothing to commit, working tree clean"

5.4.1 Editing the files and changing/updating versions

 -when Deverloper do the work with VScode on their own local PC , the status show "modified files"

 -[meaning] modified file : You have edited the file but you haven't committed to your local repo yet

 -You should [key] git status , and you will see that it show the modified file

 -Then you [key] git add . , to staging area first.

 -finally, you [key] git commit -m "version 2". Added to local repo completed with already updated version.

 [observation] you can choose which files to add in staging area , but when you use [key] git commit , It add all files that already added into staging 
 area to Local repo

5.4.2 Creating file with another git account 

 - Changing user name and email on git bash (my own second account)
 
 - do the same step , and after committed let's [key] git log , you will see the second acc in local repo log history too

 

 



 




 

 



 
***


