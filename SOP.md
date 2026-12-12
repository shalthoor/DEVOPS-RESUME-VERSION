# DevOps Resume Repository SOP

## Purpose

This SOP defines the safe procedure for updating, reviewing, publishing, and troubleshooting PDF resume versions in the `DEVOPS-RESUME-VERSION` repository.

## Project Details

- Repository: `DEVOPS-RESUME-VERSION`
- Local path: `C:\DEVOPS\DEVOPS-RESUME-VERSION`
- Branch: `main`
- Remote: `origin`
- Remote URL: `https://github.com/shalthoor/DEVOPS-RESUME-VERSION.git`
- Shell: Windows PowerShell
- Resume files may contain personal information and should be reviewed before publication.

## 1. Start Safely

Open PowerShell and change to the repository:

```powershell
Set-Location C:\DEVOPS\DEVOPS-RESUME-VERSION
```

Confirm repository state:

```powershell
git status
git branch --show-current
git remote -v
git log -5 --oneline --decorate
```

Do not begin a pull, merge, or rebase while the working tree contains unreviewed changes or another Git operation is in progress.

## 2. Review Resume Changes

Check the latest PDF files:

```powershell
Get-ChildItem *.pdf
```

For a PDF update:

1. Verify the person's name, phone number, email, location, and LinkedIn/GitHub URLs.
2. Verify employment dates and company names.
3. Verify education degree, institution, and percentage.
4. Remove obsolete or unsupported tools only when intentionally changing the resume.
5. Confirm that personal or confidential information is suitable for the repository's visibility.
6. Retain old PDFs when they represent meaningful versions.

Recommended filename pattern:

```text
Sandesh-Halthoor-DevOps-V4.pdf
```

Do not add spaces or special characters when a portable filename is preferred. A PDF should never be overwritten without preserving the prior version if historical versions are important.

## 3. Create, Compare, and Select Resume Versions

Use a new PDF for each meaningful resume revision. Keep earlier versions unchanged so you can compare them or return to them later.

### 3.1 Create the next version

1. List the current PDFs and choose the next unused version number:

   ```powershell
   Get-ChildItem *.pdf | Select-Object -ExpandProperty Name
   ```

2. Copy the version you want to edit to a new filename. For example, to start V4 from V3:

   ```powershell
   Copy-Item -LiteralPath "Sandesh-Halthoor-DevOps-V3.pdf" -Destination "Sandesh-Halthoor-DevOps-V4.pdf"
   ```

   If your existing PDF has a different name, use that exact name instead. Edit the new V4 copy, not V3. When you later make another meaningful revision, create V5 from the version you want as its starting point:

   ```powershell
   Copy-Item -LiteralPath "Sandesh-Halthoor-DevOps-V4.pdf" -Destination "Sandesh-Halthoor-DevOps-V5.pdf"
   ```

3. Update the new PDF, then review its text, contact information, dates, links, formatting, and page breaks. Keep the version number in the filename and do not replace an older version.

4. Add the new filename to `README.md` if it is the current version or should appear in the version list. Stage only the files you reviewed.

### 3.2 Find what changed

- Compare the two PDFs with a PDF application's **Compare Files** feature, if available, and inspect each page visually for layout changes.
- For a quick content-only comparison, extract text from both PDFs with an installed PDF-to-text utility such as `pdftotext`, then compare the extracted text. For example:

  ```powershell
  pdftotext -layout "Sandesh-Halthoor-DevOps-V3.pdf" "v3.txt"
  pdftotext -layout "Sandesh-Halthoor-DevOps-V4.pdf" "v4.txt"
  Compare-Object (Get-Content "v3.txt") (Get-Content "v4.txt")
  ```

- Text comparison may not show layout, font, or image differences; always inspect the PDFs themselves. Git's normal diff is not useful for comparing PDF contents because PDFs are binary files.
- To see when a tracked PDF changed, use:

  ```powershell
  git log --oneline -- "Sandesh-Halthoor-DevOps-V4.pdf"
  ```

### 3.3 Open or recover a particular version

- To use a version that still exists in the repository, open its exact PDF filename; for example, open `Sandesh-Halthoor-DevOps-V4.pdf` to use V4.
- To find versions and their filenames in repository history, run:

  ```powershell
  git log --all --oneline --name-only -- "*.pdf"
  ```

- If the required PDF is in an older commit but not in the current folder, first make sure your working tree is clean, then create a temporary worktree for that commit and copy the PDF out. Replace `<commit>` with the commit ID from `git log`:

  ```powershell
  git status
  git worktree add --detach ..\resume-version-review <commit>
  Get-ChildItem ..\resume-version-review -Filter *.pdf
  Copy-Item -LiteralPath "..\resume-version-review\Sandesh-Halthoor-DevOps-V3.pdf" -Destination ".\Sandesh-Halthoor-DevOps-V3-recovered.pdf"
  git worktree remove ..\resume-version-review
  ```

  Use the actual filename found in the worktree. Review the recovered PDF before using or publishing it. Do not overwrite a newer version to retrieve an older one.

## 4. Normal Update Workflow

Before pulling remote changes:

```powershell
git status
```

Get remote changes:

```powershell
git pull origin main
```

If a conflict occurs, stop and inspect the operation with `git status` before continuing.

Review local files and changes:

```powershell
git status
git diff
git diff --stat
```

Stage the intended files explicitly:

```powershell
git add -- README.md
git add -- SOP.md
git add -- "Sandesh-Halthoor-DevOps-V4.pdf"
```

Review the staged state and whitespace:

```powershell
git diff --cached --stat
git diff --cached --check
git status
```

Commit with a clear versioned message:

```powershell
git commit -m "Add V4 DevOps resume"
```

Verify and publish:

```powershell
git log -1 --oneline
git push origin main
git status
```

Do not use `git add .` unless every changed and untracked file has been reviewed and should be included.

## 5. Updating README.md

Use [README.md](./README.md) as the repository inventory and profile summary.

After changing resume content, update the README only if the following information changed:

- Name or contact details
- Employment details
- Education details
- Core skills
- Resume version list
- Repository URL or branch

Keep PDF filenames in the README exact, and use URL-encoded links for filenames containing spaces.

Validate Markdown links by opening the README locally or through a Markdown preview.

## 6. Handling Paths with Spaces

Quote complete paths containing spaces:

```powershell
git add -- "DEVOPS -sandeshV1.pdf"
git status
```

Check the exact filename before staging:

```powershell
Get-ChildItem
```

Do not stage a PDF based on a partially typed filename.

## 7. Modified, Deleted, and Untracked Files

Distinguish file states:

- **Modified:** tracked file content changed.
- **Deleted:** tracked file is missing from the working tree.
- **Untracked:** file is not tracked by Git.
- **Staged:** selected changes are ready for the next commit.
- **Committed:** staged changes are saved in local history.
- **Pushed:** commit is published to the remote.

The repository previously recorded `sandesh-devops-modi.pdf` as deleted. Do not restore or publish it automatically. If it should remain intentionally deleted, commit the deletion explicitly after review:

```powershell
git add -- "sandesh-devops-modi.pdf"
git diff --cached --stat
git diff --cached -- "sandesh-devops-modi.pdf"
git commit -m "Remove obsolete DevOps resume PDF"
```

If the deleted file was accidental:

```powershell
git restore -- "sandesh-devops-modi.pdf"
```

## 8. Nothing Added to Commit

If `git commit` reports that nothing was added:

```powershell
git status
git diff
git diff --cached
```

Confirm whether changes are unstaged or untracked. Stage the reviewed file and retry:

```powershell
git add -- "Sandesh-Halthoor-DevOps-V4.pdf"
git diff --cached --stat
git status
git commit -m "Add V4 DevOps resume"
```

## 9. Amending the Latest Commit

Amend only the latest local commit that has not been published or where the team has agreed to a history rewrite:

```powershell
git commit --amend -m "Add V4 DevOps resume"
git log -1 --oneline
```

If the commit was already pushed, do not rewrite it solely to change a message. Coordinate with repository collaborators before force-pushing.

## 10. Merge or Rebase Conflicts

### 10.1 Inspect the operation

```powershell
git status
git diff --name-only --diff-filter=U
git ls-files -u
```

If a README or SOP conflict is unresolved:

```powershell
git diff --cc -- README.md
git diff --cc -- SOP.md
```

Inspect the conflict stages:

```powershell
git show :1:README.md
git show :2:README.md
git show :3:README.md
```

Index stages mean:

- Stage 1: common ancestor
- Stage 2: current/base side
- Stage 3: commit being replayed or merged

During a rebase, base-side terminology may differ from a merge. Always review the actual file content rather than choosing `ours` or `theirs` by label alone.

### 10.2 Resolve a text file

Open the conflicted file:

```powershell
notepad README.md
```

Remove conflict markers, preserve the correct resume information, save the file, and validate:

```powershell
git diff --check
git diff -- README.md
```

Stage it after resolution:

```powershell
git add -- README.md
git diff --cached --check
git diff --name-only --diff-filter=U
```

Continue or abort the operation:

```powershell
git rebase --continue
```

Or:

```powershell
git rebase --abort
```

Use `git rebase --skip` only when intentionally omitting the commit currently being replayed. Do not use `--skip` as a conflict-clearing shortcut.

For PDF conflicts, resolve the conflict by deciding which version to keep or rename. Git cannot merge binary PDF content; compare the PDFs and remove or rename only after review.

## 11. VS Code File-Newer Warning

Do not choose **Overwrite** blindly.

1. Use Compare to inspect the editor buffer and on-disk file.
2. Preserve any needed unsaved information.
3. Save the reconciled disk version.
4. Reopen the file and run `git diff --check`.

## 12. Final Verification

Before pushing:

```powershell
git status
git diff --cached --stat
git diff --cached --check
git log -3 --oneline --graph --decorate
```

Before completion:

```powershell
git push origin main
git status
git status --short --branch
```

The branch should be up to date with `origin/main`, with no unintended staged, modified, deleted, or untracked resume files.

## 13. Safety Checklist

- Confirm the repository path and active branch.
- Review PDFs and Markdown before staging.
- Preserve earlier resume versions.
- Quote filenames containing spaces.
- Review staged changes and whitespace.
- Do not publish personal information unintentionally.
- Do not overwrite or restore files without confirming intent.
- Do not force-push routine updates.
- Resolve binary PDF conflicts manually; PDFs cannot be text-merged.
- Verify final Git status and remote synchronization.
