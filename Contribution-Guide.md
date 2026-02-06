# 1. Overview

Thank you for your interest in contributing to the Mazadak platform. This guide outlines the process for effective contribution.

# 2. Project Board

The project backlog is managed in the [Mazadak Project Board](https://github.com/orgs/Mazaadak/projects/1). All Epics and Stories are tracked here.

# 3. Opening an Issue

## 3.1 Creating an Epic

Epics are large user-facing features that spans multiple services created in the [mazadak-project-management](https://github.com/Mazaadak/mazadak-project-management) repository using the Epic issue template.

**Steps:**
1. Navigate to the mazadak-project-management repository
2. Open a new issue using the Epic template

## 3.2 Creating a Story/Task

Stories and tasks are created in the specific service repository they're associated with (e.g., user-service, product-catalog, orders, etc.). The Story issue template is available in all repositories as an organization-level template.

**Steps:**
1. Navigate to the service repository where the work will be done
2. Open a new issue using the Story/Task template
3. Complete the template with story description and acceptance criteria
4. **Important:** Link the parent Epic in the issue relationships section so the story appears in the project board

**Tip:** View the [Epics + Stories View](https://github.com/orgs/Mazaadak/projects/1/views/9) to see how issues are organized under their parent Epics.

**Notes:**

- **Check for duplicates** in existing issues before creating new ones
- **Provide clear acceptance criteria** for stories

# 4. Branch Naming

```
<type>/<issue-name>
```

**Types:** `feature/`, `fix/`, `refactor/`, `docs/`, `test/`, `chore/`

**Example:** `feature/proxy-bidding`

# 5. Commit Messages

```
<type>(<scope>): <short summary>
```

**Examples:**
- `feat(auth): add login functionality`
- `fix(payment): resolve transaction timeout`
- `docs(wiki): update contribution guide`

# 6. Pull Request Process

## 6.1 Before Creating a PR

1. **Comment on the issue** with "I am on it" to claim the task
2. **Create a properly named branch** following the naming convention
3. **Ensure tests pass locally**
4. **Rebase on latest main** before submitting

## 6.2 Creating a PR

**Pull Request Title:** 
```
Issue #<issue-number>: <Description of changes>
```

**Example:**
- `Issue #123: Add user authentication endpoints`

**Pull Request Description:**
Include:
- Summary of changes
- Link to the issue
- Verification steps taken
- Any breaking changes or special considerations

# 7. Rebasing Your Branch

When you need to update your branch with the latest changes from main:

1. Ensure you are on your feature branch:
   ```bash
   git checkout <your-branch>
   ```

2. Fetch the latest changes from the main branch:
   ```bash
   git fetch origin main
   ```

3. Rebase your branch on top of the latest main:
   ```bash
   git rebase origin/main
   ```

4. If there are conflicts, resolve them and continue:
   ```bash
   git add <resolved-files>
   git rebase --continue
   ```

5. Push your changes forcefully to update the PR:
   ```bash
   git push origin <your-branch> --force
   ```

# 8. Amending a Commit

If you need to modify the latest commit (e.g., fix a typo or add missing changes):

1. Make the necessary changes in your files

2. Add the changes to the staging area:
   ```bash
   git add <modified-files>
   ```

3. Amend the last commit:
   ```bash
   git commit --amend
   ```

4. Push the amended commit forcefully:
   ```bash
   git push origin <your-branch> --force
   ```
# 9. Getting Started

Ready to contribute? Follow these steps:

1. Set up your development environment using the [Environment Setup](https://github.com/Mazaadak/.github/wiki/Environment-Setup) guide
2. Browse the [Project Board](https://github.com/orgs/Mazaadak/projects/1) for available tasks
3. Comment on an issue to claim it
4. Follow this guide to submit your contribution

---