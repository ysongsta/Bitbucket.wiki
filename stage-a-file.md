To stage a file is simply to prepare it finely for a commit. Git, with its index allows you to commit only certain parts of the changes you've done since the last commit. Say you're working on two features - one is finished, and one still needs some work done. You'd like to make a commit and go home (5 o'clock, finally!) but wouldn't like to commit the parts of the second feature, which is not done yet. You stage the parts you know belong to the first feature, and commit. Now your commit is your project with the first feature done, while the second is still in work-in-progress in your working directory.


-------------------------------

One of the most essential concepts to Git is that of the staging area. Its use can fundamentally change how you work, for the better! Let’s go over how exactly it works and what you’ll need to know to use it.

With most other version control systems, there’s 2 places to store data: your working copy (the folders/files that you’re currently using) and the datastore (where the version control decides how to pack and store your changes). In Git there’s a third option: the staging area (or index). It’s basically a loading dock where you get to determine what changes get shipped away.

Since the working directory and what gets saved by Git are essentially decoupled, this allows the developer to build up their commits however they want, and not in a fashion where the VCS tells you. Since there’s a layer between when Git actually saves the data, you gain a lot more flexibility and control.
----------------------------------

Since everyone so far has answered it the "formal" way, let me do this with alternatives to enhance learning with the power of metaphors.

So the staging area is like:

a cache of files that you want to commit
not a series of tubes but actually a dump truck, ready to move the work you load it with, in to the repository
a magical place where selected files will be turned into stone with your wizardry and can be magically transported to the repository at your whim
the yellow brick road for the files to go happily to the repository (or fall off if you want to revert)
the fictional place at the sea port where files are received a pair of cement shoes and then thrown into the repository sea
the receptions desk at the library, you put the files there for the librarian to prepare for filing into the library
a box where you put things in before shoving it under your bed, where your bed is a repository of boxes you've previously have shoved in
the loading bay of files before it goes into the repository warehouse with the power loader
the filter of an electric drip coffee maker, if the files are like the coffee powder, then the committed files are the brewed coffee
the Scrooge McDuck's office next to the vault, the files are like the coins before they go into the vault of his massive Money Bin
the pet store, once you bring a pet home you're committed