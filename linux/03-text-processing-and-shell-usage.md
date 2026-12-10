# Linux Notes · Phase 3: Text Processing & Shell Usage

[◀ Previous: Files, Permissions & Users](02-files-permissions-and-users.md) · [⬅ Back to index](README.md) · [Next: Processes, Services & System Monitoring ▶](04-processes-services-and-system-monitoring.md)

### grep

```bash
grep -i "error" file       # case-insensitive
grep -r "TODO" /src        # recursive
grep -v "debug" file       # invert (exclude)
grep -n "x" file           # show line numbers
grep -c "x" file           # count matches
grep -l "x" *.log          # file names only
grep -E "err|fail" file    # extended regex
grep -w "word" file        # whole word
grep -A3 -B2 "x" file      # 3 lines After, 2 Before
```

### sed

sed is a **s**tream **ed**itor that finds and replaces or edits text non-interactively.

```bash
sed 's/old/new/' file      # first occurrence per line
sed 's/old/new/g' file     # all occurrences
sed -i 's/old/new/g' file  # edit in place
sed -n '5,10p' file        # print lines 5-10
sed '/^$/d' file           # delete empty lines
sed '3d' file              # delete line 3
```

### awk

awk is a column/field-based text processor.

```bash
awk '{print $1}' file                  # 1st column
awk -F: '{print $1, $7}' /etc/passwd   # custom delimiter
awk -F: '$3 > 1000' /etc/passwd        # filter rows
awk '{sum+=$2} END {print sum}' file   # sum a column
awk 'NR==5' file                       # print line 5
```

> 💡 **Remember:** grep = FIND lines, sed = EDIT lines, awk = PROCESS COLUMNS.

### Other Text Tools

```bash
cut -d: -f1 /etc/passwd     # cut fields
sort file | uniq -c         # count unique lines (sort first!)
sort -nr                    # numeric, reverse
wc -l file                  # count lines
tr 'a-z' 'A-Z'              # translate chars
diff file1 file2            # compare
tee file                    # write to file AND stdout
xargs                       # build commands from input
```

**Classic interview one-liner: the top 10 IPs in an access log:**

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -10
```

### Redirection and Pipes

| Symbol | Meaning |
|---|---|
| `>` | stdout to file (overwrite) |
| `>>` | stdout append |
| `<` | stdin from file |
| `2>` | stderr to file |
| `2>&1` | stderr to wherever stdout goes |
| `&>` | both stdout and stderr |
| `\|` | pipe stdout to the next command's stdin |
| `/dev/null` | the black hole |

File descriptors: **0 = stdin, 1 = stdout, 2 = stderr**.

`cmd > out.log 2>&1` redirects everything to the file (order matters!).

### find

```bash
find / -name "*.log"                 # by name
find . -type f -size +100M           # files > 100MB
find . -mtime -7                     # modified in the last 7 days
find . -mtime +30 -delete            # delete files older than 30 days
find . -perm 777                     # by permission
find . -user john                    # by owner
find . -name "*.tmp" -exec rm {} \;  # execute on each
find . -empty                        # empty files/dirs
```

### Environment Variables

```bash
echo $PATH $HOME $USER $SHELL
export VAR=value       # make available to child processes
env / printenv         # list all
unset VAR
```

Persist them in `~/.bashrc` (per user, interactive shells), `~/.bash_profile` (login shells), or `/etc/profile` / `/etc/environment` (system-wide). Reload with `source ~/.bashrc`.

### alias and history

`alias ll='ls -la'`. `history` lists past commands. `!!` repeats the last command. `!50` runs command #50. `Ctrl+R` does a reverse search.

### Archiving and Compression

```bash
tar -cvf a.tar dir/        # create
tar -xvf a.tar             # extract
tar -czvf a.tar.gz dir/    # create + gzip
tar -xzvf a.tar.gz -C /dst # extract to a dir
tar -tvf a.tar             # list contents
gzip / gunzip, bzip2, xz, zip / unzip
```

> 💡 **Remember:** c = create, x = extract, v = verbose, f = file, z = gzip, j = bzip2, t = list.

[◀ Previous: Files, Permissions & Users](02-files-permissions-and-users.md) · [⬅ Back to index](README.md) · [Next: Processes, Services & System Monitoring ▶](04-processes-services-and-system-monitoring.md)
