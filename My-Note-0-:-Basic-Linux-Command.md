**Introduction to Linux**

- Basic techniques on Command prompt/Command line/Terminal

- Normally we can control file operation

- Such as create,copy,move,delete files on File Explorer

- But we can do the things like File Explorer do , by command set called "command line interface"



**Command Line**

1.cd

<img width="283" alt="cd" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/b1d15c63-fd79-4331-80bc-b528458d1dc0">

- change directory 

- same as you click on a file/folder

1.2 cd ..

- back to "parent" directory of the present directory/file

1.1 cd .

<img width="939" alt="code dot vscode" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/8d6a5e1b-ad51-448a-bc04-21e23ed8db84">

<img width="613" alt="explorer dot" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/c09c059e-1992-40a2-adff-8fce4fb1fda4">

- means current/present

- normally used to open cloned folder on VScode [code .]

- or open the cloned folder in File Explorer [explorer .]

2. dir [directory]

<img width="920" alt="dir" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/8f3b00ba-f471-4695-b89d-58e4e56c4068">

- check files in a directory

- [DIR] means "folder"

2.1 dir /ad 

<img width="719" alt="dir attribute dir" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/237d5836-42bd-4f97-8b18-89e410689425">

- check attribute directory

-show only directory [folder]

2.2 check file that start with a letter

<img width="314" alt="dir start with" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/970aa375-fa35-46f0-8e5a-0cbbea8232d1">


- dir *a : show all files that start with letter "a"

2.3 check file type

<img width="311" alt="dir find file" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/c1894346-8f8e-4bc9-97d9-241703ad0080">

- dir *.txt : show all txt-type files

.

.

.

3. create , delete , copy , rename file

<img width="309" alt="del" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/7fddf50e-19da-4912-afd3-85762dfb9437">

<img width="680" alt="create file 1" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/85865842-767f-44b8-bc87-6d7349b5d552">

<img width="298" alt="rename" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/97a84e37-de79-4480-a548-43d5eb1ebc41">

<img width="309" alt="copy" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/62625fa5-de6e-436e-9d5b-7aa665a66099">

<img width="289" alt="copy2" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/6b4153e7-7f70-4e1c-af81-07e460b7978a">

.

.

.

4. remove and move

<img width="553" alt="remove dir subfolder" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/f2b45f9d-ac0b-4593-bb12-d0f2819375f3">
<img width="762" alt="move" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/f23355c8-684c-47cd-90a9-95f763820536">

- remove directory sub folder

5.copy folder and tree 

<img width="258" alt="tree" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/38440e26-9313-4e63-8c59-70e35c87b964">
<img width="363" alt="xcopy" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/66dae0d8-55b8-429a-bb0f-3a65a61eece2">

- construction path

.

.

.


7. difference between back slash and front slash 

7.1 the backslash is used as a directory separator in file paths. 

-For example: C:\Users\Username\Documents\file.txt

- The forward slash is often used as a prefix to specify command-line options or flags in some command-line tools or utilities. 

-For example: ls -l /path/to/directory


8.Help

<img width="399" alt="help" src="https://github.com/PeerawatAltoTechCourse/Basic-IoT-Learning/assets/132571902/d268ac72-ba18-42ee-86cb-c1d9a9e82bf8">

**Git Bash shell**

-_ls list_

ls -l = show permission details

ls -a = also show the hidden files

ls -A = . and .. are not showed

ls -l dotenv/*.txt = show txt files

ls -lX = sort the files by type of file

ls -d */ = show only folder 

ls *.txt && *.json = show both file type


-_cat = concatenat = การเชื่อม_

cat <file> = show contexts in file.

cat -n <file> = show contexts in file with number of rows.

cat file1 file2 > file3 = merge file1 file2 to file3

cat file1 >> file2 = to get file1 connect with file2

-_make directory/folder_

mkdir <folder name> = make a folder in the present directory

mkdir desktop/<folder name> = make a folder in another path

-_copy_

cp file1 file2 = create file2 while copy file1

-_move_ 

mv folderpath1/file1 folderpath2 = move file1 from folderpath1 to folderpath2

mv *.flietype folderpath = move all filetype to a folder

-_find_ 

find . -name "a*" = find the file on current directory that start with letter a


















