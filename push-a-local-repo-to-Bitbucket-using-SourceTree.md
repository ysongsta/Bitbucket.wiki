In BitBucket, you do have to create a BitBucket repo first. 

Simply create a new BitBucket repository, copy the repository url to the clipboard, and then add that repository as a new remote to your local repository (full steps below):

Get Repo URL

* in your BitBucket repo, choose "Clone" on the top-right
* choose "HTTPS" instead of "SSH" in the top-right of the dialog
* it should show your repo url in the form git clone <repository url>

Add Remote Using CLI
* cd /path/to/my/repo
* git remote add origin https://bitbucket.org/<username>/<reponame>.git
>   if shown error - Fatal: remote origin already exists 
>  >  git remote set-url origin https://github.com/your/repository

* git push -u origin --all

Add Remote Using SourceTree

* Repository>Add Remote...
* Paste the BitBucket repository url (https://bitbucket.org/<username>/<reponame>.git)
***

***

***
