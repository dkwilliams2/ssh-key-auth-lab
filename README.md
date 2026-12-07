# SSH Server Setup & Key-Based Authentication Lab

A hands-on lab configuring an OpenSSH server on Kali Linux and connecting to it from a Windows 10 client with MobaXterm. It starts with password logins, then moves to public-key authentication.

> **Status: in progress.** The server setup and password login are done. The key-based login is being redone after the mistakes described under [Troubleshooting](#troubleshooting).

## Environment

| Role | System | Address |
|------|--------|---------|
| SSH server | Kali Linux (OpenSSH) | 192.168.10.25 |
| SSH client | Windows 10 + MobaXterm Personal v21.5 | same /24 network |

## Goals

1. Start the SSH service and confirm the server's IP.
2. Replace the default SSH host keys with freshly generated ones.
3. Log in over SSH with a password from Windows.
4. Generate an ED25519 key pair and enable public-key authentication.
5. Copy the private key to the client with `scp` and log in with the key.
6. List active SSH sessions and kill one.

## Steps

### 1. Start SSH and confirm the server IP
```bash
sudo su
systemctl start ssh.socket
systemctl status ssh.socket   # active (listening) on port 22
ifconfig eth0                 # inet 192.168.10.25
```
![SSH socket and IP](screenshots/01-kali-ssh-socket-and-ip.png)

### 2. Regenerate host keys
Default host keys can be shared across cloned VMs or images, which makes servers harder to tell apart and easier to impersonate. I moved the old keys aside and generated new ones:
```bash
mkdir /etc/ssh/default_keys
mv /etc/ssh/ssh_host_* /etc/ssh/default_keys/
dpkg-reconfigure openssh-server   # creates new RSA, ECDSA and ED25519 host keys
ls -l /etc/ssh/
```
![Regenerated host keys](screenshots/02-regenerate-host-keys.png)

### 3. First login with a password (MobaXterm)
I created an SSH session for host `192.168.10.25`, user `labuser`, port 22.

![MobaXterm session settings](screenshots/03-mobaxterm-session-settings.png)
![First login](screenshots/04-first-password-login.png)

Then I checked the hostname and turned off the login banner:
```bash
hostname            # kali
touch ~/.hushlogin
exit
```
![hostname, hushlogin, exit](screenshots/05-hostname-hushlogin-exit.png)

### 4. Key-based authentication (redoing)
The intended sequence:
```bash
ssh-keygen                      # press Enter at the file prompt, set a passphrase
sudo su
cat /home/labuser/.ssh/id_ed25519.pub >> /home/labuser/.ssh/authorized_keys
nano /etc/ssh/sshd_config       # uncomment: PubkeyAuthentication yes
systemctl restart ssh
```

### 5. Copy the private key to Windows
```cmd
scp labuser@192.168.10.25:/home/labuser/.ssh/id_ed25519 id_ed25519
```
Next, in MobaXterm, open **Edit Session → Advanced SSH settings → Use private key** and select `id_ed25519`.

### 6. Manage sessions
```bash
w                       # find the labuser session's pts/N
pkill -9 -t pts/N       # kill that session
w                       # confirm it's gone
```

## Troubleshooting

These mistakes taught me the most in this lab.

| Problem | Cause | Fix |
|---------|-------|-----|
| `Access denied` repeated until `Too many authentication failures` | The saved username had a trailing space (`labuser `) | Edited the MobaXterm session and removed the space |
| `Permission denied` when saving `sshd_config` | Opened the file in nano as a regular user | Reopened it with `sudo nano` |
| Key saved to the wrong file | At `ssh-keygen`'s **"Enter file in which to save the key"** prompt, I typed the password. That prompt asks for a *filename*, so the key was written to a file named after the password. | Delete the stray files, rerun `ssh-keygen`, press Enter at the file prompt, and put the secret in the **passphrase** prompt |
| `no such file or directory: .../authorized_keys` | No `~/.ssh` folder existed, because the key went elsewhere | Fixed once the key is generated in the default location |
| `scp: /home/labuser/.ssh/id_ed25519: No such file or directory` | Same root cause | Fixed once the key is generated in the default location |
| `grep` still showed `#PubkeyAuthentication yes` | The edit was never saved (see the permission error above) | Remove the `#` and save as root |

![scp failure](screenshots/06-scp-failed.png)
![ssh-keygen mistake (secret redacted)](screenshots/07-ssh-keygen-mistake.png)

## Key takeaways

- **Read every prompt.** `ssh-keygen` asks for a file path first and a passphrase second.
- One root-cause mistake can cascade into several unrelated-looking errors.
- Key authentication with a passphrase-protected private key resists brute-force attacks and password reuse.
- Regenerating host keys, and accepting a server's fingerprint only after checking it, protects against man-in-the-middle attacks.

---
*Personal lab write-up. Lab passwords and private keys are not included.*
