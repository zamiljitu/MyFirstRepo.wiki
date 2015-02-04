Adding a new repository to the git:
1. cd project directory
2. git init
3. git add .
4. git commit -m "first commit"
5. git remote add origin https://github.com/zamiljitu/MyFirstJavaRepo.git
6. git pull origin master
7. git push origin master
=======================================================
HTTPS: https://github.com/zamiljitu/MyFirstJavaRepo.git
SSH: git@github.com:zamiljitu/MyFirstJavaRepo.git
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Create a branch:
At first clone:
1. git clone https://github.com/zamiljitu/MyFirstJavaRepo.git
2. cd MyFirstJavaRepo/
3. git fetch origin
4. git checkout master
Then create feature branch:
5. git branch MyFirstBranch
6. git push -u origin MyFirstBranch
7. git checkout MyFirstBranch
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Branch from branch:
At first clone:
1. git clone https://github.com/zamiljitu/MyFirstJavaRepo.git
2. cd MyFirstJavaRepo/
3. git fetch origin
4. git checkout MyFirstBranch
Then create feature branch:
5. git branch MyFirstBranchFromBranch
6. git push -u origin MyFirstBranchFromBranch
7. git checkout MyFirstBranchFromBranch
