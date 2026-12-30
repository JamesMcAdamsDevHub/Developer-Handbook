# Undo an accidental nested clone

[Handbook](../README.md) · Start in the **outer repo**. Replace the outer path and use the folder named in the warning in place of `Developer Handbook`.

## 1. Confirm the problem

For `warning: adding embedded git repository: Developer Handbook`, open the outer folder in [Command Prompt](../Using%20the%20Terminal.md).

```bat
cd /d "D:\Projects\My Project" && git rev-parse --show-toplevel
```

Check the printed root before inspecting the inner folder.

```bat
git status
git ls-files --stage -- "Developer Handbook"
git -C "Developer Handbook" status -sb
git -C "Developer Handbook" remote -v
```

Continue only for an accidental staged **new file** with one `160000` entry. This is a reference to the inner commit. Stop if already committed or an intentional [submodule](https://git-scm.com/docs/git-submodule).

## 2. Unstage only the reference

**Outer repo already has commits**

```bat
git restore --staged -- "Developer Handbook"
```

<details>
<summary>Outer repo says “No commits yet” — use this instead</summary>

Confirm the exact `160000` entry above. Git may require `-f` before the first commit. **Keep `--cached`** to leave files on disk.

```bat
git rm --cached -f -- "Developer Handbook"
```

</details>

## 3. Move the duplicate

1. Save the inner remote URL. In File Explorer, move the **whole inner folder**, including hidden `.git`, outside the outer repo. Keep it as a backup.
2. If you need its files, copy only the wanted content back, excluding `.git` and secrets.
3. Check the outer repo before using `git add .` again.

```bat
git status
git diff --cached --stat
```

**Check** the nested entry is gone and the backup opens. [Commit in the outer repo](Commit%20and%20Push%20Changes.md) or [connect it](Connect%20to%20an%20Existing%20Remote.md) if needed.

[Git add](https://git-scm.com/docs/git-add) · [Git restore](https://git-scm.com/docs/git-restore) · [Git rm](https://git-scm.com/docs/git-rm)
