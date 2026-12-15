# Final Exam Notes

1. How to clone a GitHub repository
   `git+clone+repositoryLink+.git`
   After that, I go inside the new folder with cd:
   `cd repository-name`

2. How to use the git commands
   
| Command | What it does |
|-------------------|----------------------------------------|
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

```bash
sudo apt install pandoc
pandoc finalNotes.md -o finalNotes.pdf
```
---
## 5. How to compress (zip) a directory/folder in Debian

To zip a folder means to put all its files into one smaller file, so I can copy it or send it easily. In Debian I use the `zip` command. The `-r` means recursive, which means zip the folder and everything inside it.

```bash
zip -r notes.zip final_exam_study_notes
```

This makes a file called `notes.zip` from the folder `final_exam_study_notes`.

To see what is inside a zip file without opening it, I use:

```bash
unzip -l notes.zip
```

To unzip a file, which means to take the files back out, I use:

```bash
unzip notes.zip
```
---
## 6. What are absolute paths and relative paths?

A path is the address of a file or folder. There are two kinds of paths.

An **absolute path** starts with `/`, which is the root, the top of the filesystem. It works from anywhere, because it gives the full address from the root. For example, `/home/user/practice/names.txt` is an absolute path.

A **relative path** does not start with `/`. It starts from where I am now, my current folder. For example, if I am in `/home/user/practice`, then `names.txt` means the same file as `/home/user/practice/names.txt`. If I am in `/home/user`, then `practice/names.txt` means the same file.

`pwd` to see where I am now, and `cd` to move to another folder.

```bash
pwd
cd /home/user/practice
pwd
cd practice
```

### Examples with commands

Creating a file using an absolute path:

```bash
touch /home/user/practice/newfile.txt
```

This makes `newfile.txt` in `/home/user/practice`, no matter where I am now.

Creating the same file using a relative path, when I am already in `/home/user/practice`:

```bash
touch newfile.txt
```

Copying a file with an absolute path:

```bash
cp /home/user/practice/names.txt /home/user/backup/names.txt
```

Copying the same file with a relative path, when I am in `/home/user/practice`:

```bash
cp names.txt ../backup/names.txt
```

Here `..` means the parent folder, which is one folder up, so `../backup/` means the `backup` folder next to `practice`.

---
## 7. How to work with the manual pages (man command)?

The `man` command opens the manual page for a command. The manual explains what the command does, what options it has, and gives examples. `man` is short for manual.

```bash
man ls
```
This opens the manual for `ls`. Arrow keys or Page Up and Page Down to move up and down. `q` to quit and go back to the terminal.

Other examples:

```bash
man grep
man cp
man man
```
The last one, `man man`, opens the manual for the `man` command itself, so I can learn how `man` works.

If I do not know which command I need, I can search all manual pages for a word:

```bash
man -k copy
```
This searches for the word `copy` in all manual pages and shows the commands that match.
-----

## 8. How to parse (search) for specific words in the manual page

To parse means to search inside a page for a specific word. When I am inside a manual page, I can use `/` to search.

1. Open a manual page:

```bash
man ls
```

2. Press `/`, then type the word want to find, then press Enter:

```text
/-l
```
This finds the first place where `-l` appears in the page.

3. Press `n` to go to the next match, and `N` (capital N) to go to the previous match.

4. Press `q` to quit the manual page.

Another example:

```bash
man grep
```
Then `/-i` and Enter to find where `-i` is explained. `n` again and again to see each place where `-i` appears. This is how I learn what an option does without reading the whole page.

---
## 9. How to redirect output (>, >>, and |)

Redirection means I send the output of a command somewhere else, instead of only showing it on the screen. There are three main ways.

### `>` — write to a file, and overwrite it

One `>` writes the output to a file. If the file already exists, it erases the old content first.


```bash
echo "this is my first line > files.txt
```
This text will saves  in `files.txt`. If `files.txt` already had text in it, that text is gone now.

### `>>` — append to a file

Two `>>` add the output to the end of a file. It does not erase the old content. This is covered in more detail in question 10.

```bash
echo "this is my second line >> files.txt
```

This time text will be to the end of `files.txt`.

  
### `|` — pipe, send output to another command

The pipe `|` sends the output of one command into another command as its input. The second command then works on that output. This is covered in more detail in question 11.

```bash
cat /etc/passwd | wc -l
```

This works in two parts:
- cat /etc/passwd displays the file.
- | sends that output to wc -l.
- wc -l counts the lines.
  
```bash
cat /etc/passwd | sort
```
This sends the contents of /etc/passwd to sort, which displays the lines in alphabetical order.

`ls -A -m ~ >> file_report.txt`

Explanation:
- ls lists files.
- -A includes hidden files but excludes . and ...
- -m separates the names with commas.
- ~ represents your home directory.
- >> appends the output without deleting existing content.
- file_report.txt is the destination file.

---

## 10. How to append the output of a command to a file

To append means to add to the end of a file, without erasing what is already there. Use `>>` for this.

```bash
echo "First line" > notes.txt
echo "Second line" >> notes.txt
```
The first command uses `>` and makes `notes.txt` with `First line` in it. The second command uses `>>` and adds `Second line` to the end, so the file now has both lines.

Another example:

```bash
date >> notes.txt
ls >> notes.txt
```

Each time, the new output goes at the end of `notes.txt`. If I used `>` by mistake, the old lines would be erased. So `>` only when I want a new file, and `>>` when I want to add to a file I already have.

List all the files (including hidden but not the .. and .) in your home  directory in a comma-separated format and append the output to the file_report.txt file.
```bash
ls -A -m ~ >> file_report.txt
```

To check the result with:

```bash
cat notes.txt
```
---

## 11. How and when to redirect the output of a command to another (pipes)

A pipe, written as `|`, sends the output of one command into another command. The second command then works on that output, instead of on a file.

I use a pipe when I want to do two jobs in one line: first get some output, then filter it, sort it, count it, or show only part of it.

### Examples

List files, then keep only the text files:

```bash
ls | grep txt
```

Show a file, then search for one word in it:

```bash
cat names.txt | grep 72.56
```

This shows only the line with `72.56.105.12` in it.

List files, then sort them:

```bash
ls | sort
```

Show a long file, then show only the first 5 lines:

```bash
cat names.txt | head -n 5
```

Count how many lines are in a file:

```bash
cat names.txt | wc -l
```

I use a pipe when the first command makes a lot of output and I only want part of it, or when I want to chain two simple commands together instead of making a middle file.

---

## 12. How to use echo and output redirection to create a new file that contains some text

The `echo` command prints text on the screen. With `>` I can send that text into a file instead, which creates a new file with that text in it.

```bash
echo "Hello World!" > hello.txt
```

This makes a file called `hello.txt` with the text `Hello World!` in it. I can check it with:

```bash
cat hello.txt
```

To add another line to the same file, I use `>>`:

```bash
echo "My name is Shantonu Mohammed" >> hello.txt
```

To make a file with more than one line at once, I use `echo -e` with `\n` for a new line:

```bash
echo -e "Line one\nLine two\nLine three" > lines.txt
```

Here `-e` tells `echo` to understand `\n` as a new line. Without `-e`, `\n` would just print as plain text.

---

## 13. How to use wildcards (for copying and moving multiple files at the same time)

A wildcard is a special character that matches many file names at once. Wildcards with `cp` and `mv` when need to copy or move many files in one command, instead of typing each name.

| Wildcard | What it matches |
|---|---|
| `*` | Anything, any number of characters. |
| `?` | Only one character. |
| `[0-9]` | List files containing digits. |
| `[a-z]` | List files with lowercase letters |

### Examples

Copy all text files to the backup folder:

```bash
cp *.txt backup/
```
Here `*.txt` means every file that ends in `.txt`.

Move all text files to the backup folder:

```bash
mv *.txt backup/
```
Copy all files that start with `file`, then one more character, like `file1` and `file2`:

```bash
cp file? backup/
```
List all files that start with `a`, `b`, or `c`:

```bash
ls [abc]*.txt
```
---

## 14. How to use brace expansion (for creating entire directory structures in a single command)

Brace expansion uses `{ }` to make many names at once. Linux expands the braces before it runs the command, so one short command can make a whole folder structure.

### Examples

Make three folders in one command:

```bash
mkdir folder1 folder2 folder3
```
The same job with brace expansion is shorter:

```bash
mkdir {folder1,folder2,folder3}
```
```bash
mkdir asset{q1..}
```
Make a whole project structure in one command:

```bash
mkdir -p project/{docs,images,videos}
```
This makes `project`, and inside it `docs`, `videos` and `images`, all at once. The `-p` means make parent folders too if they do not exist yet.

Create 3 html files
```bash
touch {index,about,contact}.html
```

Create 10 files numbered 1 to 10
```bash
touch file{1..10}.txt
```

Create a directory structure in a single command:
```bash
mkdir -vp website/{assets,scripts,extras}
```

Create an even more complex directory structure
```bash
mkdir -vp website/{assets/{imgs,audio},scripts/{js,python},extras/{docs,helper}}
```

Create files in increments using A to Z in the file name
```bash
touch file{A..Z}.txt
```
Remove the same files created in the previous example:
```bash
rm file{A..Z}.txt
```
---

## 15. How to create a simple "hello world" shell script

A shell script is a text file with commands in it. The first line is `#!/bin/bash`, which tells Linux to use Bash to run the file.

1. Make a file called `hello.sh`:

```bash
touch hello.sh
```

2. Open it in a text editor and write this in it:

```bash
#!/bin/bash
echo "Hello World!"
```

3. Make the file executable, which means give it permission to run:

The most basic way of running a script is using the following formula:
```bash
shell + path/to/script
```
For example, we know that our shell is bash and we placed our script in ~/scripts/ therefore the command to execute our script will be:
```bash
bash ~/scripts/hello.sh
```
---

## 16. How to use variables in a shell script

A variable is a name that holds a value. So we do not have to type the same value again and again. 

### Environment variables

Linux already has some variables. Here are:

| Variable | What it means |
|---|---|
| `$HOME` | My home folder, for example `/home/user`. |
| `$USER` | My username. |
| `$PWD` | The folder I am in now, present working directory. |

### My own variable

We can make our own variable by writing a name, `=`, and a value, with no spaces around the `=`.

```bash
name="Shantonu Mohammed"
echo "Hello, $name!"
```
The output is:

```text
Hello, Shantonu Mohammed!
```

### Example script with environment variables

```bash
#!/bin/bash
echo -e "\t\tHello\t$USER!"
echo -e "Current Working Directory:\t$PWD"
echo -e "\tChanging to /usr/share/themes"
cd /usr/share/themes
echo -e "Changing directories to:\t$HOME"
echo -e "Current working directory:\t$PWD"
echo -e "Previous working directory:\t$OLDPWD"
```
---

## 17. Commands — definition, syntax, and examples

### a. awk

**Definition:** `awk` works line by line and column by column. A column is called a field. `$1` is the first field, `$2` is the second field, and `$0` is the whole line. By default, spaces separate the fields.

**Syntax:** `awk 'pattern {action}' file`

```bash
awk '{print $1}' names.txt
```

Print only the first field or column from file `names.txt`.Understanding AWK Fields and Variables

    $0 - Represents the entire current record (line).
    $1 - Represents the first field.
    $2 - Represents the second field.
    $NF - Represents the last field.
    NF - Represents the number of fields in the current record.
    NR - Represents the total record number processed so far.
    FS - Represents the input field separator.
    OFS - Represents the output field separator.
    BEGIN - Executes commands before processing input.
    END - Executes commands after processing all input.


### b. cat

**Definition:** `cat` displays, combines, or creates text files.

**Syntax:** `cat [options] file`

```bash
cat names.txt
```

Show the whole file on the screen.

```bash
cat -n names.txt
```

Show the file with line numbers, because of `-n`.

```bash
cat names.txt fruits.csv
```

Show both files, one after the other.

```bash
cat names.txt fruits.csv > all.txt
```

Join the two files and save the result in a new file called `all.txt`.

### c. cp

**Definition:** `cp` copies a file or a folder. 

**Syntax:** `cp [options] source destination`

```bash
cp names.txt names-backup.txt
```

Copy `names.txt` to a new file called `names-backup.txt`. The first file stays where it is.

```bash
cp names.txt /home/user/backup/
```

Copy `names.txt` into the `backup` folder.

```bash
cp -r practice practice-backup
```

Copy the whole `practice` folder, with everything inside it, to `practice-backup`.

```bash
cp *.txt backup/
```

Copy all files that end in `.txt` to the `backup` folder, in one command.

### d. cut

**Definition:** `cut` extracts selected characters or fields from each line of a file.
**Syntax:** `cut [options] filename`

```bash
cut -c1-5 names.txt
```
Take the first 5 characters of each line. For `Shantonu Mohammed`, this prints `Shant`.

```bash
cut -d, -f2 fruits.csv
```
Take the second field, with a comma as the separator. For `apple,banana,cherry`, this prints `banana`.

```bash
cut -d, -f1,3 fruits.csv
```
Take the first and third fields. This prints `apple,cherry`.

```bash
cut -d: -f1 names.txt
```
Take the first field, with a colon as the separator. For `user:shanto`, this prints `user`.

### e. grep

**Definition:** `grep` searches for a pattern, which is a word or text I am looking for, and prints only the lines that match. With `-i` it ignores capital and small letters. With `-n` it shows the line number.

**Syntax:** `grep [options] pattern file`

search for  more than one word:

```bash
grep -Ewn 'horror|love|scare' ~/Documents/Books/dracula.txt
```

Display a list of users with the /bin/bash login shell

```bash
grep -i "/bin/bash" /etc/passwd
grep -i $USER /etc/passwd
```

```bash
grep -i "shantonu" names.txt
```
Find `shantonu` and ignore capital and small letters, so it matches `Shantonu`.

```bash
grep -n "10.10" names.txt
```
Find `10.10` and show the line number with it.


```bash
ls | grep txt
```
List files, then keep only the lines with `txt` in them.

### f. head

**Definition:** `head` shows the first 10 lines of a file. If I want a different number, I can use `-n` and then the number.

**Syntax:** `head [options] file`

```bash
head names.txt
```
Show the first 10 lines. My `names.txt` only has 3 lines, so it shows all 3.

```bash
head -n 5 names.txt
```
Show the first 5 lines.

```bash
head -n 20 /var/log/syslog
```
Show the first 20 lines of the system log file.

```bash
head names.txt fruits.csv
```
Show the first lines of both files, with a header for each file.

### g. ls

**Definition:** `ls` lists what is inside a folder. Alone it shows only names. With `-l` it shows a long list with permissions, owner, size, and date. With `-a` it also shows hidden files, which start with a dot.

**Syntax:** `ls [options] [folder]`

```bash
ls
```
List the files in the folder I am in now.

```bash
ls -l
```
List files in a long list, with permissions, owner, size, and date.

```bash
ls -la
```
List all files, including hidden files, in a long list.

```bash
ls -lh /home
```
List the files in `/home` in a long list, with sizes that are easy to read, like KB and MB, because `-h` means human readable.

```bash
ls *.txt
```
List only the files that end in `.txt`.

### h. man

**Definition:** `man` opens the manual page for a command. The manual explains what the command does and all its options. We can read it with the arrow keys, press `/` and type a word to search inside it, `n` for the next match, and `q` to quit.

**Syntax:** `man command`

```bash
man ls
```
Open the manual for `ls`.

```bash
man grep
```
Open the manual for `grep`.

```bash
man man
```
Open the manual for the `man` command itself.

```bash
man -k copy
```
Search all manual pages for the word `copy`. This helps when I do not know which command I need.

### i. mkdir

**Definition:** `mkdir` makes a directory, which is the Linux word for a folder. With `-p` it makes parent folders too if they do not exist yet, so I can make a full path in one command.

**Syntax:** `mkdir [options] folder`

```bash
mkdir homework
```
Make a folder called `homework`.

```bash
mkdir -p school/cis106/notes
```
Make `school`, then `cis106` inside it, then `notes` inside that, all in one command.

```bash
mkdir folder1 folder2 folder3
```
Make three folders in one command.

```bash
mkdir -p project/{src,docs,images}
```
Make `project`, and inside it `src`, `docs`, and `images`, all in one command, using brace expansion.

### j. mv

**Definition:** `mv` moves a file or a folder to a new place, or renames it. The first name is the source, and the second name is the destination. Unlike `cp`, the original is gone from the old place after I move it.

**Syntax:** `mv source destination`

```bash
mv names.txt old-names.txt
```
Rename `names.txt` to `old-names.txt`.

```bash
mv names.txt backup/
```
Move `names.txt` into the `backup` folder.

```bash
mv *.txt backup/
```
Move all files that end in `.txt` to the `backup` folder, in one command.

```bash
mv practice/ school/
```
Move the whole `practice` folder into the `school` folder.

### k. tac

**Definition:** `tac` is `cat` spelled backwards, and it does the opposite job. It prints a file from the last line to the first line.

**Syntax:** `tac file`

```bash
tac names.txt
```
Show `names.txt` in reverse order, last line first.


```bash
tac names.txt > reversed.txt
```
Save the reversed file in a new file called `reversed.txt`.

### l. tail

**Definition:** `tail` shows the last 10 lines of a file. 

**Syntax:** `tail [options] file`

```bash
tail names.txt
```
Show the last 10 lines. If `names.txt` only has 3 lines, so it shows all 3.

```bash
tail -n 5 names.txt
```
Show the last 5 lines.

### m. touch

**Definition:** `touch` makes a new empty file. If the file already exists, `touch` does not delete anything. It only updates the time of the file to now.

**Syntax:** `touch file`

```bash
touch notes.txt
```
Make a new empty file called `notes.txt`.

```bash
touch file1.txt file2.txt file3.txt
```
Make three empty files in one command.

```bash
touch report-{1..3}.txt
```
Make `report-1.txt`, `report-2.txt`, and `report-3.txt`, using brace expansion.

```bash
touch /home/user/practice/newfile.txt
```
Make an empty file using an absolute path, no matter where I am now.


### n. tr

**Definition:** `tr` translates, replaces, or removes characters from input. It usually receives input through a pipe.

**Syntax:** `command | tr 'original_characters' 'replacement_characters'`

```bash
echo "hello" | tr 'a-z' 'A-Z'
```
Change small letters to capital letters. The output is `HELLO`.

```bash
cat names.txt | tr 'a-z' 'A-Z'
```
Show `names.txt` with all small letters changed to capital letters.

```bash
echo "apple,banana" | tr ',' ' '
```
Change a comma into a space. The output is `apple banana`.

```bash
echo "hello world" | tr -d ' '
```
Delete all spaces. The `-d` means delete. The output is `helloworld`.

### o. tree

**Definition:** `tree` shows the folders and files in a tree shape structure.

**Syntax:** `tree [folder]`

```bash
tree
```
Show the tree for the folder I am in now.

```bash
tree project
```
Show the tree for the `project` folder.

```bash
tree -L 2
```
Show only 2 levels deep, so a big folder does not fill the whole screen.

```bash
tree /home/user/practice
```

Show the tree for a folder using an absolute path.

---

To check how many directories are in your home directory:
`ls -lA ~ | grep '^d' | wc -l`


Add text between the fields and save to a new file with `awk` command:
```bash
awk -F: '{print "The user: " $1 " logs in with: " $7 " and their home directory is: " $6}' /etc/passwd > report_users.txt
```
Then use awk to modify the output so that it shows: username = login shell:
```bash
grep '/bin/bash$' /etc/passwd | awk -F: '{print $1 " = " $7}'
```
