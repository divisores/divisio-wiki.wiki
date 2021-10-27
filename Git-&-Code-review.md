The process to make sure that the development is being delivered as much quality as possible.

### **Branches structure**

To organize the development flow we work using only two main branches:

**main:** The source of truth of the production environment.

- Closed for commits.
- It always needs to be working and stable.

**develop**: The source of truth of the staging environment.

- Commits only through pull requests.
- Always 1 reviewer as minimum

### Code review flow

- The developer opens a new branch, having **develop** as the **base** branch, to start working. The branch name must follow the nomenclature below:
    - **feature/**name-of-the-task → When the task is related to a new feature
    - **fix/**name-of-the-task → When the task is related to an issue that needs to be fixed.
- As soon as the developer has finished their task, they need to open a Pull Request pointing to the **develop branch** so that their code can be reviewed. Besides that, the developer needs to indicate to the team that the task was finished and needs to be reviewed. It's done by changing the task's status, if the task has the **In progress** status, the developer can change it to **In Review**, for example.
- Everyone in the team can review the code, it helps on the knowledge leveling, and also having many different points of view on the code helps in catching possible issues and possible improvements.
- After the Pull Request has been reviewed and approved by the team, it can be merged to the **develop branch**.