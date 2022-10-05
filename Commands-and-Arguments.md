**Commands**

***
_RatOS_ has the following commands currently implemented:

 * help- displays Help info
 * clear- clears screen
 * time- displays time in 24 Hour Format
 * sysinfo- displays system information 
   * user
   * mem
   * screen
   * host
   * ver
 * file- file is for creating and erasing files and folders. It has the following arguments:

   * create- creates file
   * createdir- creates folder
   * erase- erases file
   * erasedir- erases folder
   * writestr- writes to specified file
   * readstr- reads specified file
 * shutdown- shuts PC down 
 * restart- restarts PC

The only command that has arguments as of now is the file command. Sysinfo is the next candidate for arguments, as it would be useful to view only certain values (like user and usedmem)