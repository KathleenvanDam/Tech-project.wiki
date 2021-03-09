Git is a version control system for tracking changes in computer files and coordinating work on those files among multiple people. Github is a social platform around Git. 

## Chapter 1.1 - Getting started
Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later. If you're a web designer and want to keep every version of an image or layout, a Version Control System (VCS) is wise to use. It allows you to revert selected files back to a previous state, compare changes over time, see who last modified something, who introduced an issue and more. It mostly recovers things easily. 

*Local Version Control Systems*

The method of choice is to copy files into another directory, but this is error prone. It's easy to forget which directory you're in and accidentally write to the wrong file. To deal with this issue, local VCS's were developed that had a simple database that kept all the changes to files under revision control. 

*Centralized Version Control Systems*

These systems have a single server that contains all the versioned files and a number of clients that check out files from that central place. This is the standard and used for collaboration. 

*Distributed Version Control Systems*

clients fully mirror the repository, including its full history. This is when the Centralized VCS goes down. If the system goes down, clients are able to copy their repositories to the server and restore it.

## Chapter 1.2 - A short history of Git
When a Linux kernel and Bitkeeper broke down, the Linux development team was prompted to develop their own tool based on some of the lessons they learned while using BitKeeper. The goals were as followed:

- Speed
- Simple design
- Strong support for non-lineair development
- Fully distributed
- Able to handle large projects

## Chapter 1.3 - What is Git?
Git thinks of its data more like a series of snapshots of a miniature filesystem. Every time you commit or save the state of your project, Git basically takes a picture of what all your files look like at the moment and stores a reference to that snapshot. It files have not changed. It doesn't store the file again, just a link to the previous identical file it has already stored. 

Most operations in Git need only local files and resources to operate. You have the entire history of the project right there on your local disk. Git reads it directly from your local database instead of going out to a server to get the history. This way you can also work on your work offline (being on a airplane) and upload your work if you're back online again. 

Git stores everything in its database not by file name but by the hash value of its contents. After you commit a snapshot into Git, it is very difficult to lose, especially if you regularly push your database to another repository. 

Git has three main states that your files can reside in. 

1. **Modified:** you have changed the file but have not committed into your database yet. 
2. **Staged:** you have marked a modified file in its current version to go into your next commit snapshot.
3. **Committed:** the data is safely stored in your local database. 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4b478381-2710-4ac1-98dc-a3a56fb2dc4b/Schermafbeelding_2021-02-03_om_19.51.17.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4b478381-2710-4ac1-98dc-a3a56fb2dc4b/Schermafbeelding_2021-02-03_om_19.51.17.png)

These files are pulled out of the compressed database in the Git directory and placed on disk for you to use or modify. The staging area is a file, generally contained in your Git directory, that stores information about what will go into your next commit. The Git directory is where Git stores the metadata and object database for your project. This is the most important part of Git, and it is what is copied when you clone a repository from another computer. 

If a particular version of a file is in the git directory, it's considered **committed.** If it has been modified and was added to the staging area, it is **staged.** And if it was changed since it was checked out but has not been staged, it is **modified**.

### Understanding Github flow
**Create a branch**

When you are working on a project, you're going to have a bunch of different features or ideas in progress at any given time. Branching exists to help you manage this workflow. 

When you're creating a branche in your project, you're creating an environment where you can try out new ideas. Changes you make on a branch don't affect the main branch, so you're free to experiment and commit changes, safe in the knowledge that our branche won't be merged until it's ready to be reviewed by someone you're collaborating with. 

— Anything in the main branch is always deployable 

It's therefore extremely important your new branch is created off of main when working on a feature or a fix. The branches name should be descriptive so that others can see what you are working on.

## Resources 
[Pro Git Online Book](https://git-scm.com/book/en/v2)