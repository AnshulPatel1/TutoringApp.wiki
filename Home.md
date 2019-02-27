### What you guys need to do to get the App to Run on your local machine: 

## Make sure you have followed the react-native getting started page to install node.js, and configure android studio: https://facebook.github.io/react-native/docs/getting-started.html. 

1. Traverse to a local directory that you want to save this project to. 
2. mkdir TutoringApp
3. git clone https://github.com/AnshulPatel1/TutoringApp.git 
4. cd TutoringApp 
5. Run "npm install". (This will download all the node module dependencies that this project relies on in your local machine)
6. Start an android emulator from android studio. 
7. Run "react-native run-android".

## Development Process 

1. git checkout master
2. git pull (This will pull all the new commits the remote master branch has has that your local master branch doesn't have)
3. git checkout -b <New branch name> (This will create a new branch and switch to that branch)
4. Make all the code changes you want 
5. git status (This will show all the changes you made)
6. git add <All the files you changed> (This will stage the files for commit)
6. git commit -m "<Write a small message describing what you added in this commit>"
7. git fetch origin (This will refresh your local "knowledge" of the remote repository)
8. git rebase origin/master (Doing steps 7 and 8 just makes sure you pick up the changes that someone might have committed WHILE you were working on your new branch)
9. git push (The first time you push from a branch you might have to do "git push --set-upstream origin <Name of your branch>") 
10. Go to the project on github.com and you'll see that it automatically detects your new branch and that it is asking you to compare and pull. 
11. Create a new pull request that goes from your new branch to master and assign one of us as code reviewer so that we can just make sure everything is fine. 
12. Merge into master. 



