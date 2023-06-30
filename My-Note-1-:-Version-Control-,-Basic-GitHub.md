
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

-Do the workflow , create file , add file , commit file , check diff




And I'm moving this to Git Wiki and take some notes on


Self Learning 1 : Beginner Git & Github Course  "https://youtu.be/X3bQzBhRMKQ"

1.If I make a team project on git server. I can do the project offine and separately on my local computer , this is called "Clone".

2.Then, I can update(sync) on the server using Pull/Merge/Push

3.Basics before Using Bash

-Git can track versions. If there's new members , they can back using or debugging any of old versions.

[key] nano 


<img width="473" alt="nano file" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/bc0dae08-69c5-429e-8c31-9fc0387cb267">



-used as a default command-line editor in some systems.

-Nano is not directly related to Git. 

-It is used for editing files, including Git configuration files or commit messages.



[key] cat



<img width="464" alt="cat file" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/56d5d1c8-4ba6-4f61-9a38-1b201f6e21ab">



-A command in Unix-like systems that stands for "concatenate." 

- It is used to display the contents of files on the command line. 

-While you can use "cat" to view the contents of files tracked by Git, it is not a Git-specific command.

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


<img width="665" alt="a untracked1" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/d9fdf754-95e1-4cb9-9090-a550f4c6988f">



5.2 (Working Directory , tracked by Git) Git init : 

 - Using Git to check or inspect the project files informations such as locations

 - Continue to next steps
 
 -Open "Git Bash" At the same project folder to use as a command line 
 
 [Key] git init 


 <img width="782" alt="git init" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/5b2364f5-dcd7-4df4-a15f-dcb9dd136ec7">


 -it shows "(master)" in git bash command line

 -it shows a folder name ".git" in our project folder 

 -Before we use "git init" , still doesn't track any files

 -After we use "git init" , "start" the fist step to track files 
 
 -But git status still show as untracked files

 -meaning we have created "Git repository" on our "local" 

 [Key] git status

 -show files status , if there's any "tracked file"

5.3 staging area


 <img width="455" alt="git add" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/6be13a3d-b515-4dc6-8063-19669c2909b4">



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



 <img width="395" alt="git commit" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/8e4d33f9-2118-4e14-913a-580f20d3542d">



 [key] git commit 

 -To "confirm" the files we "added" , the versions, **the perminantly editing history** from staging area to the local repository

 -You can check the position on branch (such as "master") and the committed files details/id in log later on (using [key] git log)

 [key] git commit -m "message you want to write in the log"

 -To commit with writing message in log

 [key] git log



<img width="471" alt="git log" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/b6511fbf-890e-4c44-9ded-d2b2d171e407">



 -To visit the history about what we've done on the local repo folder 

 -such as add files which is permanantly here and showed up after you commit

 -You can check the position on branch (such as "master") and the committed files details/id in log later on

 [key] git status


 <img width="473" alt="git status" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/8789600c-1174-454a-b38d-b756173922b8">



 -now, we have commit all the added files , let's check status anfd it say

  "$ git status

  On branch master

  nothing to commit, working tree clean"

5.4.1 Modify the files and changing/updating versions



<img width="862" alt="modified files " src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/86084efa-60ef-4edd-a534-8c8fb9a8ac8b">



 <img width="470" alt="commit to update" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/9224d731-4899-4883-bbe1-a98eb6025f6e">



 -when Deverloper do the work with VScode on their own local PC , the status show "modified files"

 -[meaning] modified file : You have edited the file but you haven't committed to your local repo yet

 -[note] the orange "M" that show on VScode means "M=Modified file" , haven't added to staging area and committed to local repo yet

 -You should [key] git status , and you will see that it show the modified file

 -Then you [key] git add . , to staging area first.

 -finally, you [key] git commit -m "version 2". Added to local repo completed with already updated version.

 [observation] you can choose which files to add in staging area , but when you use [key] git commit , It add all files that already added into staging 
 area to Local repo

5.4.2 Creating file with another git account 


 <img width="476" alt="test another acc" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/21474275-a86d-46d7-b2c2-5e8d037107b0">


 <img width="488" alt="committed by another acc" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/2d883cfc-6571-4e25-8354-cab86f2180ff">



 - Changing user name and email on git bash (my own second account)
 
 - do the same step , and after committed let's [key] git log , you will see the second acc in local repo log history too


5.4.3 Comparing Versions


wiki_images/git diff.png



 [key] git log --oneline : To get the usable committed id

 [key] git diff <committed id 1><committed id 2> : To campare between two versions of the committed local repo file

 -Color and -,+ : red and "-" is the former version VS green and "+" is the updated version

 <img width="786" alt="git diff" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/5c7c734c-a0a4-4ca4-8251-0b075f7b5968">


 [key] git log --staged : used to display the differences between the files in the staging area (also known as the index) and the last commit. 

 
 <img width="402" alt="git diff --staged" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/8dae0e06-cbee-452a-bddb-21fa5924c123">




 [key] git log --n number(1/2/3...) [key] git log --n 3:  Git will display the three most recent commits in the repository, starting from the latest commit and going back in history. The output will include information.


 <img width="364" alt="git log -n" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/86b18948-a459-4bc3-b5ce-9870ab0d2329">

 [key] git checkout file_name.file : to restore the file back , If you accidently delete all the file or edit something and you want the lastest version back

 [key] git reset filename.file : If you want to get the file out of staging area (index)

 [key] git show HEAD : show the lastest version with details , (HEAD->master) means that is the lastest version

<img width="464" alt="git show HEAD" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/8135028d-1ab4-4384-ab83-73e328e46b15">

 [key]  git reset --soft <commit-id> : Soft reset , moves from present commit version to the specified commit<follow the commit id> while preserving the changes made. This means the changes are "staged" and ready to be committed again.

 [key] git reset --mixed <commit-id> : moves from present commit version to the specified commit<follow the commit id> but it resets the staging area to match the commit. Changes made in subsequent commits are "not staged", and you need to add and commit them again

 [key] git reset --hard <commit-id> :  moves from present commit version to the specified commit<follow the commit id>  It resets both the staging area and the working directory to match the commit, effectively deleting any uncommitted changes.

6. Git branching
-master branch , pointed by HEAD pointer , is the main branch and created when using git init

-feature branch , is separated from the master branch and used for developing a specific feature or implementing a particular functionality 

-**when to want to switch or move the main work , you can "checkout" from master to feature branch

-you can merge the master branch and feature branch

6.1 To create a new branch /feature , switch branch , delete branch

<img width="379" alt="create,switch,delete branch" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/6042dd3b-f2a9-44d9-ba6b-11b28c1f64b0">

[key] git branch 

-[note] the * called "star" is the HEAD pointer , showing that we working on this branch

-check all branches we have in the project

[key] git checkout -b <new_branch_name>

-[note] the new branch name we can't use spacebar to name it

-create a new branch and switch to work on the new branch at the same time

[key] git checkout master : switch back to use the master/main branch

[key] git checkout feature_name : switch back to use the feeature branch

[key] git branch -d <branch_name> : delete branch

6.2 merge branch: switch between master and feature branch to increase working effiency

6.2.1 master branch

<img width="224" alt="master" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/ae77e3a1-5294-40c7-b9d5-5e91322dc572">


6.2.2 switch to the created new feature branch

[key] git checkout <feature branch name that we named>

<img width="606" alt="switch to feature and work" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/a34b6b25-f989-4935-b0f1-1f09b14a8c8b">

[note] 

-the feature branch is fresh , so the master text are not showed on the feature branch 

-the feature branch's not showed anything yet 


6.2.3 add info to the created new feature branch , add , commit 

-It's appearently separated from the master branch info. So in this , case we are not confused while working.

<img width="728" alt="switch to feature and work2" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/1f226007-2f4b-4d7a-9d9a-97a38b6fdb63">

6.2.4 switch back to master , ready to merge with the feature branch 

[key] git checkout master

<img width="738" alt="switch to master" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/036dcee5-231f-4f05-b0b3-9960a2d73eae">

6.2.5 merge

[key] git merge <feature branch name>

-Do a little adjustment if there's a conflict between both branches

-You will get the merged file on master branch

<img width="736" alt="merge" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/d68794ac-5948-437e-81e9-09015cca9476">

7.Push 

-update to code from dev's local repository to remote repository (on gitHub server)

-team can visit the same code on the server

[key] git branch -M main : To rename "master" to "main"

<img width="379" alt="rename" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/e95e2f41-efc6-4753-b060-21b38eb841c3">

7.1 To Add original to remote repository

-first , let's create new remote repository name "Test2"

<img width="897" alt="test2" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/e1e235ea-c563-4a4e-aa30-4f32b3f24ba2">

-(important) setting up the remote repositary

<img width="472" alt="git remote add original" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/7690226f-f5a4-4a0e-b6c5-51094ce35b2c">

<img width="466" alt="git push -u origin(remote repo name) main(local branch)" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/b47377ce-d300-44e8-986a-89de76225caa">

[key] git remote -v : Verify the existing remote to see a list of the existing remotes. Make sure the "origin" remote is not already added. If it appears in the list, you can proceed with using the existing remote instead of adding it again.

[key] git remote set-url origin <new URL> : Update the existing remote: If you want to update the URL or other details of the existing "origin" remote,  Replace <new URL> with the desired URL for the remote repository.

[key] git remote rename origin <new name> : Rename or remove the existing remote: If you want to use the name "origin" for a different remote repository, you can either rename the existing remote . To rename the remote, replacing <new name> with the desired name. 

[key] git remote add origin <URL> : used in Git to associate a remote repository with your local Git repository. The "origin" in the command is typically the conventional name given to the main remote repository, although you can choose a different name if desired.

-Here's the result , we have our project file that I work on my local and upload to remote repositary so the team can work with this file

<img width="678" alt="test2 2" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/341af1ab-b631-4ca8-a2e6-9e3322c7b415">

- We can check the commit history too

<img width="470" alt="check commit" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/a278d26c-5e8a-41eb-a5df-7f18a5253cc5">

8.Pull

[key] git pull : If there's any changes on the remote such as the team fix something on remote and commit ,You can pull the code from the remote project repository to your local 

[add "3.Solar cell" on remote/github and commit, there's no change on local/VS code ]

<img width="960" alt="edit on remote " src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/fa38364c-17f4-40d9-b4ad-ddac46d044fd">

[key, git pull , then on vscode we see the file automatically pop the sentence we've added and committed]

<img width="795" alt="git pull" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/3c22cb97-da97-4251-ab65-92fc2a9b4563">

9.Fetch

**[in case you forgot to Pull] Updates were rejected because the remote contains work that you don't have locally**

<img width="441" alt="error_not_local" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/5bd29921-cba4-4757-a3c9-1d3a502c8852">


[key] _git fetch origin main_


<img width="352" alt="fetch" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/090b504a-4d3e-4683-bbdc-0b61648b04a4">


1.Git connects to the remote repository named origin.

2.It retrieves information about the latest commits and changes made to the main branch in the remote repository.

3.Git fetches the new commits and updates from the main branch and stores them locally in your repository.

4.It updates the remote-tracking branch origin/main to reflect the latest state of the main branch in the remote repository











 



 




 

 



 
***


