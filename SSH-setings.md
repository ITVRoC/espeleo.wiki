### Setting ssh

- First delete files in folder /home/.ssh to clean all older ssh

- Create first connection (yes)
```
ssh espeleorobo@192.168.1.3
```
- Close the connection
```
exit
```
- Generate the key on rugged
```
ssh-keygen
```
- Copy the key to espeleorobo
```
ssh-copy-id espeleorobo@192.168.1.3
```
