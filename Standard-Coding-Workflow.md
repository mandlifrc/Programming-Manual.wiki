### Why a Coding Workflow?

The FEAR coding workflow aims to provide a mechanism for ensuring code is designed to meet its objectives, is easily accessible by all team members, and is adequately tested and reviewed. Additionally, the workflow follows that used by GitHub and many companies, which will prepare the FEAR programming team for future projects beyond FRC.

The coding workflow contains the following high-level steps:

1. Identify work to be done and create a story
2. Begin a new programming checklist and design form(s)
3. Create a branch for the topic in GitHub
4. Implement the story and perform daily commits to GitHub
5. Test the newly implemented code
6. Perform a pull request in GitHub
7. Perform a code review
8. Merge pull request into main branch in GitHub

### Identify work to be done and create a story

The work performed by the programming team should be broken down into “topics”, or functionality which can be broken down and implemented by a team in one week’s time. In order to avoid complexity, plan to do no more than two simultaneous topics per week on a particular project.

* Work with a mentor to identify a topic that can be implemented and tested within a week's time.
* Create a Post-it for the post-it for the topic and put on the scrum board.

### Begin a new programming checklist and design form(s)
The programming checklists and design forms help to ensure all necessary programming steps have been taken, helping to guarantee code quality.

* Download and print a new programming checklist for each new topic. Complete the Story Details section of the programming checklist.
* Download and print design form(s) for your feature. Depending on the complexity of the feature, you may need multiple design forms.
* Complete the design forms before coding starts.

*Links to the current forms can be found at the links below:*
* [Programming Checklist](doc/Programming Checklist.docx)
* [Subsystem Design Form](doc/SubsystemDesignForm.docx)
* [Command Design Form](doc/CommandDesignForm.docx) 

### Create a branch for the topic in GitHub
Create a separate branch for the one or two topics to be worked on. Working on branches allows us to develop and test new features without affecting the master branch. As a result, the master branch stays clean, and contains only quality, released code.

The remainder of the document details how to use GitHub and GitHub Desktop to do code development on separate topic branches. The example assumes two teams are working on features; one on a drivetrain, and a second on the game mech.

* Create new topic branches `drive_train` and `game_mech` from the master branch in GitHub. Always create new branches on GitHub instead of GitHub Desktop to guarantee they are created from the latest version of the master branch.

![New Branch](img/github_create_branch.png)

* From GitHub Desktop, make sure the correct repository is selected on the left-hand side and click the Sync button to synchronize your local copy of the repo with the one on GitHub.

![Local Copy](img/github_local_copy.png)

* If you click on the branch selection drop down menu, you can see that the newly created branches are present:

![View Branches](img/github_view_branches.png)

### Implement the story and perform daily commits to GitHub

* From the branch selection drop down menu, select the topic branch you will work on. For this example, let’s start with `drive_train`.
* Navigate to the repository on the development PC and make code changes. In this case we are adding the `drive_train()` method to `main.c`.

![Change Code](img/github_change_code.png)

* When your changes are complete, navigate back to GitHub Desktop.
* Select the Changes button at the top of the window, then select the filename. The right-hand side of the window will show the changes and additions.
* Enter a meaningful summary and description of what changes were made, and click Commit to `drive_train` to commit the changes to the local GIT repository on the development machine.

![Commit](img/github_commit.png)

* Click the `Sync` button to push the changes up to GitHub.
* For normal development, continue to make additional changes to the code, and **make sure to commit and sync your changes at the end of each working session**. By doing so, your teammate can easily pick up your work.

**Good communication is key for when developing code in a team setting! Make sure your commit messages are detailed, and you keep track of your progress in the design notebook.**

### Test the newly implemented code and perform code review
* Once the implementation is complete, it should be tested to and a code review performed.
* Complete and fill out any applicable items in the `Implementation`, `Testing and Code Review` sections of the Programming Checklist for the topic.

### Perform a pull request

A pull request indicates to the rest of the team your branch is ready to go, and can be merged into the master.

* Once the code on the topic branch has been tested and reviewed, create a pull request with the details of what changes are in your branch.

![Create Pull Request](img/github_create_pull_request.png)

### Merge pull request into main branch in GitHub
Merging of the pull request into the master branch is performed in GitHub.

* In GitHub, navigate to the `Pull requests` tab on the right-hand side and select `Drivetrain updates`
* Note that all pull requests should indicate that `This branch is up-to-date with the base branch` and `Merging can be performed automatically`. If not the pull request should be closed, the topic branch resynchronized with master, retested, reviewed, and another pull request must be created (covered in later steps).
* If the department head and mentor agree the pull request is ready to be merged, click the `Merge pull request` button followed by `Confirm merge`.

![Merge Pull Request](img/github_merge_pull_request.png)

* Congratulations, the first pull request has been merged!

### Completing and merging a second development topic
As stated previously, this example includes a second development topic, `game_mech`. This section details how a second branch is merged in. If the team is only working on a single topic, the steps below need not be performed.

Similar to the `drive_train`, the `game_mech` development team also commits and synchronizes at least once per session. However, since the drivetrain changes got done first, and are already in the master branch, the `game_mech` branch needs to pull in the new changes from master, address any merge conflicts, test, code review and finally do a pull request.

* To pull in the changes from the master, click the `Update from master` button in GitHub Desktop. If there are no conflicts, GitHub Desktop will merge the code together. However, if the same sections of code were changed during game mech and drivetrain development, the conflicts will need to be resolved by hand. It is best practice to include the other team members who worked on the conflicting code, as well as a mentor, when resolving conflicts.
* Make any changes to the code required to ensure everything is working.
* Test and perform a code review. If everything is correct, create a pull request, and merge the changes into the master.

### Creating a Release in GitHub
Once all pull requests have been merged into master, create a release. A release in GitHub labels your code so it is clear what functionality a particular commit on the master branch. It also makes it easy to revert back to that code if need be.
* Navigate to the `releases` tab and click `Create a new release`.
* In the `tag version`, specify a version that is comprised of the week and day, i.e. 2.7 for week 2, 7th day of the week (Saturday)
* Select the `Target` as `master`
* Create a meaningful title for the release, and fill in the details. Be sure to include what hardware the code was designed to run on.
* Click the `Publish release` button to finish.

![Release](img/github_release.png)

* Complete and fill out the `Merge / Release` section of the Programming Checklist for the topic.
