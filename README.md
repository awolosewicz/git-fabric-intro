Your first assignment involves creating an account on FABRIC and familiarizing yourself with Git/GitHub.
If you have any questions during this assignment, please email your TA (awolosewicz@hawk.illinoistech.edu).

# 1. Installing git

First, you'll need git installed on your device. If you are already familiar with git/GitHub, you can skip to the second section to create your FABRIC UUID. This sections walks you through setting up an SSH key on GitHub and cloning this repository.

To install git, visit [this link](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git?pStoreID=nar) and follow the instructions for your given operating system.
If you would like to use a GUI instead of terminal commands, you can download GitHub Dekstop [here](https://desktop.github.com/download/?trk=public_post_comment-text) and read about using it [here](https://docs.github.com/en/desktop).
The guide below will focus on the terminal command, but the terms can help guide you through the GUI docs if you want to use it.

1. To start, you need to add an SSH key to GitHub. To do this:
    - In a terminal (command prompt in windows) run the command `ssh-keygen -t ed25519 -C "your_email@example.com"` to generate an SSH key, replacing the email with your GitHub account's email.
    - During the above, you will save the SSH key to a path. Add the PUBLIC (the one ending in .pub) key to GitHub. You can do this in a web browser by going to your account > Settings > SSH and GPG Keys and copy-pasting the contents of the PUBLIC key (you can open the .pub with any text editor).
2. In the terminal and use `cd` to navigate to the directory you want to use for your assignments.
3. On GitHub, get the clone URL for this repository by hitting the Code button > copying the SSH command under SSH (should be like `git@github.com/...`). Then, in the terminal run `git clone ssh_cmd`, replacing `ssh_cmd` with the ssh command you copied.

Now, you'll have an `assignment-1` folder, which will have all the repository's files inside. The next section will go over getting your FABRIC UUID, then section 3 will cover finalizing this assignment.

# 2. FABRIC UUID

To create your FABRIC UUID, visit [the FABRIC portal](https://portal.fabric-testbed.net/) and choose Sign Up.

On the next screen, click "Proceed to CILogon" where you must choose "Illinois Institute of Technology NEW".
The next couple of screens are self-explanatory. You will receive a confirmation email at the end of the process, when your account is approved.
You can find your UUID by logging on to FABRIC, clicking on the top-right picture and choosing "User Profile". Scroll to the bottom of the page and you'll see "UUID". Using the UUID we'll add you to the FABRIC project for CS542.

# 3. Finishing this assignment

Once your account is created, you must send us your FABRIC UUID by editing `fabric_uuid.txt`, committing your changes, and pushing them to your repository.
1. Replace the Xs in `fabric_uuid.txt` with your FABRIC UUID.
2. Commit your changes by running the following commands in a terminal that is in the `assignment-1` folder:
    - `git add fabric_uuid.txt` to add the changed `fabric_uuid.txt` to the files to be committed.
    - `git commit -m "commit_name"` to commit the changes, with `commit_name` as its name. Commits are checkpoints in git - they will be useful in the future by allowing you to go backwards in case you make changes that break things, or to save work across devices. You can read more about commits [here](https://docs.github.com/en/pull-requests/committing-changes-to-your-project).
    - `git push` to push your changes to the remote repository (the one on GitHub's servers). This is necessary for other people (including us, the graders) to see your work. Otherwise, commits just stay in your local copy of the repository.

Once again, if you have any questions, please email your TA (awolosewicz@hawk.illinoistech.edu).