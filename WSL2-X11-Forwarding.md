# WSL X11 Forwarding
Windows Subsystem Linux (WSL) for Windows 10 does not support any native display drivers to run GUI Linux applications. So to use Magic or any of the GUI based tools with WSL, X11 forwarding is required. X11 forwarding works by forwarding the Display of the WSL to a port on the virtual network interface of the WSL instance. Then in windows, an X11 client can connect to the port of the WSL virtual nic and view the interface. 

## Install WSL2 and required packages
WSL version 2 is required. Please follow the instructions found [here](https://docs.microsoft.com/en-us/windows/wsl/install) to install WSL. It is recommended to install the Ubuntu distro.

Then update WSL and restart:

```bash
wsl --update
wsl --restart
```

Install the needed packages. While not necessary, it can help to install a few tools:

```bash
sudo apt install build-essential
sudo apt install net-tools
```

And install xeyes to test the X11 forwarding

```bash
sudo apt install x11-apps
```

## Set up WSL
In WSL, place the following configuration in `~/.bashrc`.

```bash
export DISPLAY=$(cat /etc/resolv.conf | grep nameserver | awk '{print $2; exit;}'):0.0
export LIBGL_ALWAYS_INDIRECT=1
```

Then source the configuration by running:

```bash
source ~/.bashrc
```

And restart dbus

```bash
sudo /etc/init.d/dbus start &> /dev/null
```


## Install and Configure VcXsrv 
In Windows, install VcXsrv from [https://sourceforge.net/projects/vcxsrv/](https://sourceforge.net/projects/vcxsrv/). 

Then start XLaunch **NOTE: You must give PUBLIC access to XLaunch through the Windows Firewall!**

Set the following settings:

![](https://miro.medium.com/max/1048/1*LqaOhWn1fGZvxhYVOqFIpw.png)

![](https://miro.medium.com/max/1030/1*SAZsvOajxKEG1kJkKcpeTg.png)

![](https://user-images.githubusercontent.com/49569515/168377927-7a479e86-e412-424e-8a8c-143f4f7d1a3b.png)

Image source: [https://medium.com/@japheth.yates/the-complete-wsl2-gui-setup-2582828f4577](https://medium.com/@japheth.yates/the-complete-wsl2-gui-setup-2582828f4577)


## Usage
Now you can test the X11 forwarding by running in WSL:

```bash
xeyes 
```

You should see the xeyes gui now in Windows.

