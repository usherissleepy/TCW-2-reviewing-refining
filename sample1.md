
# Understanding the Git Workflow

In Git, three commands — `git status`, `git add`, and `git commit -m` — help you track and save your work in stages.

- **`git status`** tells you what's changed in your working directory.
- **`git add`** stages those changes, preparing them for a commit.
- **`git commit -m "message"`** saves a snapshot of the staged changes to your repository history.

## 🎻 Metaphor: The Orchestra Rehearsal

Think of your project like an orchestra:
- `git status` is the **conductor checking** which musicians (files) are ready.
- `git add` is the **musicians tuning up and getting on stage** — they're now ready to perform.
- `git commit -m` is the **performance** — you're recording the final version for the archive.

## 💻 Example

```bash
git status  
git add index.html style.css  
git commit -m "Add homepage layout"
```

This sequence checks your current work, stages the relevant files, and permanently saves that version.

Each command plays a role in keeping your codebase organized and your project history meaningful.
