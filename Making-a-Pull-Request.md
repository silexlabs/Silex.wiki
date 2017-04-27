You'll make a pull request when you have made changes locally that you are ready to contribute to the project. This includes things like fixing a bug or adding a new feature. Please conform to the coding standards used throughout our project and bear in mind that, by contributing to this project, you agree to our [Code of Conduct](https://github.com/silexlabs/Silex/wiki/Silex-Code-of-Conduct). 

Follow these steps to fork, branch, and make a pull request: 

1. **Fork the Project**

	Open the [Silex Project](https://github.com/silexlabs/Silex/) in GitHub. Click `Fork` in the upper right corner.

2. **Clone your fork**

   ```bash
   # Clone your fork of the repo into the current directory
   git clone https://github.com/<your-username>/silexlabs/Silex.git
    ```

3. **Configure your remote**
   
	```bash
	# Navigate to the newly cloned directory
	cd Silex
	# Assign the original Silex repo as the upstream repo  
	git remote add upstream https://github.com/silexlabs/Silex.git
	```

4. **Pull the latest upstream changes**

   ```bash
   git checkout master
   git pull upstream master
   ```

5. **Create a new branch**

	Name it whatever you want. This will be your working copy that will contain 	your feature/change/fix.

   ```bash
   git checkout -b <branch-name>
   ```

6. **Prepare to commit your changes**

    Read this post on [git commit message guidelines](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html). Use [interactive rebase](https://help.github.com/articles/about-git-rebase) to 	clean up 
    your commits before making them public.

7. **Rebase the upstream branch** into your local branch

   ```bash
   git pull [--rebase] upstream master
   ```

8. **Push your local branch** up to your fork

   ```bash
   git push origin <branch-name>
   ```

9. **Open a Pull Request** 	

	[Open a pull request](https://help.github.com/articles/using-pull-requests/), making sure the title is as clear and descriptive as possible. 
