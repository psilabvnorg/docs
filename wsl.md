```bash
sudo apt install openssh-server
```

```bash
sudo nano /etc/ssh/sshd_config
```

### Change Port 22 to port 2000 edit file
```
Include /etc/ssh/sshd_config.d/*.conf

Port 2000
AddressFamily any
ListenAddress 0.0.0.0
ListenAddress ::
```
### Enable ssh on WSL startup
```bash
sudo systemctl enable ssh
```
```bash
sudo nano /etc/wsl.conf
```
#### Add the following lines to the end of the file
```bash
[boot]
systemd=True
```
####  Restart WSL
```bash
wsl --shutdown
```
Then check the SSH status
```bash
sudo systemctl enable ssh
sudo systemctl status ssh
```

### Allow OpenSSH through firewall:
```bash
sudo mkdir -p /etc/systemd/system/ssh.socket.d
sudo nano -p /etc/systemd/system/ssh.socket.d/listen.conf
```
#### Add the following lines to the end of the file
```
[Socket]
ListenStream=
ListenStream=2000
```
### Restart SSH

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh
```

### Restart WSL to check if SSH is autostart
```bash
wsl --shutdown
sudo systemctl status ssh
```
### Get the IP address of the WSL instance
```bash
hostname -I
```

### Using Kiro Remote SSH, add this to the config
```
Host WSL-Ubuntu-22.04
  HostName 172.18.104.144
  User psilab
  Port 2000
```

### add ipv4

sudo mkdir -p /etc/systemd/system/ssh.socket.d
sudo nano /etc/systemd/system/ssh.socket.d/override.conf

[Socket]
BindIPv6Only=both
ListenStream=
ListenStream=2000


#### config window
Remove wrong rule:
netsh interface portproxy delete v4tov4 listenport=2000 listenaddress=127.0.0.1

Add correct rule:
netsh interface portproxy add v4tov4 `
  listenport=2000 listenaddress=127.0.0.1 `
  connectport=2000 connectaddress=<REAL_WSL_IP>