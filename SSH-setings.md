### Setting ssh

- Dependecies
```
sudo apt install ssh openssh-server openssh-client
```
- First delete files in folder /home/.ssh to clean all older ssh

- Create first connection (yes)
```
ssh espeleo@192.168.1.3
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
ssh-copy-id espeleo@192.168.1.3
```
