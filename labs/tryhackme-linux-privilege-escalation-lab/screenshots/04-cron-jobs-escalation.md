`cat /etc/crontab` to discover the background tasks.

<img width="1475" height="815" alt="cat etc crontab" src="https://github.com/user-attachments/assets/9002b6f6-91a6-4e19-b836-f2195a570512" />




`nano /home/karen/backup.sh` to see the content of the task/script.


<img width="1822" height="235" alt="nano home karen backupsh" src="https://github.com/user-attachments/assets/3e29b384-9568-4c93-a4a2-00b7a6db09e8" />



Replace the content of it to:


<img width="1832" height="752" alt="code modified in nano home karen backupsh" src="https://github.com/user-attachments/assets/9ad49817-357f-4e8e-a569-a631297472cc" />



Give execution permission to the modified script.


<img width="865" height="255" alt="giving execution permissions to backupsh" src="https://github.com/user-attachments/assets/7093bdbf-d727-421a-b48b-2aa4c8fdc50f" />



While, start using `netcat` to start listening to the next incoming connection.

<img width="1855" height="727" alt="nc lvnp 4444" src="https://github.com/user-attachments/assets/1c7f966d-e766-4e34-b737-73080bc93050" />



Execute the modified code!


<img width="338" height="187" alt="executing backupsh" src="https://github.com/user-attachments/assets/34a44ec5-c474-464e-aa3f-bf72653870df" />



Return to your local machine and notice that connection, now you are root.


<img width="1858" height="460" alt="root obtained" src="https://github.com/user-attachments/assets/737f0205-b987-49c4-a4fe-6452d3a0d73e" />


