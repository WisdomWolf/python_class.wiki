## Clone Your Repository
1. On [GitHub](https://github.com) open your repositories  
![GitHub Repositories](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/github_your_repositories.png)  
2. Open the repo that you want to clone  
![Open Repo](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/github_open_repo.png)  
3. Click the green *Code* button (if it says Clone with HTTPS, click on *Use SSH*)  
![GitHub Clone Repo](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/github_clone_uri.png)  
4. Copy the URI shown by clicking on the clipboard icon  
![Clone URI](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/github_clone_uri.png)  
5. Back on PythonAnywhere, in a Bash Console type `git clone ` and then paste the URI that you copied and press Enter.  The command should look like `git clone git@github.com:mandatedwisdom/python_anywhere.git`.
6. Verify that a new folder was created by typing in `ls` and looking for a folder matching the name of the repository that you just cloned.  (For git@github.com:mandatedwisdom/*python_anywhere*.git the folder created would be *python_anywhere*
![PythonAnywhere Git Clone](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/python_anywhere_git_clone.png)
