### Overview

To contribute code (features, bug fixes, design changes etc.) to the Silex code base, you'll need to complete a few steps to get a local working copy of our repository. Below are the steps you'll need to fork, clone, branch, and create a pull request. 

Please be sure to conform to the coding standards used throughout our project and bear in mind that, by contributing to this project, you agree to our [Code of Conduct](https://github.com/silexlabs/Silex/wiki/Silex-Code-of-Conduct). 

### Steps

  If you don't have a GitHub account, start [here](https://github.com/join).  
   
1. **Fork the project**

	Open the [Silex Project](https://github.com/silexlabs/Silex/) in GitHub. Click `Fork` in the upper right corner of the window. This adds a copy of the Silex repository to your GitHub account.

2. **Clone the fork**

   From the command line:

   ```bash
   # Navigate to your desired working directory 
   cd <your-desired-working-directory>
   # Clone your fork into the current directory
   git clone https://github.com/<your-username>/silexlabs/Silex.git
    ```

3. **Set the upstream repository**
   
	```bash
	# Navigate to the newly cloned directory
	cd Silex
	# Assign Silex as the upstream repository  
	git remote add upstream https://github.com/silexlabs/Silex.git
	```
   Setting the upstream repository tells Git where to pull from when you use the pull command (which you'll do in the next step).  
      
4. **Pull the latest upstream changes**

   ```bash
   git checkout master
   git pull upstream master
   ```

5. **Create a new branch** (Recommended)

	Though you can work directly in your default branch, it is best practice to keep that branch synced with Silex and create a new working branch for your changes. Name the new branch whatever you'd like.

   ```bash
   git checkout -b <branch-name>
   ```

6. **Prepare to commit your changes**

    Read this post on [git commit message guidelines](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html) for guidance on ensuring that your commit message is sufficient. Use [interactive rebase](https://help.github.com/articles/about-git-rebase) to clean up and consolidate your commits before making your pull request.

7. **Rebase the upstream branch** into your local branch

   ```bash
   git pull [--rebase] upstream master
   ```

8. **Push your local branch** up to your fork

   ```bash
   git push origin <branch-name>
   ```

9. **Create a pull request** 	

	[Create your request](https://help.github.com/articles/creating-a-pull-request/), making sure the title is as clear and descriptive as possible. 
