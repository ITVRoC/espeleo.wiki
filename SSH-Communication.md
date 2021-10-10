### Communication with espeleo's embedded computer

- Dependencies
```
sudo apt install ssh openssh-server openssh-client
```
1. Delete files in folder /home/.ssh to clean all older ssh conections

2. Create first connection (yes)
```
ssh espeleo@192.168.1.3
```
3. Close the connection
```
exit
```
4. Generate the key on computer that will communicate with the robot
```
ssh-keygen
```
5. Copy the key to espeleo robot
```
ssh-copy-id espeleo@192.168.1.3
```

### To connect with the robot use the command below, change the name and IP when it is necessary
```
ssh espeleo@192.168.1.3
```