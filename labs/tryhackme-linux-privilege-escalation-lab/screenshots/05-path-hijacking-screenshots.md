**01.** Find binaries with SUID on with `find / -perm -u=s -type f 2>/dev/null`

<img width="1920" height="922" alt="find perm us" src="https://github.com/user-attachments/assets/2ad87fce-d655-4f59-a73b-846a181c8f5b" />

**02.** `thm.py` script appears.

<img width="1920" height="922" alt="thm py" src="https://github.com/user-attachments/assets/825af9a5-0fa7-4d39-b93f-6873be02b9c8" />

**03.** Full path missing in `thm`

<img width="1920" height="922" alt="thm missing full path" src="https://github.com/user-attachments/assets/912932f7-b2be-431e-b310-067774412b30" />

**04.** Exporting `/tpm` to main PATH, to spoof the real code and perpend our own script.

<img width="1920" height="922" alt="exporting to main path" src="https://github.com/user-attachments/assets/b6db29b4-a081-47b9-aac0-3a12bf693f50" />

**05.** `/bin/bash` to `thm` 

<img width="1920" height="922" alt="bin bash to thm" src="https://github.com/user-attachments/assets/d34d4384-8b7e-4e0f-b1a9-fe861b45b828" />

**06.** Give all the permissions with `chmod 777 thm`

<img width="1920" height="922" alt="giving permissions (1)" src="https://github.com/user-attachments/assets/ee4de077-eae9-42ff-be68-16bf894eca3c" />

**07.** Execute the binary and get root!

<img width="1920" height="922" alt="executing binary and getting root" src="https://github.com/user-attachments/assets/4243191d-ec34-4507-b077-e6488a081a0c" />
