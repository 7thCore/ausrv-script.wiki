# Download the script and install it
Log in to your server with ssh and execute:

```
git clone https://github.com/7thCore/ausrv-script
```

Copy the ausrv scripts to /usr/bin

```
cp ./ausrv-script.bash /usr/bin/ausrv-script
```

# User and folder structure creation

Create the ausrv user

```
useradd --system -g ausrv -d /srv/ausrv/ -s /bin/bash ausrv
```

Create the folder structure for the server:

```
mkdir -p /srv/ausrv/{config,updates,backups,logs}
mkdir -p /srv/ausrv/.config/systemd/user
```

# Service and timer installation

Copy all the .service and .timer files to the user directory

```
cp ./*.service /srv/ausrv/.config/systemd/user/
cp ./*.timer /srv/ausrv/.config/systemd/user/
```

# Bash profile installation and permissions configuration

Copy the bash profile to the ausrv directory

```
cp ./bash_profile /srv/ausrv/.bash_profile
```

Give file permissions to the user

```
chown -R ausrv:ausrv /srv/ausrv
```

# Configure user service

Start the user service and enable linger

```
loginctl enable-linger ausrv
systemctl start user@$(id -u ausrv).service
```

# User login and script configuration

```
sudo -i -u ausrv
ausrv-script config_script
```

-------------------------
