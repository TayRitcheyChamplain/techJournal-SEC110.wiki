For the bash scripting on Kali Linux assignment, I had many issues. 

I had to have Patnode walk me through one of them, which involved bash not properly recognizing that my files were where they were. 
This was resolved by specifically running

*sudo bash (dot-sh file)*

I also had some issues related to my other three scripts being originated from a Windows machine for convenience.
Bash kept popping up an error format having to do with "\r".
It turns out that Unix and Windows newline formatting is different, so I had to use the *dos2unix* command to solve this for the 3 scripts I created on the windows machine.

(TO BE ADDED TO)