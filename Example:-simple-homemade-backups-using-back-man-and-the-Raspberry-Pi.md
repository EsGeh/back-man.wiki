

# Hardware and basic setup

We want to backup the Laptop using the Raspberry Pi over Wifi.

Schematic

    Laptop  <--WLan-->  Router  <--Lan-->  Rasperry Pi
                                           |
                                           |(USB-Hub)
                                           |
                                           HD1, HD2

Explanation:

1. Laptop with Arch Linux

    This is the system we want to backup.

1. Raspberry Pi with 2 hard drives

    The Raspberry Pi is running Arch Linux and has 2 HDs connected to it via a USB Hub (The USB Hub is needed in order to provide enough power supply for 2 HDs).

    Shopping List:

    - Raspberry Pi 2 Model B Rev 1.1~ (or any other Model that has Ethernet, USB-Port)
    - 2 x external hard drives, e.g. TOSHIBA 1 TB 2.5'' HDTB310MK3AA
        These HDs are amazing because
        - well priced
        - quite quiet
        - automatic spindown (sets itself asleep when not in use)
    - Some USB Hub with >= 2 Ports.

1. WLan Router (Fritz!Box 7412)

    The WLan Router connects the laptop to the Rasperry Pi. (In my case also provides internet access to both).

# Installing the Software

This is still more a draft rather than a detailed description.
We assume the Laptop is already connected to the WLan provided by the router.

## Raspberry Pi

1. Temporarily plug a keyboard and screen into the Pi
1. Install Arch on the Pi
1. Install SSH (and start the sshd service!)
1. Connect Pi to Router (via Ethernet) and disconnect keyboard and screen from Pi
1. Give the Pi a static IP address
1. Configure SSH on the Laptop (add 'piserver' entry to `~/.ssh/config`)

Now we can further configure the Pi via SSH from the Laptop

1. Login to the Pi via ssh from the laptop
1. Configure ssh to use RSA instead of password login
1. Plugin USB hub to Pi, plugin both HDs to USB hub
1. Mount both hds to a well defined location (e.g. `/mnt/hd_1`, `/mnt/hd_2`) via `/etc/fstab`

## Laptop

1. Install and configure [keychain](https://wiki.archlinux.org/index.php/SSH_keys#Keychain) to prevent repeated typing of passphrase

1. Install `cronie` (don't forget to start the service)

## Install and Configure back-man

On the Laptop:

1. Install [`back-man`](https://github.com/EsGeh/back-man)
1. Add Config for your home dir

    Remark: We are doing this as root in order to be able to backup files not owned by a normal user. In case of the home dir this might not be necessary, actually.

        $ su - # login as root
        $ back-man.fish ls # prints nothing - no backup tasks yet
        $ back-man.fish add-cfg home ~ root@piserver:/mnt/hd_1/arch_backup/home
        > create '/root/.config/back-man/home.conf'
        $ vim '/root/.config/back-man/home.conf'
    
    make the config file look like this:

    ```
    # config file:
    
    src: "/home/samuel"
    dst: "root@piserver:/mnt/hd_1/arch_backup/home"
    
    exclude:
      - '/.stack/*'
      - '/.cache/*'
      - ...
    
    config_dir: '/root/.config/back-man/home/sockets'
    log_dir: '/root/.config/back-man/home/log'
    
    flags: []
    ```

    Add additional config files, e.g. for the root dir `/`. Make make sure to add the necessary excludes for stuff that doesn't need to be copied or is already copied by a separate backup task.

    Don't forget to logout as root:

        $ exit

1. Run initial backup

        $ sudo back-man.fish run home --simulate # test first
        $ sudo back-man.fish run home # actually run the backup