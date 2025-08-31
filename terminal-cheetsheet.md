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
