## Setting up the project
Requirements:
- python (3.x)
- git and/or a github account
- a terminal

>note that this assumes you are using a terminal, this document *can* be followed through the github desktop app, but instructions will not be given here.

1. clone the repository 
``git clone https://github.com/sininen-blue/document-tracker``

2. move into the cloned repository
``cd document-tracker``

3. create a python virtual environment
``python -m venv .venv``

	>note that the name of the virtual environment (.venv) can be anything you want

4. activate the virtual environement

	**Windows**
	``.\.venv\Scripts\activate``

	>note: to set up a virtual environment in vscode is different, refer to the [official documentation](https://code.visualstudio.com/docs/python/environments)

	**Linux**
	``source .venv/bin/activate``

	>note: activate may have the extenstion .sh, .zsh, or .fish depending on your chosen shell

5. Install the dependencies
For this project, the only dependency is Django
``pip install Django``

6. *Done*

You should then be able to start developing


## Running the server
1. activate the virtual environment (Setting up the project, step 4)
2. move into the ``document-tracker`` folder
3. run 
	```
	python manage.py makemigrations
	python manage.py migrate
	python manate.py runserver
	```
	in order

This should show a link on your terminal with the currently running server where you can then interact with the app.

# Github interactions
>for ease of use, most of these instructions will be done through the github desktop app. Please refer to tutorials such as the [w3 schools](https://www.w3schools.com/git/default.asp) one or other such documentation for command line instructions.

>Also note that these instructions focus mostly on the processes that are unique for this project specifically and not just pure instructions for git and github itself.

## Creating Branches
The current main repository has protections in place to prevent direct commits in the main branch. This means that in order to commit to the main branch, a pull request is required.

The first step for this process is to create a branch

Simply click on the "Current Branch" drop down on the click on the "new branch" button. It will then switch your active branch to said new branch.

## Pull requests
To create a pull request, click on the "create pull request" button on github desktop. This button will appear if you have no uncommitted changes and are on a different branch.

This will then send a pull request which the tech lead and other programmers will review on github, before it is merged to the main branch.

## Creating Issues 
On the github repo page, click on the "issues" button on the nav bar, then click on the "New Issue" button.

If possible, please apply the proper tags (on the right side of the issue creation screen) before or after the creation of the issue.

For bugs, please include step by step instructions to recreate the bug, as well as any error logs that may have appeared.