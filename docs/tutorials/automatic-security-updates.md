# Automatic security updates

!!! info "Info"
    If you have multiple machines, make sure to stagger the `Unattended-Upgrade::Automatic-Reboot-Time` so they don't all restart at exactly the same time!


Automatic security updates are helpful when you are not able to access your machine but want critical security updates to be applied automatically.

```bash
sudo apt-get update -y
sudo apt-get install -y unattended-upgrades
```

On Ubuntu only, also install `update-notifier-common`. Debian does not have this package and does not need it.

```bash
sudo apt-get install -y update-notifier-common
```

Turn on the daily package list update and upgrade run.

```bash
sudo nano /etc/apt/apt.conf.d/20auto-upgrades
```

```bash title="/etc/apt/apt.conf.d/20auto-upgrades"
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::AutocleanInterval "7";
```

Don't edit `50unattended-upgrades` directly: a package update can replace it. Copy it to `52unattended-upgrades-local` and make your changes in the copy. Files are read in order, so your settings in `52unattended-upgrades-local` take precedence.

```bash
sudo cp /etc/apt/apt.conf.d/50unattended-upgrades /etc/apt/apt.conf.d/52unattended-upgrades-local
sudo nano /etc/apt/apt.conf.d/52unattended-upgrades-local
```

Find the following settings in the copy, remove the `//` in front of them if they are commented out, and set them to these values.

```bash title="/etc/apt/apt.conf.d/52unattended-upgrades-local"
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Remove-New-Unused-Dependencies "true";

// This is the most important choice: auto-reboot.
// This should be fine since all services should auto-start on reboot.
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "02:00";
```

### Third-party repositories

Out of the box, `unattended-upgrades` only installs updates from your distribution's own repositories. Packages from third-party repositories, such as Docker CE, are not upgraded until you add the repository's origin to the configuration.

To find the values to match, run `apt-cache policy` and look at the line for the repository. For Docker CE it looks like this:

```
500 https://download.docker.com/linux/debian trixie/stable amd64 Packages
    release o=Docker,a=trixie,l=Docker CE,c=stable,b=amd64
```

`o=` is the origin, `a=` the suite (archive) and `c=` the component. Add a pattern that matches them at the end of `52unattended-upgrades-local`. This works on both Debian and Ubuntu, and `${distro_codename}` is replaced with your release's codename, so the pattern keeps working after a release upgrade.

```bash title="/etc/apt/apt.conf.d/52unattended-upgrades-local"
Unattended-Upgrade::Origins-Pattern {
        "origin=Docker,suite=${distro_codename},component=stable";
};
```

Check that the repository is picked up with a dry run. The output lists the allowed origins and the packages that would be upgraded.

```bash
sudo unattended-upgrade --dry-run --debug
```

!!! warning "Warning"
    Upgrading Docker CE restarts the Docker daemon, which stops your running containers. Containers with a restart policy such as `unless-stopped` start again on their own; make sure your clients use one.

```bash
sudo systemctl enable unattended-upgrades
sudo systemctl restart unattended-upgrades
```

Update system packages again.

```bash
sudo apt-get update -y
sudo apt-get upgrade -y
sudo apt-get dist-upgrade -y
```

Restart the machine.

```bash
sudo shutdown -r now
```

Congratulations! You've successfully enabled `unattended-upgrades` on your staking machine 🥳
