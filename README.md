# Ubuntu 24.04 XFCE RDP Installation

Install an XFCE desktop and XRDP on an Ubuntu 24.04 VM.

## 1. Update Ubuntu and install packages

```bash
sudo apt update
sudo apt install -y xfce4 xfce4-goodies xrdp dbus-x11
```

## 2. Create an RDP user

```bash
sudo adduser rdpuser
```

Choose and confirm a password when prompted. Use this account to sign in over RDP.

## 3. Configure the XFCE session

```bash
echo "xfce4-session" | sudo tee /home/rdpuser/.xsession
sudo chown rdpuser:rdpuser /home/rdpuser/.xsession
sudo chmod 644 /home/rdpuser/.xsession
```

## 4. Enable and start XRDP

```bash
sudo adduser xrdp ssl-cert
sudo systemctl enable --now xrdp
sudo systemctl restart xrdp
```

## 5. Verify XRDP

```bash
sudo systemctl status xrdp --no-pager
sudo ss -tlnp | grep 3389
```

XRDP should be listening on TCP port `3389`.

## 6. Connect

In your Remote Desktop client, enter:

- **Computer:** your VM's external IP address
- **Port:** `3389`
- **Username:** `rdpuser`
- **Password:** the password you set in step 2

## Google Cloud firewall security

Create or adjust a firewall rule to allow TCP port `3389` **only from your own public IP address**. Do not expose RDP to `0.0.0.0/0`.

If the VM has no public IP, use an approved private access method such as an SSH tunnel or VPN.
