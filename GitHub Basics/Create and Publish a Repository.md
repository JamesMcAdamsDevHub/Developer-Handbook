# Create and Publish a Repository

Use a GitHub account and an unused repository name. Both workflows create a private repository with a README.

## Terminal

With Git and GitHub CLI installed, start in the parent folder. Replace `my-repo` with your repository name. Skip the login command if already signed in.

```sh
gh auth login --hostname github.com --git-protocol https --web
gh repo create my-repo --private --add-readme --clone
cd my-repo
gh repo view --web
```

## GitHub Desktop

1. Sign in, then choose **File → New repository**. Enter the **Name** and choose the parent folder under **Local path**.
2. Check **Initialize this repository with a README**, leave **Git ignore** and **License** at **None**, then click **Create repository**.
3. Click **Publish repository**, select **Keep this code private**, then click **Publish repository** again.

**Verify** · Open the repository on GitHub and confirm the **Private** label and `README.md`.

[GitHub CLI repository creation](https://cli.github.com/manual/gh_repo_create) · [GitHub Desktop repository creation](https://docs.github.com/en/desktop/overview/creating-your-first-repository-using-github-desktop)
