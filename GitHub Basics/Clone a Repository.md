# Clone a Repository

On the GitHub repository page, open **Code → Local → HTTPS** and copy the URL. For a private repository, sign in with an account that has read access.

## Terminal

With Git installed, start in the parent folder. Replace the example URL with the one you copied. Choose an unused destination folder in place of `my-copy`.

```sh
git clone https://github.com/OWNER/REPO.git my-copy
cd my-copy
git remote get-url origin
```

**Verify** · The last command prints the URL you copied.

## GitHub Desktop

1. Sign in to Desktop. On the GitHub repository page, select **Code → Open with GitHub Desktop**.
2. Confirm **Local path**, then click **Clone**. The repository appears under **Current repository**.

[GitHub cloning instructions](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) · [Clone with GitHub Desktop](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop)
