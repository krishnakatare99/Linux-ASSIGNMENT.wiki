Q. No. 1 mkdir Create a directory named linux_lab in your current location.

Command used - mkdir linux_lab

<img width="471" height="144" alt="Q No 1" src="https://github.com/user-attachments/assets/24f0c507-eab8-4c99-a1b7-987f8829d55d" />


Q. No. 2 mkdir
Inside linux_lab, create three directories: project, backup, logs.

Command used -  mkdir project backup logs

<img width="444" height="113" alt="Q No 2" src="https://github.com/user-attachments/assets/c8e52a5d-f60b-4314-8c64-16a1efdfb67f" />


Q. No. 3 mkdir
Inside project, create the following directories: database, scripts, config.

Command used -  mkdir project/database scripts config

<img width="469" height="129" alt="Q No 3" src="https://github.com/user-attachments/assets/de6c1e93-8d0e-4dfa-b242-0cf762d58777" />

Q. No. 4 ls
Display the contents of your current directory using ls.

Command used -  ls

<img width="283" height="87" alt="Q No 4" src="https://github.com/user-attachments/assets/949e2787-7d13-4141-95dc-e0757b0d21e4" />



Q. No. 5 ls
Display the contents of linux_lab in long listing format.

Command used -   ls -l linux_lab/

<img width="436" height="86" alt="Q No 5" src="https://github.com/user-attachments/assets/d6eba2a1-a498-423c-b2bb-b5c968c52c57" />




Q. No. 6 ls
Display all files and directories, including hidden files, inside linux_lab

Command used - ls -la

<img width="466" height="130" alt="Q No 6" src="https://github.com/user-attachments/assets/25e9b0f2-924f-4888-9460-51960c012397" />




Q. No. 7 ls
Display the contents of linux_lab in long listing format including hidden files.

Command used - ls - la

<img width="459" height="164" alt="Q No 7" src="https://github.com/user-attachments/assets/ff706bbb-e7f9-46c1-bcd0-e85a20891fff" />




Q. No. 8 cp
Assume a file named test.txt exists in your current directory. Copy it into the backup directory.

Command used - a touch test.txt

<img width="436" height="148" alt="Q No 8a" src="https://github.com/user-attachments/assets/0f807562-3680-4d5c-bd7f-b27103ca4eaa" />

Command used -b cp test.txt backup/

<img width="432" height="132" alt="Q No 8b" src="https://github.com/user-attachments/assets/44256787-4411-4804-ba34-9781ff280029" />

              
Q. No. 9 cp
Copy test.txt from the backup directory into the project directory.

Command used - cp test.txt project/

<img width="431" height="146" alt="Q No 9" src="https://github.com/user-attachments/assets/4161f96f-ac28-4db6-b04a-c286b742c08e" />



Q. No. 10  cp
Copy the entire project directory, including all its contents, and create a new directory named project_backup

Command used - Under linux_lab - mkdir project_backup 
               Go to linux_lab - mv project project_backup/

<img width="490" height="274" alt="Q No 10" src="https://github.com/user-attachments/assets/f857b4c4-ba7b-4f26-9686-e65292a1fda5" />


Q. No. 11  mv
Move test.txt from the project directory into the logs directory

Command used - mv test.txt logs/

<img width="438" height="100" alt="Q No 11" src="https://github.com/user-attachments/assets/062c6233-fe5c-4958-8497-5d46168dec1a" />


Q. No. 12  mv
Rename project_backup to project_archive.

Command used -mv project_backup  project_archive



Q. No. 13 mv
Move the project_archive directory inside the backup directory

Command used 


Q. No. 14  rm
Delete a file named old.txt from the logs directory.

Command used - Under logs create - touch old.txt then go to logs - rm old.txt

<img width="426" height="112" alt="Q No 14" src="https://github.com/user-attachments/assets/5579ce2a-4ddc-42ac-8f31-375fe004ef12" />


Q. No. 15  rm
Delete an empty directory named temp

Command used - rmdir temp

<img width="470" height="312" alt="Q No 15" src="https://github.com/user-attachments/assets/b57af881-9a83-401b-9d53-35f5bdceaba9" />


Q. No. 16  rm
The directory old_project contains files and subdirectories. Write the command to remove the entire directory and its
contents

Command used -


Q. No. 17 ps
Display the processes associated with your current terminal/session

Command used - ps

<img width="304" height="87" alt="Q No 17" src="https://github.com/user-attachments/assets/fb4e9e15-1546-4489-8ad2-9fd96a929e70" />



Q. No. 18 ps
Display all running processes on the Linux system, including processes belonging to other users.

Command used - ps -ef

<img width="983" height="719" alt="Q No 18" src="https://github.com/user-attachments/assets/8bf7948b-4955-484b-bad5-fa77fdee03b2" />



Q. No. 19 top
Run the top command and identify any one running process. Record: PID, CPU utilization, and memory utilization.

Command used - top

<img width="783" height="515" alt="Q No 19" src="https://github.com/user-attachments/assets/532ea7a4-a218-4b02-b09e-234bbbc34fa6" />


Q. No. 20 top + ps
Use top and ps to identify one running process and answer: a. PID b. User c. CPU% d. Memory%.

Command used - top + ps

a. PID - 2013     b. User - root  

c.CPU% - 1.0       d. Memory%. - 0.8

<img width="679" height="70" alt="Q No 20" src="https://github.com/user-attachments/assets/aa51d78b-ef84-4d4c-b4e5-bc9b31af5113" />



