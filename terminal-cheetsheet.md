# BASIC COMMANDS & NOTES FOR TERMINAL

**_Beginner_**

- `cd /path/to/folder` - Changes to the mentioned directory/folder

  **Example:**

  ```bash
  cd ~/Desktop/projectFolder  # Changes to project folder in Desktop
  # "~/" is a shortcut for the home directory (/Users/yourname)
  ```

- Note: When terminal is opened, macOS starts in the home directory by default (`/Users/yourname`).

- `mkdir folder_location/folder_name` or `mkdir /path/to/location/folder_name` - Creates a folder in the specified directory

  **Example:**

  ```bash
  mkdir /Users/abinshray/Desktop/MyFolder  # Creates an empty folder in Desktop
  ```

- `open` - Command-line utility to open files, folders, or applications from terminal, just like double-clicking in the GUI.

  **Example:**

  ```bash
  open file.txt                         # Opens the file in the default app
  open https://www.google.com           # Opens the URL in the default browser
  open .                                # Opens the current directory
  open ~/Desktop                        # Opens Desktop
  open -a "Safari"                      # Opens Safari
  open -a "Preview" IMG_8382.jpeg       # Opens the image using Preview
  open -a "Visual Studio Code" myfile.txt # Opens myfile.txt in Visual Studio Code
  ```

- `ls` - Used to list files or directories in the current folder (or a given path).

  **Example:**

  ```bash
  ls # lists all the files in a directory

  ls -a # lists all the files including the hidden files

  ls -l # lists all files in long listing format

  ls -ls # list all the files including the hidden files in long listing format

  ls -R # list all the directories and the subdirectories

  ls -lt # sort listing format by most recently modified
  ```

- `cp [options] source destination` - Copies from source to destination. Source is preserved.

  **Example:**

  ```bash
  cp file.txt backup.txt # Copies file.txt to backup.txt in the same folder

  cp file.txt ~/Desktop/Deskbackup.txt # Copies file.txt to ~/Desktop/Deskbackup.txt

  cp -R ~/Desktop/myFolder ~/Documents/backupFolder # -R recursively copies the folder and its contents (required for folders)

  cp -riv ~/Desktop/myFolder ~/Documents/backupFolder
  # -i (interactive) asks for permission before overwriting if identical file names exist
  # -v (verbose) shows exactly what is happening line by line
  ```

- `mv [options] source destination` - Moves data from source to destination. Source is abandoned.

  **Example:**

  ```bash
  mv -rv ~/Desktop/Photos ~/Documents/gallery # Moves photos recursively from Desktop to gallery in Documents. -v shows the transfer details

  mv -iv ~/Desktop/JAVA/bankingFramework.java ~/Documents/Projects # Moves bankingFramework.java to ~/Documents/Projects and asks for permission first
  ```

- `rm` - remove is used to delete files and directories. Once files are removed, they don't go to Trash but are deleted permanently unless recovered using special tools.

  **Example:**

  ```bash
  rm file.txt # Deletes file without confirmation unless file is write protected.

  rm -i file.txt # Asks for confirmation before deletion (-i = interactive)

  rm -r foldername # Deletes folder recursively

  rm -f file.txt # Deletes the file even if it is write protected

  rm -rv foldername # Deletes folder recursively and shows update line by line (-v = verbose)

  rm -rf foldername # Deletes folder recursively without asking for confirmation for anything

  rm -d emptyFolder # Removes empty folder

  rm -rf * # Deletes everything in the current directory and subdirectories.
  ```

- `clear` - Clears the terminal

- `man <command>` - Shows manual command for mentioned commands

**Example:**

```bash
man ls # Shows the documentation about ls
#Press q to quit
```

- `pwd` - Prints the absolute path of the current directory.

  **Example:**

  ```bash
  abinashray@Abinashs-MacBook-Pro ~ % pwd

  /Users/abinashray # Printed the home path
  ```

 **_Intermidiate_**

- `touch` - Used to create empty files as placeholders. If the file already exists it updates the timestamp on it. 

**Example:**

```bash

touch filename.txt # Creates an empty file.

touch filename.txt # If filename.txt already exists it timestamp is updated based on the current time

touch file1.txt file2.txt file3.txt # Creates multiple files at once

touch -t 202509012359.59 report.txt # set timestamp of report.txt to 01 Sept 2025 23:59:59.
```

- `nano` - Beginner-friendly text editor available on the terminal with a instrucion listed interface.

**Example:**

```bash

nano filename.txt # Opens the file for editing. If it dosen't exist creates it and then openes it for editing.

# ctrl + o  to save changes
# ctrl + x  to exit
```

- `vim` - It is an advanced text editor that exists on Unix/Linux system. It is deeply integrated with server work, DevOps, Linux config, and advanced workflows. Learning vim means you can thrive on any system -- even a remote system witout GUI.

```bash
vim practice.txt # Creates if the file dosen't and only opens it for editing if it does.

# Pressing i puts it in  -- INSERT -- mode. Used for adding text.

# Pressing Esc reverts back to normal mode (Default) 

# Pressing : puts it in command mode. Used for saving (w) and qutting (q) 
```

- ` cat` - Printing entire file contents to the terminal. Used for small files.
- `less` - Opens file in a pager(scrollable viewer). Suitable for large files.
- `head` - Shows first 10 lines by default on the terminal.
- `tail` - Shows the last 10 lines by default.

**Example:**

```bash
cat smallFile.txt # Outputs the contents of smallFile.txt.

less bigFile.txt #  Displays the data inside bigFile.txt in a scrollable format.

head -n 20 file.txt # Shows the first 20 lines of file.txt.

tail -n 20 file.txt # Last 20 lines.
```
- `grep` - Filters output based on a certain conditions inside a file.

**Example:**

```bash
grep "pattern" file.txt # Prints lines from file.txt that contain pattern.

grep -v "pattern" file.txt # Prints all the lines that do not contain pattern.

grep -w "cat" file.txt # prints lines that contain cat as standalone words.

grep -i "hello" file.txt # (-i) case insensitive. Matches HELLO, Hello, HelLO, and etc.

grep -n "error" file.txt # (-n) line numbers. Displays line numbers where error appears.

grep -c "random" file.txt # (-c) counts . Shows how many lines contain random.

grep -l "main()" *.txt # (-l) file names only. Lists all .txt files that contain at least one match with main() in the current directory.

grep "^apple" file.txt. # ^ finds lines starting with apple.

grep "apple$" file.txt. # $ finds the lines ending with apple.

grep -r "TODO" . # (-r) recursive search. Finds TODO in all files in the current directory.

grep -E "cat|dog" animals.txt # Prints any line from animal.txt containg cat or dog
```
- `find` - A command-line utility used to search for files and directories by path and conditions (name, type, size, permissions, etc.). It can crawl the entire filesystem if started at /, but accessing protected directories requires elevated permissions (e.g., sudo). 
find [path] [options] [expression] - basic syntax
path → where to start searching (e.g., /, . for current dir).
options/expression → what to look for (name, type, size, etc.).

**Example:**

```bash
find . -name "file.txt" # Search for file.txt in the current directory (.).

find . -iname "file.txt" # Case sensitive search for the expression "..".

find . -name "*.txt" # lists all files under the extension of .txt.

find . -type d -iname "backup" # (-type d) restricts the search to folders. Lists all folders in the current directory based on the expression.

find . -name "*.java" -exec rm -vi {} \; # Searches the current directory and subfolders for all the files under .java extension and delets them. 
#{find .} - Searches the current directory.
#{-name "*.java"} - Matches all .java files.
#{-exec} - An action used with find to run a command on each file found by it. E.g rm, ls, mv.
#{rm -vi} - remove, (-v), (-i).
#{{}} - Placeholder for each found file.
#{/;} - Ends -exec clause.
```
- `mdfind` - Command-line interface to Spotlight Search. It queries spotlight metadata index. It is faster than " find ". It searches file names, contents, and metadata atributes(like author, app bundle ID, Keywords, etc).

**Example:**

```bash
mdfind "Safari" # Searches the entire system index (spotlight index) for anything matching Safari. It return paths of files, folders, or apps whose metadata or content contains the string Safari.

mdfind -name "Safari" # Search is restricted to names.

mdfind "notes" -onlyin ~/Documents # -onlyin directory restricts the search to the directory.

#--- metadata quries ---

mdfind "kMDItemKind == 'PDF'" # Finds all pdfs in the mac.

mdfind "kMDItemAuthors == 'Abinash Ray' " # Finds files authored by me.

mdfind "kMDItemFSName == 'resume.pdf' " # Matches exact filename.
```

- Note: ` mdfind ` is better than ` find ` since it has access to spotlight's prebuilt index. It can easily manage bundles, caches, preferences if indexed, But if spotlight indexing is disabled for a folder like hidden files or some system files then it doesn't list them.  `find` is better for precise queries based on permissions, exact path, etc.

