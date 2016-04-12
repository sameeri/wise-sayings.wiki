Saibaba Vinayakaya Namaha!
------- ------------------

If you are a beginner then for all it's worth you should familiarize yourself with the [GitHub Guides](https://guides.github.com/)

The notes are here to just provide a checklist for you to review. Nothing more!

### [GitHub Flow] (https://guides.github.com/introduction/flow/)

* lightweight, branch-based workflow

#### Create a branch

* Branching exists to help setup a workflow
* Branching is a core concept of `git`
* `master` branch
* Features/Ideas
* Create a branch
* Experiment & commit changes
* When you create a branch in your project, you're creating an environment where you can try out new ideas.
* Your branch won't be merged until it's ready to be reviewed by someone you're collaborating with. 
* one rule: anything in the `master` branch is always deployable.
* It's extremely important that your new branch is created off of master when working on a feature or a fix. 
* Your branch name should be descriptive
* e.g., `refactor-authentication`, `user-content-cache-key`, `make-retina-avatars`

#### Add Commits

* Make changes, make commits.
* Adding commits keeps track of your progress as you work on a feature
* Commits create a transparent history of your work that others can follow to understand what you've done and why. 
* Each commit has an associated commit message, which is a description explaining why a particular change was made. 
* Each commit is considered a separate unit of change. 
* You can roll back changes if a bug is found, or if you decide to head in a different direction.
* Commit messages are important
* Git tracks your changes and then displays them as commits once they're pushed to the server. 
* By writing clear commit messages, you can make it easier for other people to follow along and provide feedback.

#### Open a Pull Request

* Pull Requests initiate discussion about your commits. 
* Anyone can see exactly what changes would be merged if they accept your request.
* You can open a Pull Request at any point during the development process
* By using GitHub's @mention system in your Pull Request message, you can ask for feedback from specific people or teams
* Pull Requests are useful for contributing to open source projects and for managing changes to shared repositories. 
* If you're using a [Fork & Pull Model](https://help.github.com/articles/using-pull-requests/), Pull Requests provide a way to notify project maintainers about the changes you'd like them to consider. 
* If you're using a [Shared Repository Model](https://help.github.com/articles/using-pull-requests/), Pull Requests help start code review and conversation about proposed changes before they're merged into the master branch.

#### Discuss and review your code

* Once a Pull Request has been opened, the person or team reviewing your changes may have questions or comments. 
* Perhaps the coding style doesn't match project guidelines, the change is missing unit tests, or maybe everything looks great and props are in order. 
* Pull Requests are designed to encourage and capture this type of conversation.
* Based on the discussion and feedback about your commits, you can change your code & continue to push to your branch. 
* If someone comments that you forgot to do something or if there is a bug in the code, you can fix it in your branch and push up the change. 
* GitHub will show your new commits and any additional feedback you may receive in the unified Pull Request view.
* Since Pull Request comments are written in [Markdown](https://help.github.com/enterprise/11.10.340/user/articles/github-flavored-markdown/), you can embed images and emoji, use pre-formatted text blocks, and other lightweight formatting.

