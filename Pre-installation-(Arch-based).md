# Arch

Enable 32 bit packages (if you haven't already):

Uncomment these lines in `/etc/pacman.conf`:

```
[multilib]
Include = /etc/pacman.d/mirrorlist
```

Then sync your package database:

```
sudo pacman -Sy
```

-------------------------

# Install packages for manual installation

```
sudo pacman -Syu bash coreutils sudo grep sed awk curl rsync findutils unzip p7zip wget tmux postfix zip samba
```

-------------------------
