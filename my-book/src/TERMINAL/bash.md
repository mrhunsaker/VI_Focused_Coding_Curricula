# Bash Track: macOS and Linux Terminal Skills

```admonish warning title="Syntax boundary warning — Bash"
Bash variable expansion uses `$name` or `${name}`; assignment has no spaces around `=`. Command substitution uses `$(...)`, and tests commonly use `[[ ... ]]` or `[ ... ]`. PowerShell uses different variable, quoting, and pipeline semantics. Do not copy `$env:NAME`, `-eq`, or PowerShell cmdlets into Bash.

If a copied example fails, first identify which parser owns the text: Markdown, shell, SQL, regex, HTML, CSS, or the embedded programming language. Then consult that syntax's own rules instead of changing punctuation by trial and error.
```


## Scope

This track uses Bash syntax and common commands available on macOS and mainstream Linux distributions. macOS commonly opens zsh by default. Most commands in this track also work in zsh, but shell-specific behavior is identified where relevant. Linux distributions may package some utilities differently.

Complete the [terminal skills overview](TERMINAL_README.md) first. Work only inside a practice directory you create for these lessons.

## Lesson 1: Meet the terminal and shell

### Learning objectives

- Distinguish the terminal application from the shell.
- Recognize the command prompt and command line.
- Display the current working directory and identify the shell.

### Concepts

The terminal is the application that provides text input and output. Bash is a shell: it interprets commands and starts programs. The prompt is the shell's invitation to enter a command. Your prompt may contain your username, computer name, current directory, or other information; its appearance is configurable and is not a reliable substitute for checking the directory.

A command generally has a command name followed by options and arguments. Press Enter to run it. A command that finishes normally returns control to the prompt.

### Try it

```bash
pwd
whoami
uname -s
printf 'Terminal practice is ready.\\n'
```

### Expected behavior

- `pwd` prints the absolute path of the current working directory.
- `whoami` prints the current account name.
- `uname -s` identifies the operating-system kernel.
- `printf` prints the supplied text followed by a newline.

The exact paths and account name vary by computer.

### Activities

1. Run each command separately and describe its output.
2. Run `pwd` again after opening a new terminal window. Compare the locations.
3. Explain why the prompt's appearance does not prove which directory is active.

## Lesson 2: Paths and directory navigation

### Learning objectives

- Explain the difference between an absolute and relative path.
- Move to a directory and return to the home directory.
- List directory contents.

### Concepts

A path identifies a file or directory. An absolute path begins at the filesystem root, written `/` on macOS and Linux. A relative path is interpreted from the current working directory. A forward slash separates path components.

Special path names include `.` for the current directory, `..` for its parent, and `~` for your home directory. Use quotes around a path containing spaces.

### Try it

```bash
pwd
ls
ls -la
cd ~
pwd
mkdir -p terminal-practice/first-project
cd terminal-practice/first-project
pwd
cd ..
pwd
cd ~
```

### Expected behavior

The commands list the current directory, move to your home directory, create a nested practice directory, enter it, move to its parent, and return home. The `-la` options request a detailed listing that includes hidden entries; hidden names conventionally begin with a dot.

### Activities

1. Create `terminal-practice/first-project/notes` using `mkdir -p`.
2. Enter the `notes` directory using a relative path.
3. Return to your home directory using `cd ~`.
4. Explain the difference between `cd ..` and `cd ~`.

## Lesson 3: Create and manage files

### Learning objectives

- Create an empty file and a directory.
- Copy, move, rename, and remove practice items.
- Verify each change by listing the directory.

### Concepts

Use `touch` to create an empty file, `cp` to copy, `mv` to move or rename, and `rm` to remove a file. Use `mkdir` to create a directory. These commands act on the paths you provide; they do not ask whether you intended a different target.

For this lesson, use only the practice folder created in Lesson 2.

### Try it

```bash
cd ~/terminal-practice/first-project
mkdir -p notes
touch notes/todo.txt
cp notes/todo.txt notes/todo-backup.txt
mv notes/todo-backup.txt notes/archive.txt
ls -l notes
rm notes/archive.txt
ls -l notes
```

### Expected behavior

The first listing contains `todo.txt` and `archive.txt`. The second contains only `todo.txt`.

### Activities

1. Create a directory named `drafts` and an empty file named `drafts/idea.txt`.
2. Copy the file to `drafts/idea-copy.txt`.
3. Rename the copy to `idea-final.txt`.
4. List the directory and verify both files before deleting the copy.
5. Explain why you should inspect a target before using `rm`.

### Safety: deletion

`rm` removes files; it does not move them to a graphical trash folder. Recursive deletion with `rm -r` can remove an entire directory tree. Do not use `rm -rf`, wildcards, or recursive deletion in these introductory exercises. Never experiment with deletion from the filesystem root, your home directory, or a repository.

## Lesson 4: Command structure and efficient entry

### Learning objectives

- Identify command names, options, and arguments.
- Quote paths containing spaces.
- Use tab completion and command history.

### Concepts

Options modify command behavior. Many short options begin with one hyphen, such as `-l`; long options often begin with two, such as `--all`. Exact options depend on the command. Arguments identify the data or location on which the command operates.

Quotes keep spaces and shell-special characters inside one argument. The shell expands an unquoted wildcard such as `*.txt` to matching filenames before the command runs. This is useful but can affect more files than expected.

Press Tab to request completion. Press the Up Arrow to recall a previous command. Use Left Arrow and Right Arrow to edit the command line before pressing Enter.

### Try it

```bash
cd ~/terminal-practice
mkdir "project notes"
touch "project notes/first draft.txt"
ls -l "project notes"
printf '%s\\n' "A quoted path can contain spaces."
```

### Activities

1. Create a directory named `week one` and a file named `plan for week one.txt`.
2. Use Tab completion to finish a directory or filename.
3. Recall a previous harmless command with the Up Arrow, edit one argument, and run it.
4. Explain why quoting `project notes` matters.

## Lesson 5: Read, search, and filter text

### Learning objectives

- Display a text file.
- Search for a word or phrase.
- Understand basic output redirection and pipelines.

### Concepts

`cat` displays a file's contents. `less` opens a pager for longer output; press `q` to exit. `grep` searches text for a pattern. The vertical bar `|` sends one command's standard output to another command as input. The greater-than sign `>` redirects output to a file and replaces that file's previous contents; `>>` appends instead.

### Try it

```bash
cd ~/terminal-practice
printf 'apple\\nbanana\\napricot\\n' > fruit.txt
cat fruit.txt
grep 'ap' fruit.txt
grep -n 'ap' fruit.txt
cat fruit.txt | grep 'banana'
printf 'grape\\n' >> fruit.txt
cat fruit.txt
```

### Expected behavior

The first search finds `apple` and `apricot`. The `-n` option includes line numbers. The pipeline prints the matching `banana` line. The final listing includes the appended `grape`.

### Activities

1. Create a file containing three short lines of your own.
2. Search for one word and then a word that does not occur.
3. Use `grep -n` and explain the line number.
4. Explain the difference between `>` and `>>`.

## Lesson 6: Run programs and interpret results

### Learning objectives

- Run a command-line program from a known directory.
- Distinguish output from an error message.
- Understand the current working directory's effect on relative paths.

### Concepts

A program is a file or executable command that the shell starts. For a script, the runtime may be named explicitly. For example, `python3 hello.py` starts Python and asks it to run the file `hello.py`. A relative filename is resolved from the current working directory, not automatically from the script's location.

A process may print normal output to standard output or diagnostics to standard error. A nonzero exit status commonly indicates failure. In Bash, `$?` contains the exit status of the most recently completed command; inspect it immediately because the next command changes it.

### Try it

```bash
cd ~/terminal-practice
printf "print('Hello from the terminal')\\n" > hello.py
python3 hello.py
printf 'Exit status: %s\\n' "$?"
python3 missing-file.py
printf 'Exit status: %s\\n' "$?"
```

### Expected behavior

The first run prints `Hello from the terminal` and normally returns status `0`. The second run reports that the file cannot be found and normally returns a nonzero status. Exact diagnostic wording varies by Python version.

### Activities

1. Change the greeting and run the program again.
2. Run the program from a different directory using its absolute path.
3. Explain why `python3 hello.py` may fail when run from the wrong directory.
4. Record the difference between a program's printed output and its diagnostic.

## Lesson 7: Processes, help, and troubleshooting

### Learning objectives

- Interrupt a foreground process.
- Find built-in help and manual pages.
- Diagnose a missing command or incorrect path.

### Concepts

A running command is a process. Press Ctrl+C to send an interrupt to the foreground process. It usually stops the command, but a program may handle the interrupt differently.

Use `command --help` when supported. Use `man command` for a manual page; press `q` to exit. Not every command implements the same help option. A message such as `command not found` means the shell could not locate a command with that name in its command search path.

### Try it

```bash
man ls
man pwd
command -v python3
```

### Activities

1. Open the manual page for `ls` and exit with `q`.
2. Use `command -v` to locate `python3`.
3. Intentionally enter a misspelled harmless command and read the diagnostic.
4. Start a long-running command such as `sleep 60`, then stop it with Ctrl+C.

## Lesson 8: Variables, arguments, and scope in Bash

### Learning objectives

- Create and expand shell variables safely.
- Pass values to commands and functions through arguments.
- Distinguish shell variables from exported environment variables.
- Explain local and global variable scope and how variables behave inside loops and functions.
- Avoid relying on accidental state changes between commands.

### Concepts: a variable is a named value

A variable gives a value a name so a command or script can reuse it. In Bash, assignment has no spaces around the equals sign, and expansion uses a dollar sign:

```bash
student="Avery"
printf 'Hello, %s\\n' "$student"
```

Quote variable expansions in most cases: `"$student"` preserves the value as one argument, including spaces and wildcard characters. Unquoted `$student` can undergo word splitting and filename expansion. Use `"${student}"` when braces make the variable boundary clearer, especially next to other text.

```admonish warning title="Quote expansions to preserve argument boundaries"
Unquoted expansions can split one value into several words and expand wildcard characters into filenames. Use `"$name"` for ordinary argument passing; use deliberate array expansion such as `"${items[@]}"` when passing each array element separately.
```

A variable is not automatically a setting that every program can see. Bash has **shell variables** in the current shell. An **environment variable** is exported so that child processes started by the shell can inherit it:

```bash
course="Terminal basics"
export COURSE_LEVEL="beginner"

python3 -c 'import os; print(os.getenv("COURSE_LEVEL"))'
```

The child process can read the exported environment variable, but it cannot directly change the parent Bash shell's variables. A child process cannot normally update its parent's environment. Use environment variables for configuration that a launched program needs; use ordinary shell variables for values used by the current shell or script.

```admonish warning title="Exported values flow to children, not back to parents"
A child process inherits exported environment values when it starts, but changes made by that child do not rewrite the parent shell's environment. Use command output, files, or another explicit communication mechanism when a child must return information.
```

You can also give a variable a temporary value for one command:

```bash
MODE="practice" python3 -c 'import os; print(os.getenv("MODE"))'
printf 'MODE after command: %s\\n' "${MODE-unset}"
```

The assignment preceding a command supplies an environment value for that command's process. It does not permanently set the variable in the interactive shell.

### Passing values to commands and functions

A command receives arguments after its name. In a Bash script or function, positional parameters refer to those arguments: `$1` is the first, `$2` the second, and `"$@"` represents all arguments as separate values.

```bash
describe_file() {
    local file_name="$1"
    printf 'Requested file: %s\\n' "$file_name"
}

describe_file "class notes.txt"
```

The quoted argument is passed as one value even though it contains a space. Prefer named local variables inside a function rather than repeatedly using positional parameters throughout a long function.

### Local and global scope

At the top level of a Bash script or interactive shell, variables are available in that shell context. A variable created inside a function without `local` can modify a variable in the surrounding shell. Declare function implementation details with `local`:

```bash
status="ready"

check_status() {
    local message="checking"
    status="complete"
    printf '%s: %s\\n' "$message" "$status"
}

check_status
printf 'Outside function: %s\\n' "$status"
# message is not available here as a local variable
```

In Bash, `local` variables are scoped to the function invocation. Bash uses dynamic scoping for local variables: a function called by another function can see the caller's local variable if it refers to the same name and no nearer local variable shadows it. Avoid depending on that subtle behavior; pass values explicitly as arguments instead.

A loop does **not** create a separate variable scope in Bash. A loop variable commonly remains set to its final value after the loop finishes:

```bash
for item in red blue green; do
    printf '%s\\n' "$item"
done
printf 'Last item: %s\\n' "$item"
```

A pipeline or command substitution may run in a subshell depending on context. Changes made only in that subshell do not update the parent shell. This is a frequent source of surprises when trying to set a variable inside a piped loop.

```admonish warning title="A piped loop may not update the parent shell"
Bash commonly runs pipeline components in subshell environments. Do not assume that a variable assigned inside `producer | while read ...` will still contain the changed value afterward. Choose a loop form whose process behavior is explicit for your task.
```

### Variables used transiently in loops

A loop often uses a temporary variable to represent the current item. The variable is reassigned on each iteration; it is not a separate copy of the whole collection.

```bash
names=("Avery" "Jordan Lee" "Morgan")
for name in "${names[@]}"; do
    printf 'Processing: %s\\n' "$name"
done
```

Use a descriptive name such as `name`, `record`, or `file_path`. Avoid changing a global variable from inside a loop unless that is the intended result. If you only need a per-iteration calculation, keep it local to the loop's purpose and do not rely on its value afterward.

### Try it

Run this as a Bash script or paste it into a Bash shell:

```bash
greeting="Hello"
export CLASS_NAME="Shell practice"

show_greeting() {
    local person="$1"
    printf '%s, %s!\\n' "$greeting" "$person"
}

show_greeting "Taylor"
printf 'Child process sees: %s\\n' "$CLASS_NAME"

for number in 1 2 3; do
    doubled=$((number * 2))
    printf '%s doubled is %s\\n' "$number" "$doubled"
done
printf 'After the loop, number is %s\\n' "$number"
```

### Expected behavior

The function receives `Taylor` as its first argument and prints the greeting. The exported variable is available to child processes. The loop calculates and prints each doubled value. In Bash, `number` remains set to the last iterated value after the loop.

### Common mistakes and cautions

- Writing `name = "Avery"` with spaces: Bash interprets this as a command and its arguments, not an assignment.
- Expanding a variable without quotes when its value may contain spaces or wildcard characters.
- Assuming an ordinary shell variable is automatically inherited by child programs; use `export` when that is intended.
- Expecting a child process to change the parent shell's variables.
- Forgetting `local` inside functions and accidentally overwriting a variable in the surrounding scope.
- Assuming a loop creates a new scope; Bash loop variables can remain set afterward.
- Assuming a variable modified inside a pipeline loop will always be changed in the parent shell; subshell behavior can prevent this.
- Using global variables as hidden inputs to functions. Pass required values as arguments to make dependencies explicit.

### Activities

1. Create a variable containing your preferred display name and print it with `printf`.
2. Pass a filename containing spaces to a function. Print the first argument and explain why quoting matters.
3. Create one ordinary shell variable and one exported variable. Start a child process that prints the exported value; compare what it can see.
4. Write a function with a `local` variable and demonstrate that the local name is not available after the function returns.
5. Run a loop over three values and inspect the loop variable after it ends.
6. Explain why a function that depends on a global variable is harder to reuse and test than one that receives the value as an argument.

### Accessibility practice

Read each assignment as “set variable name to value,” and each expansion as “the current value of variable name.” When tracing a function, state which arguments are passed in and which variables are local to that function call. When tracing a loop, announce the current item on each iteration and identify whether a value persists after the loop.


## Lesson 9: Integrated practice project

### Goal

Create a small project folder, add a text file and a Python script, inspect the files, run the script, and verify the result.

### Requirements

1. Create `terminal-practice/final-project`.
2. Inside it, create `data` and `output` directories.
3. Create `data/message.txt` with one line of text.
4. Create `hello.py` that prints `Terminal skills are ready.`.
5. List the project files and inspect the message file.
6. Run the Python script from the project directory.
7. Record the exit status and explain why it indicates success or failure.
8. Make a copy of the message file, verify the copy, and remove only that copy.

### One possible command sequence

```bash
cd ~/terminal-practice
mkdir -p final-project/data final-project/output
printf 'Practice makes progress.\\n' > final-project/data/message.txt
printf "print('Terminal skills are ready.')\\n" > final-project/hello.py
cd final-project
find . -type f
cat data/message.txt
python3 hello.py
printf 'Exit status: %s\\n' "$?"
cp data/message.txt output/message-copy.txt
ls -l output
rm output/message-copy.txt
ls -l output
```

### Reflection

Explain each command in the sequence. Identify which paths are relative, what the current working directory is during the script run, and which command would be dangerous if its target were mistyped.

## Bash skills checklist

- [ ] I can open a terminal and identify the shell prompt.
- [ ] I can display and explain the current working directory with `pwd`.
- [ ] I can navigate with `cd`, including `~`, `.`, and `..`.
- [ ] I can list files with `ls` and recognize hidden entries.
- [ ] I can create directories and files with `mkdir` and `touch`.
- [ ] I can copy, move, rename, and safely remove practice files.
- [ ] I can quote paths containing spaces.
- [ ] I can use Tab completion and command history.
- [ ] I can inspect and search text with `cat` and `grep`.
- [ ] I understand output redirection and a basic pipeline.
- [ ] I can run a program from its project directory.
- [ ] I can read an error message and inspect an exit status.
- [ ] I can interrupt a foreground process with Ctrl+C.
- [ ] I can find command help and complete the final practice project.
- [ ] I can assign variables, pass arguments or parameters, and explain local, global, and environment-variable scope.
- [ ] I can explain how loop and function variables are created, updated, and retained.

## Further reference

- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [Apple Terminal User Guide](https://support.apple.com/guide/terminal/welcome/mac)
- [Python command-line documentation](https://docs.python.org/3/using/cmdline.html)

## Recommended introductory books

- Shotts, William. *The Linux Command Line: A Complete Introduction*, 3rd edition. No Starch Press, 2026. A practical introduction to shell use, files, processes, text tools, scripting, and the Linux command-line environment. [Publisher page](https://nostarch.com/linux-command-line-3e).

**Suggested use:** this is the primary supplementary text for the Bash track. The book focuses on Linux; macOS users should expect some differences in available commands and utilities. Follow this course's Bash examples and your operating system's manual pages when behavior differs.
