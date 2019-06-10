## Welcome to the accessibility-handbook wiki!

When you want to experiment with a new feature , or even fix an issue, we recommend creating a new branch on the project. The branch will initially be a duplicate of your master, now when you make changes —they’ll reflect only on your branch

## Creating a Branch

![Create a new branch in Github](https://handbook-pic.s3.amazonaws.com/create-branch.png)
- Open your repository and click the Code tab
- Click Branch: master in the drop-down
- In the field, enter a name for your branch (e.g. ‘accessibility-fixes’)
- Click Create branch
Now that you’ve created a branch, you can modify your project without changing the deployed master branch.

## Creating an Issue
![Creating an issue ](https://handbook-pic.s3.amazonaws.com/newissue.png)
Issues are how we track the tasks, enhancements, and bugs in our projects. When you create an issue, be sure to give a clear explanation of the task at hand. Let’s create an issue in our repository:

- In your repository, select the Issues tab
- Click the New Issue button
- Give your issue the title ‘Accessibility bug’
- Give a clear description e.g. ‘focus ring isn't working’
- Click Submit new issue

## Assigning an Issue

We need to assign issues so our team members know who’s job it is to handle the task!

On the right side of the screen, under the “Assignees” section, click the settings icon and select yourself
But for now, our focus on completing the task:

- Click on the Settings tab in your repository
- Scroll down to the “accessibility-fixes” section you created above
- From the “Source” drop down, select master branch
- Click Save

## Opening a Pull Request

A pull request is where we share our proposed project changes with our team — with the intent of revising them before applying the changes to the master branch.

### In gitHub
- Open the Pull requests tab and click New pull request
- In the base: drop-down menu, ensure the master branch is selected
- In the compare: drop-down menu, select the development branch you created to fix an issue
- Click Create pull request
- Now enter a title for your pull request, for example “Add my changes”
- Add an accurate description of the changes you made
- Click Create pull request!

Once everyone is happy and your changes are approved— it’s time to merge your request to master by click the button "Merge and commit to master" at the bottom of your pull request page

## Merging a Pull Request

- Inside of your Pull request, click Merge pull request
- Click Confirm merge
- Once your branch has been merged, you don’t need it anymore. You can click Delete branch
