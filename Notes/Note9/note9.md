# Note 9


## 1. The `grep` Command

### Definition

`grep` searches for a pattern, which is a word or text we look for, and prints only the lines that match.

### Usage/Formula

```bash
grep [options] "pattern" filename
```
### Common Options
- `Ewn`— search for  more than one word.
- `-i` — Ignores uppercase and lowercase differences.
- `-n` — Displays the line number of each match.
- `-v` — Displays lines that do not match the pattern.
- `-r` — Searches recursively through directories.
- `-c` — Counts the matching lines.

### Examples

**Example 1:search for  more than one word.**

```bash
grep -Ewn 'horror|love|scare' ~/Documents/Books/dracula.txt
```

**Example 2: Perform a case-insensitive search**

```bash
grep -i "error" system.log
```
This finds `error`, `Error`, `ERROR`, and other capitalization variations.

**Example 3: Display matches with line numbers**

```bash
grep -n "SUCCESS" access.log
```
This displays every line containing `SUCCESS` and includes its line number.

**Example 4: Display lines that do not contain a pattern**

```bash
grep -v "DENIED" access.log
```
This displays all lines except those containing `DENIED`.

---

## 2. The `awk` Command

### Definition

`awk` works line by line and column by column. A column is called a field.

By default, `awk` separates fields using spaces. The fields are identified as `$1`, `$2`, `$3`, and so on. `$0` represents the entire line.

### Usage/Formula

```bash
awk [options] 'pattern {action}' filename
```

### Examples

**Example 1: Display the first field**

```bash
awk '{print $1}' employees.txt
```

**Example 2: Display usernames from `/etc/passwd`**

```bash
awk -F: '{print $1}' /etc/passwd
``

**Example 3: Add descriptive text to the output**

```bash
awk -F: '{print "The user:", $1, "uses the shell:", $7}' /etc/passwd
```

**Example 5: Skip the first line of a CSV file**

```bash
awk -F, 'NR > 1 {print $1, $3}' cars.csv
```

`NR > 1` skips the header. The command displays the first and third fields from the remaining lines.

---

## 3. The `sed` Command

### Definition

The `sed` command is a stream editor. It reads text line by line and can search, replace, delete, or print selected text.

By default, `sed` displays the changed output in the terminal without changing the original file.

### Usage/Formula

```bash
sed [options] 'command' filename
```

The formula for replacing text is:

```bash
sed 's/old-text/new-text/g' filename
```

In this formula:

- `s` means substitute or replace.
- `old-text` is the text being replaced.
- `new-text` is the replacement.
- `g` replaces every match on each line.

### Examples

**Example 1: Replace semicolons with commas**

```bash
sed 's/;/,/g' cars.csv
```

**Example 2: Save replaced text in another file**

```bash
sed 's/;/,/g' cars.csv > updated_cars.csv
```

**Example 3: Replace spaces with underscores**

```bash
sed 's/ /_/g' names.txt
```

**Example 4: Delete blank lines**

```bash
sed '/^$/d' notes.txt
```
This removes blank lines from the displayed output. It does not change the original file.

**Example 5: Change the original file directly**

```bash
sed -i 's/error/ERROR/g' system.log
```
---

## 4. Using the Pipe `|`

### Definition

The pipe symbol `|` sends the output of one command to another command as input. It allows multiple commands to work together.

### Usage/Formula

```bash
command1 | command2
```

The output of `command1` becomes the input of `command2`.

### Examples

**Example 1: Filter directory contents**

```bash
ls -l | grep ".txt"
```

**Example 2: Count users with Bash login access**

```bash
grep "/bin/bash" /etc/passwd | wc -l
```

**Example 3: Extract usernames from matching accounts**

```bash
grep "/bin/bash" /etc/passwd | awk -F: '{print $1}'
```

---

## 5. Saving Output with `>`

### Definition

The `>` operator saves a command’s output to a file. If the file does not exist, Linux creates it. If the file already contains information, `>` replaces its existing contents.

### Usage/Formula

```bash
command > filename
```

### Examples

**Example 1: Save directory contents**

```bash
ls > files.txt
```
This saves the output of `ls` in `files.txt`.

**Example 2: Create a file using `echo`**

```bash
echo "Hello linux" > linux.txt
```

**Example 3: Save Honda vehicles in a CSV file**

```bash
grep "Honda" cars.csv > honda.csv
```
This saves every line containing `Honda` in `honda.csv`.

---

## 6. Appending Output with `>>`

### Definition

The `>>` operator adds command output to the end of a file without deleting its existing contents. If the file does not exist, Linux creates it.

### Usage/Formula

```bash
command >> filename
```

### Examples

**Example 1: Add text to an existing report**

```bash
echo "Report completed" >> report.txt
```

**Example 2: Add the current date**

```bash
date >> report.txt
```

**Example 3: Add Honda vehicles to a CSV file**

```bash
grep "Honda" cars.csv >> honda.csv
```

This appends all matching Honda records to `honda.csv`.