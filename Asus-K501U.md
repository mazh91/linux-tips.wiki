## How to fix/unblock the wifi
### In a Terminal:

`echo "options asus_nb_wmi wapf=1" | sudo tee /etc/modprobe.d/asus_nb_wmi.conf`

[[source]](https://askubuntu.com/questions/814133/asus-k501u-wifi-hard-blocked)

## How to enable backlight for keyboard AND screen
### 1. In the terminal:

`sudo gedit /etc/default/grub`

Change

`GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"`

to

`GRUB_CMDLINE_LINUX_DEFAULT="quiet splash acpi_osi="`

### 2. Then, save the file.

`sudo update-grub`

### 3. Restart computer.

[[source]](https://askubuntu.com/questions/813304/screen-brightness-keys-not-working-fn-f5-f6)

## Disable touchpad whenever a mouse is connected

### In a Terminal:

`gsettings set org.gnome.desktop.peripherals.touchpad send-events disabled-on-external-mouse`

[[source]](https://askubuntu.com/questions/787433/how-do-i-disable-touchpad-when-using-a-mouse)

## Bumblebee for Nvidia
[Step 1] (https://github.com/Bumblebee-Project/Bumblebee/issues/580#issuecomment-44201413)


[Step 2] (https://github.com/Bumblebee-Project/Bumblebee/issues/580#issuecomment-44201413):
I got around this by appending "Screen" section to `/etc/bumblebee/xorg.conf.nvidia`:

`Section "Screen"
    Identifier "Default Screen"
    Device "DiscreteNvidia"
EndSection`
