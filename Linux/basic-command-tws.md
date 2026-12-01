#### date
- Displays the current system date and time.

#### cal (Calendar)
- Displays the calendar of a specific month or year.

#### echo
- Displays the given text or message on the terminal.

#### man (Manual)
- Displays the user manual of a Linux command.

#### history
- Displays the list of previously executed commands.

#### pwd (Print Working Directory)
- Displays the full path of the current working directory.

#### ls (Lists)
- Lists all files and directories in the current directory.

#### whoami
- Displays the username of the currently logged-in user.

#### cd (Change Directory)
- Changes the current working directory.

#### cat (Concatenate)
- Displays the contents of a file on the terminal.

#### zcat (Compressed File Concatenate)
- zcat command is used to display the contents of a compressed .gz file without extracting it.

#### cp (Copy)
- Copies files and directories from one location to another.

#### mv (Move) 
- Moves or renames files and directories.

#### clear
- Clears all previous output from the terminal screen.

#### mkdir (Make Directory)
- Creates a new directory.

#### touch
- Creates a new empty file or updates its timestamp.

#### rmdir (Remove Directory)
- Removes an empty directory.

#### rm (Remove)
- Deletes files and directories.

#### rm -rf folder_name
- Isse folder_name aur uske andar ka saara content (files, subfolders) delete ho jayega.
- **rm** = remove (delete karna)
- **-r** = recursive, yani folder ke andar ke folders aur files ko bhi delete karna
- **-f** = force, yani bina confirmation maange delete karna
- **rm file.txt** - Only one file delete
- **rm -r folder** - Folder aur uska content delete
- **rm -rf folder** - Folder aur content forcefully delete
- **rm -rf*** - Current directory ke sabhi matching items delete
- **rm -rf /** - Root system ko delete karne ki dangerous koshish

#### Note: - means the command has no commonly accepted official full form; it is simply a command name

**Important ls options**
- ls -l – Shows detailed file information.
- ls -a – Shows all files, including hidden files.
- ls -lh – Shows file sizes in human-readable format.
- ls -R – Lists files recursively.

***Important cd options**
- cd .. – Moves one directory up.
- cd ~ – Moves to the home directory.
- cd / – Moves to the root directory.
- cd - – Returns to the previous directory.

#### head 
- Displays the first 10 lines by default.

#### tail
- Displays the last 10 lines by default.

#### head -n 5 notes.txt
- Displays the first 5 lines.

#### tail -n 5 notes.txt
- Displays the last 5 lines.

#### tail -f(follow) notes.txt
- Displays the last lines of a file and continuously monitors new content added to it in real time.
- Mainly used to monitor live log files.

**Note: Since the file has exactly 10 lines, normal head and tail will both display all 10 lines.**

#### cp (Copy)
- cp **source destination** 
- Ex- cp notes.txt backup.txt
- Copies files or directories from one location to another.

#### mv (Move)
- Moves or renames files and directories.
- Ex- mv notes.txt /tmp/

#### wc (Word Count)
- Counts lines, words and characters in a file.
- It can be use in multiple files. 
- Ex- wc notes.txt
- 20  60 271 notes.txt
- **20** - no of lines
- **60** - no of words
- **271** - no of bytes
