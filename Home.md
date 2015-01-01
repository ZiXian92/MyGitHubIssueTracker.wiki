## Welcome to the MyGitHubIssueTracker wiki!
MyGitHubIssueTracker is a desktop application which allows you to manage your GitHub issues without going through the hassle of having to go to GitHub's webpage. It is a simple and lightweight command-line application that allows you to quickly perform basic essential operations on your GitHub issues with simple commands.  
### What MyGitHubIssueTracker Does Not Do
* Replace issue tracker on GitHub website.(This is simply meant to be a convenience tool to do the basic stuffs)  
* Create/Delete/Edit milestones.(These administrative stuffs are best done on GitHub)
* Create/Delete/Edit labels.(Same reasons as milestones)

### Official Information
**Latest release:** V0.4  
**Functionalities:** 
* Navigating into and out of repositories and issues
* Adding new issues(excluding milestones)
* Closing issues
* Editing issues(excluding milestones) on a replacement(no appending) basis

## Updates
* Users can now comment on issues(excludes editing of existing comments).
* More consistent error messages.
* (For developers) Standardised exception handling mechanism involving HTTP requests and JSON parsing.
* (For developers) Standarised API format involving issue and repository names to reduce confusion and bugs.
* Bug fixed: Program assumes user logs in and goes on to failed initialization when user enters wrong login credentials.
