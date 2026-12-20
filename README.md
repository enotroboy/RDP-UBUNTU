Ubuntu XFCE Web Desktop (noVNC)

A browser-based Ubuntu desktop powered by XFCE, TigerVNC and noVNC. Access your Linux desktop directly from Chrome without installing an RDP client.

Features

- Ubuntu 24.04 LTS support
- XFCE lightweight desktop environment
- TigerVNC server
- noVNC browser access
- Firefox web browser
- 1280×800 desktop resolution
- Browser-based remote access

Requirements

- Ubuntu 24.04 LTS VPS
- Root or sudo access
- Internet connection
- Recommended: 2 GB RAM or more

1. Update Ubuntu

```
apt-get update && apt-get upgrade -y
```

2. Install Desktop and noVNC

```
apt-get install -y xfce4 xfce4-goodies tigervnc-standalone-server novnc websockify dbus-x11
```

3. Configure XFCE

```mkdir -p /root/.vnc

cat > /root/.vnc/xstartup <<'EOF'
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec startxfce4
EOF

chmod +x /root/.vnc/xstartup
```

4. Set VNC Password

```
vncpasswd
```

Create your own VNC password.

5. Start VNC Desktop

```
vncserver :1 -localhost yes -geometry 1280x800 -depth 24
```

6. Install Firefox

```
apt-get install -y firefox
```

If the package is unavailable, check Ubuntu's Firefox Snap package availability.

7. Start noVNC

```
websockify --web=/usr/share/novnc/ 6080 localhost:5901
```

8. Access Desktop

Open this address in Chrome:

http://YOUR_SERVER_IP:6080/vnc.html

Use your VNC password to connect.

Security

- Do not expose VNC port 5901 publicly.
- Restrict web access to trusted IP addresses or use an SSH tunnel.
- Use HTTPS through a properly configured reverse proxy for remote browser access.
- Never publish your VNC password or server credentials.

Technologies

- Ubuntu 24.04
- XFCE4
- TigerVNC
- noVNC
- Websockify
- Firefox

---

Project: Ubuntu XFCE Web Desktop
Access: Browser-based noVNC
Maintainer: Notroboy
