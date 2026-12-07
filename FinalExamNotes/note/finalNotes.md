# Final Exam Notes

1. How to clone a GitHub repository
   `git+clone+repositoryLink+.git`
   After that, I go inside the new folder with cd:
   `cd repository-name`

2. How to use the git commands
   | Command | What it does |
|---|---|
| `git clone <url>` | Download a copy of a repo from GitHub. |
| `git status` | Show which files changed, and which files are ready to commit. |
| `git add <file>` | Add one file to the next commit. |
| `git add .` | Add all changed files in this folder to the next commit. |
| `git commit -m "message"` | Save the added files with a short message about what I changed. |
| `git push` | Send my commits from my computer to GitHub. |
| `git pull` | Get the newest changes from GitHub to my computer. |
| `git log` | Show the list of commits I made before. |
| `git diff` | Show what I changed in a file, before I commit it. |

## 3. How to write a Markdown file that contains images and proper formatting

### Headings

```
# Big title
## Section heading
### Small heading
```

### Text

`**bold**` for made words bold , `*italic*` for a small stress, and `` `code` `` for a command or file name inside a sentence. 

### Lists

A bullet list uses `-` at the start of each line. A numbered list uses `1.`, `2.`, `3.`.

### Links and tables

A link is `[text](https://example.com)`. A table uses `|` between columns, and a line of `-` under the header.

```example
| Command | What it does |
|---|---|
| `ls` | List files |
```

### Images

A normal image in Markdown is `![description](image.png)`.

## 4. How to convert a Markdown file to PDF

There are two easy ways. I use the first way in VS Code, and the second way in the terminal.

### In VS Code

1. Open my `.md` file.
2. Right-click in the file and choose **Markdown PDF: Export (pdf)**.
3. The PDF is saved in the same folder as the Markdown file.

### In the terminal with pandoc

Pandoc is a tool that changes a file from one format to another. First I install it, then I run one command.

```
sudo apt install pandoc
pandoc finalNotes.md -o finalNotes.pdf
```

Here `finalNotes.md` is the file I have, `-o` means output, and `finalNotes.pdf` is the file I want to make. After that, I check the PDF and push both files to GitHub.

---