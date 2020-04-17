Welcome to the COSC-4351 wiki!

Download git

open git cmd
use following commands to set up your git

git config --global user.name "your git username"
git config --global user.name "your email address" //I've used the email I use for anvil and github

open git bash

Commands:

cd ~/.ssh
ssh-keygen -t rsa -C "your_email@example.com"   //I've used the email I use for anvil and github
you may close git bash

in file explore, go to C:\Users... \.ssh
open id_rsa.pub with notepad
Copy ssh key

Go to GitLab -> Settings -> Add SSH Key
Paste in your key and add key in github

On Anvil, go to your app
Scroll down to view history, click on that, and then "clone with git"
paste in your ssh key from earlier
copy the "git clone..." command

Go back to git cmd
use commands:

cd C:\<wherever you want to save the webapp>
git clone ... 

cd C:\<your webapp folder>
git init
git add .
git commit -m "first commit"     // call the commit differently after every upload
git remote add origin git@github.com:dk2909/COSC-4351.git
git push -u origin master      //after that, we will use a different branch than master (e.g. Search, login, etc.)


From now on, clone your web app on your computer after every change with the "git clone.." command into your folder on the computer
then use the part with
git add .
git commit -m "# commit"
git remote add origin git@github.com:dk2909/COSC-4351.git
git push -u origin <branch-name>

Uploading the new "master app" to anvil:
On top of your apps, click on "import from file"
go into the folder with your webapp data and upload the file <webapp_name>.yaml

I will update this document once I figure out how we merge the changes in the branches into master