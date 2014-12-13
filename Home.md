## Welcome to the MyGitHubIssueTracker wiki!
This page serves as a quick user guide to using the program. If you are a developer looking to enhance the program, please download the Developer Guide in the repository itself.
### What is MyGitHubIssueTracker?
It is a command-based desktop application that allows you to manage your GitHub issues without having to go through the trouble to navigating and logging in to GitHub website. Just a simple login and you can start managing your issues.
### System requirements
* Java Runtime Environment(JRE) 7
* OpenJDK Java 7 Runtime(if you are using Linux)
* Connected to the Internet

### How it Works?
Simply enter a command and hit 'Enter'. MyGitHubIssueTracker keeps track of its current state based on your actions. Each state is defined by the selected repository and selected issue in the selected repository. Different states support different sets of commands and some commands can mean different things across different states. The current state is indicated on the screen by the lines "Selected repository: xxx" and "Selected issue: xxx".
### Listing Repositories
Command: list  
*Note: This deselects any currently selected repository and/or issue.
### Logging in and Authenticating
When starting the program, you will be asked for your GitHub login credentials. Follow through as prompted with the corrent login details and you will see a list of your repositories. If the login fails, you will be prompted for login details again until login is successful. If you wish to exit the program without logging in, click on the close button. Upon successful login, you will see that no repository nor issue has been selected at this point of time.
### Selecting a Repository
Command: <index number of repository in repository list>  
*Note: This command is interpreted as selecting a repository only when no repository is selected, as indicated by "Selected repository: None".
### Selecting an Issue
Command: <index number of issue in repository's issue listing>  
*Note: This is essentially the same as selecting a repository. However, a repository must be selected and no issue should be selected for this to be interpreted as selecting an issue. This is indicated by "Selected repository: repository name" and "Selected issue: None".
### Deselecting Issue/Repository
Command: back  
*Note: Doing this when an issue is selected deselects the current issue and returns you to the currently selected repository. Doing this when a repository is selected but no issue is selected deselects the current repository and returns you to the list of repositories.
### Exiting the Program
Command: exit