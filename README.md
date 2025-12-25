# devops_mini--project-

suvarna_kotha@suvarnakotha:~$ mkdir devops_project
suvarna_kotha@suvarnakotha:~$ cd devops_project
suvarna_kotha@suvarnakotha:~/devops_project$ echo "student data" > student.txt
suvarna_kotha@suvarnakotha:~/devops_project$ echo "marks data" > marks.txt
suvarna_kotha@suvarnakotha:~/devops_project$ echo "marks data" > marks.txt
suvarna_kotha@suvarnakotha:~/devops_project$ nano backup.sh
suvarna_kotha@suvarnakotha:~/devops_project$ chmod +x backup.sh
suvarna_kotha@suvarnakotha:~/devops_project$ ./backup.sh
suvarna_kotha@suvarnakotha:~/devops_project$ ls backup
log.txt  marks.txt  student.txt
suvarna_kotha@suvarnakotha:~/devops_project$ cat backup/log.txt
Files backed up at Thu Dec 25 18:16:00 CET 2025
suvarna_kotha@suvarnakotha:~/devops_project$ scp -p backup/*.txt suvarna_kotha@127.0.0.1:/home/suvarna_kotha/
The authenticity of host '127.0.0.1 (127.0.0.1)' can't be established.
ED25519 key fingerprint is SHA256:cME4UjXFJyxHlpS2aKFCIMhgZ6NxVQWnM4SEy9xMZe4.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:1: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '127.0.0.1' (ED25519) to the list of known hosts.
suvarna_kotha@127.0.0.1's password:
log.txt                   100%   48    24.3KB/s   00:00
marks.txt                 100%   11     6.4KB/s   00:00
student.txt               100%   13     7.3KB/s   00:00
