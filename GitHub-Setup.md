## Create a GitHub Account

1. Go to [GitHub](https://github.com) and fill out the sign-up form
![GitHub Signup Image](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/github_setup.png)
2. After filling out the signup form, go to your email to verify it.  You should have an email that looks like this:
![GitHub Email Confirmation](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/email_verification.png)

## Create GitHub Repository
1. When you first sign-in to GitHub (or after clicking on the link to verify your email) you should get a page like this:
![GitHub First Sign-in](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/github_first_signin.png)
2. Click the *Create a repository* button
3. Fill out the New repository information.  You can call it anything you want and it's up to you if you want to make it public or private.  I highly recommend checking the box to initialize the repository with a README and selecting Python under .gitignore and GNU AGPLv3 under the license options.  This is how it should look:
![Create a New Repo](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/create_a_new_repo.png)
4. You should see a page like this once the repository has been created:
![New Repo](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/new_repo.png)

## Setup SSH Key Authentication
In order to make it easier to push and pull your code to GitHub, it's best to setup an SSH key.
1. Login to your [PythonAnywhere](https://pythonanywhere.com) account and open a new Bash console
![PythonAnywhere Bash Console](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/python_anywhere_open_bash.png)
2. Type `ssh-keygen` to begin generating a new SSH key
* Press enter to accept the default location to save the file
* Optionally enter a passphrase to secure your key
* If you entered a passphrase, you will have to type it twice
3. Once the key is generated you'll get a randomart image to confirm
4. Type `cat ~/.ssh/id_rsa.pub` to output your public key so you can copy it to GitHub
5. Highlight the entire key as show in the following screenshot, you should see a scissor icon appear briefly to indicate that it has been copied to your clipboard
![SSH Keygen](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/ssh-keygen.png)
\* Note: You won't see any characters when you type in your password.  That actually makes it more secure and is completely normal.

## Add SSH key to GitHub
1. Open your account settings on GitHub
![GitHub Menu Popup](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/github_menu_popup.png)
![GitHub Settings](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/github_settings.png)
2. Go to SSH and GPG Keys and click *New SSH key* button
![GitHub New SSH Key](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/github_new_ssh_key.png)
3. Paste the SSH key that you copied from PythonAnywhere and give it a name
![GitHub Add SSH key](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/github_add_ssh_key.png)
4. Return to PythonAnywhere and verify that your SSH key is working correctly by typing `ssh -T git@github.com` into the console.  Your response should look similar to the following screenshot:
![SSH Key Verified](https://github.com/WisdomWolf/python_class/raw/wiki/media/github_setup_images/python_anywhere_verify_ssh.png)

## Clone Repository
1. Follow the instructions on [Clone A Repository](https://github.com/WisdomWolf/python_class/wiki/Clone-a-Repository) to complete the setup

