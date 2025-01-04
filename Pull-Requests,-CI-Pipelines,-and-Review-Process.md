Welcome! 

This guide explains how to create and review Pull Requests (PRs), resolve issues with our continuous integration (CI) pipeline, and request a review from team members.

**We require the CI pipeline to be fully “green” (all checks passing) before merging any PR**, so you’ll learn how to troubleshoot failures along the way. We’ll also note how to handle Dependabot PRs, which follow the same general steps.

> **Note**: We plan to implement [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) for automated review requests in the future. For now, please add reviewers (e.g., `@kravalg`) manually when creating or updating a PR.

---

## 1. Introduction

This guide explains how to create and review Pull Requests (PRs), resolve issues with our continuous integration (CI) pipeline, and request a review from team members. Before diving into the specifics, let’s clarify what **CI/CD** is and how **GitHub Actions** helps us automate our workflow:

### What is CI/CD?

- **CI** (Continuous Integration) is the practice of automatically building and testing code changes whenever contributors push commits to a shared repository. This ensures that errors are identified early, making it easier to maintain and improve the codebase.
- **CD** (Continuous Deployment or Delivery) extends this idea by automatically deploying tested changes to production (or a staging environment), so that new features or bug fixes can be quickly and safely delivered to users.

To learn more, see [An Introduction to CI/CD](https://docs.github.com/en/actions/learn-github-actions/introduction-to-github-actions#introduction-to-github-actions).

### What is GitHub Actions?

[GitHub Actions](https://docs.github.com/en/actions) is a powerful automation tool that enables you to create customized **workflows**—automated processes triggered by specific events (e.g., pushing code to a branch, opening a Pull Request). Our repository uses GitHub Actions to:

1. **Build** your code (e.g., install dependencies, compile assets).
2. **Test** and ensure your changes meet quality and functionality requirements.
3. **Lint** to enforce consistent coding styles.
4. **Deploy** or prepare your application for deployment (when applicable).

### Why CI/CD Matters Here

1. **Quality Assurance**: Automated checks help catch bugs early, allowing you to fix them before they reach the main branch.
2. **Faster Feedback**: CI/CD pipelines run quickly, giving near-instant insight into whether your changes pass all tests.
3. **Consistent Process**: Every Pull Request, including those from Dependabot (which manages dependency updates), follows the same steps for validation.
4. **Confidence in Merging**: **A green (passing) CI pipeline is mandatory** before merging changes into the main branch.

Going forward, this guide will walk you through:
- Where to find and open Pull Requests.
- How to review changes and leave feedback.
- How to troubleshoot the CI pipeline (via GitHub Actions).
- How to manually request reviewers (e.g., `@kravalg`) in the absence of automated review assignments.
- Merging both standard and Dependabot PRs once everything is approved and passing.

By following these steps, you’ll help ensure that our code remains stable, maintainable, and up-to-date.

---

## 2. Where to Find Pull Requests

1. Navigate to the [GitHub repository’s main page](../).
2. Click on the [**Pull requests**](../pulls) tab (usually near the top of the page).

**Quick Path**:  Repository > Pull Requests

- **Filtering or Searching**:
  - Use the search bar in the Pull Requests tab to find specific PRs by branch, label, or assignee.
  - Labels (e.g., “bug,” “enhancement,” “documentation,” or “dependabot”) help categorize PRs.
  - Filtering by assignee allows you to see PRs that need your attention.

---

## 3. How to Review a Pull Request

1. **Open the PR** by clicking on its title within the **Pull requests** tab.
2. Go to the **Files changed** tab to see the code differences introduced.
3. Leave comments or suggestions:
   - Click the **+** icon next to the line(s) you want to comment on.
   - Tag other contributors using `@username` if you need additional input.
4. For a deeper dive, refer to GitHub’s official documentation:  
   [Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request).

---

## 4. How to Fix the CI Pipeline (GitHub Actions)

Our repository uses **GitHub Actions** for automated builds, tests, and linting.

- **Check CI Status**:
  1. On the PR page, look under the **Checks** tab.  
  2. Or, from the repository’s main page, click on the **Actions** tab to view all running or past workflows.

- **If a Workflow Fails**:
  1. Expand the failed job to see the logs.
  2. Look for specific error messages (e.g., “incorrect Node version,” “missing secrets,” or syntax errors).
  3. Make the necessary fixes in your branch (locally or via the GitHub web editor) and push the changes.
  4. **Re-run the Workflow** by returning to the **Checks** tab or **Actions** tab and selecting **Re-run jobs** if needed.

- **Common Fixes**:
  - Ensure the correct Node version is specified in workflow files.
  - Check that required secrets or environment variables are set up properly.
  - Correct any syntax errors in the code or YAML configuration files.

---

## 5. Requesting Reviews

Since we don’t yet have automated review requests set up:

1. In your PR page, find the **Reviewers** section (usually on the right sidebar).
2. Search for your desired reviewer (e.g., `@kravalg`) and select them.
3. You can also mention them in a PR comment, e.g., “@kravalg, please review!”

---

## 6. Waiting for Approval & Merge

1. **Await Approval**: After requesting reviews, please wait for feedback or possible change requests.
2. **Coderabbit AI Assistance**: We may use Coderabbit AI to provide an initial review, but the final approval will come from a human maintainer.
3. **Verify CI is Green**: All checks must pass before merging (this applies to both regular and Dependabot PRs).
4. **Merge**: Once your changes are approved and the pipeline is green:
   - Either you or the assigned maintainer can click **Merge** (or **Squash and merge**, depending on the repository settings).
5. **Completion**: Once merged, your changes (or updates from Dependabot) become part of the main codebase.

---

## 7. Additional Tips & Conclusion

- **Style / Coverage**: Follow any style guidelines or code coverage requirements detailed in other docs.
- **Dependabot PRs**: Treat them as standard PRs—review the changes (often dependency updates), ensure tests pass, then merge if everything looks good.
- **Monitor CI**: After pushing new commits, double-check the Actions tab to catch errors early.
- **Key Steps**:
  1. Open a PR for your change (or review Dependabot’s automatically opened PR).
  2. Review feedback and address requested changes.
  3. Ensure all checks in the CI pipeline pass.
  4. Request reviews from teammates (e.g., `@kravalg`).
  5. Wait for approval, then merge.

Thank you for contributing to our project!

If you run into any issues, feel free to open a discussion, file an issue, or reach out to the team directly
