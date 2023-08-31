**Commands**

![c-and-a](https://user-images.githubusercontent.com/110864428/194197105-d5267eca-1c48-45d5-93f1-fd9fe4fc2c4d.png)

RatOS uses a command and argument system. This allows the commands to be versatile. Instead of using a bunch of wordy commands like "makefile" or "renamefile", you can use "file" and then the desired argument. It standardizes the experience, so you don't have to guess what kind of command to use (using makefile VS filemake, for instance).

***
_RatOS_ has the following commands currently implemented:

 * clear- clears screen
 * file- file is for creating and erasing files and folders. It has the following arguments:

   * touch- creates text file
   * mkdir- creates folder
   * rm- erases named file
   * rmdir- erases folder
   * write- writes to specified file
   * cat- reads specified file
 * help- displays Help info
 * reboot- restarts PC. Due to the nature of RatOS, doing this will reset the whole OS (deleting files and folders)
 * shutdown- shuts PC down. Just like reboot, it will cause the system to reset all files.
 * info- displays system information 
   * user
   * mem - currently incorrect.
   * screen
   * host
   * ver
 * time- displays time in 12 Hour Format, and date is displayed as "mm-dd-yyyy".