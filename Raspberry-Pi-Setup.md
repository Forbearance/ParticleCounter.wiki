# Raspberry Pi Setup

Configure Raspberry Pi 3B/B+ to run docker swarm.

## SSH

After a clean install of Raspberry Pi OS (32-bit), the first task is to enable SSH. This allows remote access into the unit that will be needed to run docker commands and manage the docker swarm.

To enable SSH, open up a terminal and type the command:

```bash
sudo raspi-config
```

Select `Interface Options` and then `SSH`. Enable and exit.

## VNC (Optional)

You can optionally enable VNC as well. Use the same process as above.

To enable VNC, open up a terminal and type the command:

```bash
sudo raspi-config
```

Select `Interface Options` and then `VNC`. Enable and exit.

You can also download the VNC viewer if you need to connect to a remote VNC server.

```bash
sudo apt-get install realvnc-vnc-viewer
```

## Increase swap file (Recommended)

By default, Raspberry Pi OS (32-bit) is configured with 100 MB swap file. This is most likely too small and should be increased to prevent performance issues. Recommend setting the swap file size to 2 GB (2048 MB) which is double of the 1 GB of on-board memory.

```bash
# Turn swap file off
sudo dphys-swapfile swapoff

# Edit swap file configuration
sudo nano /etc/dphys-swapfile
```

Set `CONF_SWAPSIZE=2048`
> Hint: To save and exit in `nano`: `Ctrl+X`, Type `Y`, Press `Enter`

```bash
# Rerun swap file setup
sudo dphys-swapfile setup

# Turn swap file on
sudo dphys-swapfile swapon

# Reboot Raspberry Pi for the settings to take effect
sudo reboot now
```

## Application Installation (Optional)

Several applications can be installed that are useful.

### Visual Studio Code

Visual Studio Code is a versatile text editor with ability to use extensions to enhance the functionality. Visual Studio Code can be slow to run on Raspberry Pi 3B/3B+.

```bash
sudo apt-get install code
```

### Tmux

Tmux is a terminal multiplexer that allows switching between several screens/panels within a single terminal. This can be helpful when using SSH.

[tmux Getting Started Guide](https://github.com/tmux/tmux/wiki/Getting-Started)

```bash
sudo apt-get install tmux
```

### Webmin

Webmin is a web-based interface for system administration. Configuring Webmin is a bit more complicated due to the fact that it is not served in the Raspberry Pi OS default apt repository.

[Webmin Documentation](http://doxfer.webmin.com/Webmin/Main_Page)

#### Add new apt repository

```bash
# Add file at the following location
sudo nano /etc/apt/sources.list.d/webmin.list
```

Insert the following repository path into the above file, save and exit

`deb https://download.webmin.com/download/repository sarge contrib`

> Hint: To save and exit in `nano`: `Ctrl+X`, Type `Y`, Press `Enter`

#### Add signing key

The old way of using `apt-key` is deprecated. The new way of doing this is more involved.

```bash
# Download the signing key
wget https://download.webmin.com/jcameron-key.asc

# Confirm the key is PGP public key block Public-Key (old)
file jcameron-key.asc

# Convert to GPG format
gpg --no-default-keyring --keyring ./temp-keyring.gpg --import jcameron-key.asc
gpg --no-default-keyring --keyring ./temp-keyring.gpg --export --output jcameron-key.gpg

# Remove the temporary key ring (and backup) used during the conversion
rm temp-keyring.gpg
rm temp-keyring.gpg~

# Store key in location not specific to any user
# Change to root user
sudo su
cd /usr/local/share/
mkdir keyrings

# jcameron-key.gpg that was exported above should be in /home/pi/ folder if you didn't change to a different directory previously
cp /home/pi/jcameron-key.gpg /usr/local/share/keyrings/jcameron-key.gpg

# Update webmin repository path with signing key
# Note: No need for sudo if you are still 'root' right now
sudo nano /etc/apt/sources.list.d/webmin.list
```

Insert the following text after `deb`:

`[signed-by=/usr/local/share/keyrings/jcameron-key.gpg]`

The end result should look like below. Save and exit.

`deb [signed-by=/usr/local/share/keyrings/jcameron-key.gpg] https://download.webmin.com/download/repository sarge contrib`

#### Install Webmin

```bash
# Refresh apt repository listing
sudo apt update

# Install Webmin
sudo apt install webmin
```

#### Webmin Configuration

By default, Webmin web interface is served through HTTPS. Since it uses a self-signed certificate, it will always prompt a warning from the web browser. I recommend disabling SSL if the Raspberry Pi unit is only reachable within the network (as it should, do not expose it to the internet).

Go to port `10000` in a web browser. Use the ip address if trying to reach remotely from within the network.

```
https://localhost:10000/
https://192.168.1.x:10000/
```

`x` can be found through the network settings:
```bash
ifconfig
```

Login using the `pi` user and password. Go into Webmin configurations and disable SSL. From this point onward, you can use `http` instead of `https`.

```
http://localhost:10000/
http://192.168.1.x:10000/
```

### Firefox

Firefox can be useful as an alternative if the default Chromium browser is having issues.

```bash
sudo apt-get install firefox-esr
```

### Wireshark

Wireshark is a network protocol analyzer. This application was initially used to figure out the format of the HTTP POST message from the particle counter.

```bash
sudo apt-get install wireshark
```

## Docker

Install Docker is required to run docker swarm.


```bash
# Get the docker installation convenience script
curl -fsSL https://get.docker.com -o get-docker.sh

# Run the script
sudo sh get-docker.sh

# Create docker group
sudo groupadd docker

# Add pi user to docker group
sudo usermod -aG docker pi

# check installation
docker version

# Fix permissions on docker.sock
sudo chmod 666 /var/run/docker.sock

# Check docker.sock permissions, command below shouldn't show any errors
docker inspect

# Enable docker
sudo systemctl enable docker
```

## Docker Compose

Docker-compose allows a declarative way of running containers using YML manifests. It allows the user to test the configuration before sending that YML manifest to docker swarm. Docker-compose is a python package.

```bash
# Upgrade pip
pip3 install --upgrade pip

# Install docker-compose
sudo pip3 install docker-compose
```

## Python Virtual Environment

If you are doing any Python development directly on the Raspberry Pi, you should use `virtualenv` to isolate the Python packages within the project.

```bash
pip3 install virtualenv
```