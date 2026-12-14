YAY new subject!

Authorization:
What can you do on the system?
Vs Authentication, Who are you?
Auth is the policy
Access control is the mechanism

##### Modeling Access Control
You basically build a model in your mind of which process has what access to what files.
Its a way of thinking and reasoning when attacking.

##### Implementing Access Control
Access Control List:
File f:
Proccess q: rw
Process p: a
Process g: rwxao
Better for Object Oriented

Capability List:
Process q: f:rw
Process p: f: a
Process g: f: rwxao
You list the processes, not the files.
Better for Subject Oriented


##### Level 1
I can just read the flag.

##### Level 2
I am part of group hacker I can read yay!

##### Level 3
```
hacker@access-control~level3:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you will work with different UNIX permissions on the flag.

The flag file will be owned by you and have 000 permissions.


Before:
-r-------- 1 root root 60 Dec  9 13:30 /flag
After:
---------- 1 hacker root 60 Dec  9 13:30 /flag
hacker@access-control~level3:~$ cat /flag 
cat: /flag: Permission denied
hacker@access-control~level3:~$ chmod +d /flag
chmod: invalid mode: ‘+d’
Try 'chmod --help' for more information.
hacker@access-control~level3:~$ chmod +r /flag
hacker@access-control~level3:~$ /challenge/f
bash: /challenge/f: No such file or directory
hacker@access-control~level3:~$ cat /flag
```

13.12.26 10:39
This should have been a 1 day study. I watched all the vidoes. Basically the same idea in classified system in the military. You may read downwards the ladder but only write upwards. you shall only see what you need to see.
I need to fix my laptop.

##### Level 4
```
hacker@access-control~level4:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you will work understand how the SETUID bit for UNIX permissions works.

What if /bin/cat had the SETUID bit set?


Before:
-rwxr-xr-x 1 root root 43416 Sep  5  2019 /bin/cat
After:
-rwsr-xr-x 1 root root 43416 Sep  5  2019 /bin/cat
hacker@access-control~level4:~$ ls -la /bin/cat
-rwsr-xr-x 1 root root 43416 Sep  5  2019 /bin/cat
hacker@access-control~level4:~$ cat /flag
```
/bin/cat is root.

##### Level 5
```
hacker@access-control~level5:~/Intro_To_Cybersecurity/Access_Control$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you will work understand how the SETUID bit for UNIX permissions works.

What if /bin/cp had the SETUID bit set?

Hint: Look into how cp will deal with different permissions.

Another Hint: check the man page for cp, any options in there that might help?


Before:
-rwxr-xr-x 1 root root 153976 Sep  5  2019 /bin/cp
After:
-rwsr-xr-x 1 root root 153976 Sep  5  2019 /bin/cp
hacker@access-control~level5:~/Intro_To_Cybersecurity/Access_Control$ cp --no-preserve=mode /flag .
hacker@access-control~level5:~/Intro_To_Cybersecurity/Access_Control$ ls -la
total 4
drwxr-xr-x 1 hacker hacker   8 Dec 13 08:50 .
drwxr-xr-x 1 hacker hacker 128 Dec 13 08:44 ..
-rw-r--r-- 1 root   hacker  60 Dec 13 08:50 flag
hacker@access-control~level5:~/Intro_To_Cybersecurity/Access_Control$ cat /flag
cat: /flag: Permission denied
hacker@access-control~level5:~/Intro_To_Cybersecurity/Access_Control$ cat flag
```

##### Level 6
```
hacker@access-control~level6:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you will work with different UNIX permissions on the flag.

The flag file is owned by root and a new group.

Hint: Search for how to join a group with a password.


Before:
-r-------- 1 root root 60 Dec 13 08:51 /flag
After:
----r----- 1 root group_haywnkfa 60 Dec 13 08:51 /flag
The password for group_haywnkfa is: ngdgvxun
hacker@access-control~level6:~$ man group
hacker@access-control~level6:~$ nano /etc/group
hacker@access-control~level6:~$ usermod -a -G group_haywnkfa hacker
hacker@access-control~level6:~$ id
uid=1000(hacker) gid=1000(hacker) groups=1000(hacker)
hacker@access-control~level6:~$ newgrp group_haywnkfa
Password: 
hacker@access-control~level6:~$ id
uid=1000(hacker) gid=1001(group_haywnkfa) groups=1001(group_haywnkfa),1000(hacker)
hacker@access-control~level6:~$ cat /flag
```

##### Level 7
```
hacker@access-control~level7:~$ ls -la /flag
-r-------- 1 root root 60 Dec 13 08:57 /flag
hacker@access-control~level7:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you will work understand how UNIX permissions works with multiple users.

You'll also be given access to various user accounts, use su to switch between them.


Before:
-r-------- 1 root root 60 Dec 13 08:57 /flag
Created user user_httsmcdk with password axpypjwg
After:
-------r-- 1 hacker root 60 Dec 13 08:57 /flag
hacker@access-control~level7:~$ man su
hacker@access-control~level7:~$ su user_httsmcdk -c cat /flag
Password: 
^C
Session terminated, killing shell...^C ...killed.

hacker@access-control~level7:~$ su - user_httsmcdk -c "cat /flag"
Password: 
su: warning: cannot change directory to /home/user_httsmcdk: No such file or directory
```

##### Level 8
```
hacker@access-control~level8:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you will work understand how UNIX permissions works with multiple users.

You'll also be given access to various user accounts, use su to switch between them.


Before:
-r-------- 1 root root 60 Dec 13 09:03 /flag
Created user user_eckhlthz with password ibbfraju
After:
-r-------- 1 user_eckhlthz root 60 Dec 13 09:03 /flag
hacker@access-control~level8:~$ su user_eckhlthz -c "cat /flag"
Password: 
```

##### Level 9
```
hacker@access-control~level9:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you will work understand how UNIX permissions works with multiple users.

You'll also be given access to various user accounts, use su to switch between them.


Before:
-r-------- 1 root root 60 Dec 13 09:35 /flag
Created user user_raodxdaj with password unklbjnf
After:
----r----- 1 root user_raodxdaj 60 Dec 13 09:35 /flag
hacker@access-control~level9:~$ su user_raodxdaj -c "cat /flag"
Password: 
```

##### Level 10
```
hacker@access-control~level10:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you will work understand how UNIX permissions works with multiple users.

You'll also be given access to various user accounts, use su to switch between them.

Hint: How can you tell which user is in what group?


Before:
-r-------- 1 root root 60 Dec 13 09:43 /flag
Created user user_leaaatco with password hobasoga
Created user user_rbbjnagi with password xuaviwkl
Created user user_debmsfus with password hufkpadf
Created user user_ypepwpdf with password nvhbkrfr
Created user user_ryohzyao with password dwmwnakg
Created user user_hhqvaiix with password ktkwdxjk
Created user user_cbddisqp with password prneixya
Created user user_ewjcmdwr with password dgjpmmbg
Created user user_vqgsjibf with password brmmqttu
Created user user_yiapjzei with password ckogcraa
After:
----r----- 1 root group_dgu 60 Dec 13 09:43 /flag
hacker@access-control~level10:~$ getent group group_dgu
group_dgu:x:1001:user_cbddisqp
hacker@access-control~level10:~$ su user_cbddisqp -c "cat /flag"
Password: 
```

##### Level 11
```
hacker@access-control~level11:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you will work understand how UNIX permissions for directories work with multiple users.

You'll be given access to various user accounts, use su to switch between them.


Created user user_hbstghps with password fxnwnfzc
Created user user_ldspvjtv with password mlfkwjfl
A copy of the flag has been placed somewhere in /tmp:
total 36
drwxrwxrwt 1 root   root          4096 Dec 13 09:50 .
drwxr-xr-x 1 root   root          4096 Dec 13 09:50 ..
-rw-r--r-- 1 root   root            55 Feb 23  2026 .crates.toml
-rw-r--r-- 1 root   root           423 Feb 23  2026 .crates2.json
drwxr-xr-x 2 hacker hacker        4096 Dec 13 09:50 .dojo
drwxr-xr-x 2 root   root          4096 Feb 23  2026 bin
drwxr-xr-x 1 root   root          4096 Feb 23  2026 hsperfdata_root
drwx------ 2 mysql  mysql         4096 Feb 23  2026 tmp.hYVUanCOAv
dr-xr-x--x 2 root   user_ldspvjtv 4096 Dec 13 09:50 tmp4c631oha
hacker@access-control~level11:~$ cd /tmp
hacker@access-control~level11:/tmp$ cd hsperfdata_root
hacker@access-control~level11:/tmp/hsperfdata_root$ ls -la
total 40
drwxr-xr-x 1 root root  4096 Feb 23  2026 .
drwxrwxrwt 1 root root  4096 Dec 13 09:50 ..
-rw------- 1 root root 32768 Feb 23  2026 5803
hacker@access-control~level11:/tmp/hsperfdata_root$ ls ..
bin  hsperfdata_root  tmp.hYVUanCOAv  tmp4c631oha
hacker@access-control~level11:/tmp/hsperfdata_root$ cd ..
hacker@access-control~level11:/tmp$ cd tmp4c631oha
hacker@access-control~level11:/tmp/tmp4c631oha$ la -la
bash: la: command not found
hacker@access-control~level11:/tmp/tmp4c631oha$ ls -la
ls: cannot open directory '.': Permission denied
hacker@access-control~level11:/tmp/tmp4c631oha$ su user_ldspvjtv
Password: 
user_ldspvjtv@access-control~level11:/tmp/tmp4c631oha$ ls -la
total 12
dr-xr-x--x 2 root user_ldspvjtv 4096 Dec 13 09:50 .
drwxrwxrwt 1 root root          4096 Dec 13 09:50 ..
-r--r----- 1 root user_hbstghps   60 Dec 13 09:50 tmpp75z6oj9
user_ldspvjtv@access-control~level11:/tmp/tmp4c631oha$ su user_hbstghps
Password: 
user_hbstghps@access-control~level11:/tmp/tmp4c631oha$ ls -la
ls: cannot open directory '.': Permission denied
user_hbstghps@access-control~level11:/tmp/tmp4c631oha$ cat tmpp75z6oj9
```

##### Level 12
```
hacker@access-control~level12:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you will work understand how UNIX permissions for directories work with multiple users.

You'll be given access to various user accounts, use su to switch between them.


Created user user_xausibwc with password trerdefb
Created user user_scgxudwr with password ahwcvspo
Created user user_pzygualv with password mmqcwqof
A copy of the flag has been placed somewhere in /tmp:
total 36
drwxrwxrwt 1 root   root          4096 Dec 13 09:59 .
drwxr-xr-x 1 root   root          4096 Dec 13 09:59 ..
-rw-r--r-- 1 root   root            55 Feb 23  2026 .crates.toml
-rw-r--r-- 1 root   root           423 Feb 23  2026 .crates2.json
drwxr-xr-x 2 hacker hacker        4096 Dec 13 09:59 .dojo
drwxr-xr-x 2 root   root          4096 Feb 23  2026 bin
drwxr-xr-x 1 root   root          4096 Feb 23  2026 hsperfdata_root
drwx------ 2 mysql  mysql         4096 Feb 23  2026 tmp.hYVUanCOAv
dr-xr-x--x 3 root   user_xausibwc 4096 Dec 13 09:59 tmpq_q6d7oy
hacker@access-control~level12:~$ su user_xausibwc -c "cd /tmp/tmpq_q6d7oy"
Password: 
hacker@access-control~level12:~$ ls
Assembly_Assortment    Downloads               Numbers_As_Strings      Templates            ex-challenge.s        leap
Building_a_Web_Server  Endian_Escapades        Output_and_Input        The_Stack            exitcode-challenge.s  lol
Computer_Memory        Intro_To_Cybersecurity  Pictures                The_Stack_Revisited  flag.txt              public_html
Control_Flow           MBR                     Program_Misuse          Videos               index.html            rax-challenge.s
Dealing_With_Data      MBR.o                   Public                  capture.pcap         index.html.1          syscall-challenge.s
Desktop                MBR.s                   Software_Introspection  ex-challenge         index.html.2          wget-log
Documents              Music                   Talking_Web             ex-challenge.o       index.html.3
hacker@access-control~level12:~$ su user_xausibwc -c "cd /tmp/tmpq_q6d7oy"
Password: 
hacker@access-control~level12:~$ id
uid=1000(hacker) gid=1000(hacker) groups=1000(hacker)
hacker@access-control~level12:~$ su user_xausibwc
Password: 
user_xausibwc@access-control~level12:/home/hacker$ cd /tmp/tmpq_q6d7oy
user_xausibwc@access-control~level12:/tmp/tmpq_q6d7oy$ ls
tmpelbbuzu1
user_xausibwc@access-control~level12:/tmp/tmpq_q6d7oy$ ls -la
total 12
dr-xr-x--x 3 root user_xausibwc 4096 Dec 13 09:59 .
drwxrwxrwt 1 root root          4096 Dec 13 09:59 ..
dr-xr-x--x 2 root user_scgxudwr 4096 Dec 13 09:59 tmpelbbuzu1
user_xausibwc@access-control~level12:/tmp/tmpq_q6d7oy$ su user_scgxudwr -c "cd /tmp/tmpq_q6d7oy/user_scgxudwr"
Password: 
bash: line 0: cd: /tmp/tmpq_q6d7oy/user_scgxudwr: No such file or directory
user_xausibwc@access-control~level12:/tmp/tmpq_q6d7oy$ su user_scgxudwr
Password: 
user_scgxudwr@access-control~level12:/tmp/tmpq_q6d7oy$ ls -la
ls: cannot open directory '.': Permission denied
user_scgxudwr@access-control~level12:/tmp/tmpq_q6d7oy$ cd tmpelbbuzu1/
user_scgxudwr@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ ls -la
total 12
dr-xr-x--x 2 root user_scgxudwr 4096 Dec 13 09:59 .
dr-xr-x--x 3 root user_xausibwc 4096 Dec 13 09:59 ..
-r--r----- 1 root user_pzygualv   60 Dec 13 09:59 tmpfz6t8ujl
user_scgxudwr@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ pwd
/tmp/tmpq_q6d7oy/tmpelbbuzu1
user_scgxudwr@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ su user_pzygualv -c "cd /tmp/tmpq_q6d7oy/tmpelbbuzu1/tmpfz6t8ujl/"
Password: 
bash: line 0: cd: /tmp/tmpq_q6d7oy/tmpelbbuzu1/tmpfz6t8ujl/: Not a directory
user_scgxudwr@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ cd tmpfz6t8ujl
bash: cd: tmpfz6t8ujl: Not a directory
user_scgxudwr@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ cd tmpfz6t8ujl/
bash: cd: tmpfz6t8ujl/: Not a directory
user_scgxudwr@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ ls -la
total 12
dr-xr-x--x 2 root user_scgxudwr 4096 Dec 13 09:59 .
dr-xr-x--x 3 root user_xausibwc 4096 Dec 13 09:59 ..
-r--r----- 1 root user_pzygualv   60 Dec 13 09:59 tmpfz6t8ujl
user_scgxudwr@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ su user_pzygualv
Password: 
user_pzygualv@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ cd tmpfz6t8ujl/
bash: cd: tmpfz6t8ujl/: Not a directory
user_pzygualv@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ ls -la
ls: cannot open directory '.': Permission denied
user_pzygualv@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ cd tmpfz6t8ujl
bash: cd: tmpfz6t8ujl: Not a directory
user_pzygualv@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ id
uid=1003(user_pzygualv) gid=1003(user_pzygualv) groups=1003(user_pzygualv)
user_pzygualv@access-control~level12:/tmp/tmpq_q6d7oy/tmpelbbuzu1$ cat tmpfz6t8ujl
```

##### Level 13
```
hacker@access-control~level13:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you'll be answering questions about the standard Bell–LaPadula model of Mandatory Access Control.

Answer the question about the model to get the flag.


In this challenge, your goal is to answer 1 questions correctly in 120 seconds about the following Mandatory Access Control (MAC) system:
4 Levels (first is highest aka more sensitive):
TS
S
C
UC
Q 1. Can a Subject with level S write an Object with level S?
yes
Correct!
Congratulations, you solved this challenge!
Here's your flag:
```

##### Level 14
```
hacker@access-control~level14:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you'll be answering questions about the standard Bell–LaPadula model of Mandatory Access Control.

Answer the questions about the model to get the flag.


In this challenge, your goal is to answer 5 questions correctly in 120 seconds about the following Mandatory Access Control (MAC) system:
4 Levels (first is highest aka more sensitive):
TS
S
C
UC
Q 1. Can a Subject with level TS read an Object with level TS?
yes
Correct!
Q 2. Can a Subject with level TS write an Object with level C?
no
Correct!
Q 3. Can a Subject with level UC read an Object with level UC?
yes
Correct!
Q 4. Can a Subject with level UC read an Object with level S?
no
Correct!
Q 5. Can a Subject with level UC read an Object with level UC?
yes
Correct!
Congratulations, you solved this challenge!
Here's your flag
```

##### Level 15
```
hacker@access-control~level15:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you'll be answering questions about the category-based Bell–LaPadula model of Mandatory Access Control.

Answer the question about the model to get the flag.


In this challenge, your goal is to answer 1 questions correctly in 120 seconds about the following Mandatory Access Control (MAC) system:
4 Levels (first is highest aka more sensitive):
TS
S
C
UC
4 Categories:
ACE
NATO
NUC
UFO
Q 1. Can a Subject with level UC and categories {NUC} read an Object with level UC and categories {NUC, UFO}?
no
Correct!
Congratulations, you solved this challenge!
Here's your flag:
```

##### Level 16
```
hacker@access-control~level16:~$ /challenge/run 
===== Welcome to Access Control! =====
In this series of challenges, you will be working with various access control systems.
Break the system to get the flag.


In this challenge you'll be answering questions about the category-based Bell–LaPadula model of Mandatory Access Control.

Answer the questions about the model to get the flag.


In this challenge, your goal is to answer 5 questions correctly in 120 seconds about the following Mandatory Access Control (MAC) system:
4 Levels (first is highest aka more sensitive):
TS
S
C
UC
4 Categories:
NUC
UFO
ACE
NATO
Q 1. Can a Subject with level UC and categories {UFO} read an Object with level UC and categories {NUC, ACE}?
no
Correct!
Q 2. Can a Subject with level S and categories {} write an Object with level TS and categories {UFO}?
yes
Correct!
Q 3. Can a Subject with level C and categories {UFO, NATO} write an Object with level UC and categories {UFO, ACE, NATO}?
no
Correct!
Q 4. Can a Subject with level S and categories {NUC, UFO, NATO} write an Object with level TS and categories {UFO, ACE}?
no
Correct!
Q 5. Can a Subject with level TS and categories {ACE, NATO} read an Object with level TS and categories {NUC, NATO}?
no
Correct!
Congratulations, you solved this challenge!
Here's your flag:
```

I will have to automate this shit.

13.12.26 15:59
Lets automate this level!

16:32
Finished. It became redundant.
I should redo script of level 19 by myself. I overused LLM and there are skills to learn there.
Meh.

14.12.26 11:44
```
from pwn import *

  

io = process("/challenge/run")

  

def rank_of(s: str) -> int:

    return RANK.get(s, len(RANK))

  

def parse_cats(raw: str) -> set:

    return {item.strip() for item in raw.split(",") if item.strip()}

  

io.recvuntil(b"In this challenge, your goal is to answer ")

levels = int(io.recvuntil(b" ", drop=True).decode().strip())

io.recvuntil(b"40 Levels (first is highest aka more sensitive):")

lines = io.recvuntil(b"5 Categories:", drop=True).decode().strip()

order = []

order = lines.split("\n")

order.reverse()

RANK = {label: i for i, label in enumerate(order)}

for level in range(levels):

    io.recvuntil(b"Can a Subject with level ")

    current_level = io.recvuntil(b" ", drop=True).decode().strip()

    io.recvuntil(b"and categories {")

    current_category = parse_cats(io.recvuntil(b"}", drop=True).decode())

    io.recvuntil(b" ")

    operation = io.recvuntil(b" ", drop=True).decode().strip()

    io.recvuntil(b"an Object with level ")

    target_level = io.recvuntil(b" ", drop=True).decode().strip()

    io.recvuntil(b"and categories {")

    target_category = parse_cats(io.recvuntil(b"}", drop=True).decode())

    io.recvuntil(b"?\n")

  

    if operation == "read":

        allowed = rank_of(current_level) >= rank_of(target_level) and target_category <= current_category

    else:

        allowed = rank_of(current_level) <= rank_of(target_level) and current_category <= target_category

  

    io.sendline(b"yes" if allowed else b"no")

  

io.interactive()
```
