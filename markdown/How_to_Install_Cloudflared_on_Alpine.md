---
# 1. Basic Identification
title: "How to Install Cloudflared on Alpine"
subtitle: "**For Raspberry Pi Zero 2W**"
author: "_Mitanshu Sukhwani_"
date: "`2025-06-07`"
lang: en
mainfont: "Helvetica"

# 2. Metadata / SEO
description: "Guide to install and run Cloudflared on Alpine Linux for Raspberry Pi Zero 2W using OpenRC. Includes tunnel setup, systemd replacement with OpenRC, and startup configuration."
keywords: "Cloudflared, Alpine Linux, Raspberry Pi Zero 2W, OpenRC, tunnel setup, systemd replacement"
---

# Cloudflared Setup Guide

This guide will walk you through setting up Cloudflared on your system.

## Pre-Requisites

You need to have administrative (doas) access to your system.

Add nano editor using:

`doas apk update && doas apk add nano`

Here are the steps to install Cloudflared.

```bash
# Download the latest version of cloudflared, change `arm64` to `arm` at the end of the URL for 32-bit version.
doas wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64 -O /usr/bin/cloudflared

# Give executable permissions to the downloaded file
doas chmod +x /usr/bin/cloudflared

# Check the version of cloudflared to confirm the installation
cloudflared -v
```

## Creating a Cloudflare Tunnel

After installing Cloudflared, you need to create a Cloudflare tunnel.

1.  Visit [https://one.dash.cloudflare.com](https://one.dash.cloudflare.com).

2.  Navigate to `Networks -> Tunnels -> Create a tunnel`.

3.  Fill in a name you like and save the tunnel.

4.  Find the code block below `After you have installed cloudflared on your machine, you can install a service to automatically run your tunnel whenever your machine starts:`.

5.  Replace `sudo` with `doas` before executing. Make note of the your `<TOKEN>` which comes after `sudo cloudflared service install`

## Starting the Cloudflared Service, while sustaining reboots

To automatically start the Cloudflared service on your machine, follow the steps below:

```bash
# Backup the original SysVinit file created by Cloudflared
doas mv /etc/init.d/cloudflared /etc/init.d/cloudflared.bak

# Create a new service file using:
doas nano /etc/init.d/cloudflared
```

With the following contents, replace `<TOKEN>` with the one noted above:

```bash
#!/sbin/openrc-run

name=$(basename $(readlink -f $0))

pidfile="/var/run/$name.pid"

command="/usr/bin/cloudflared"

command_args=" --pidfile /var/run/$name.pid  --autoupdate-freq 24h0m0s tunnel run --token <TOKEN>"

command_background=yes

stdout_log="/var/log/$name.log"

stderr_log="/var/log/$name.err"

depend() {
	need net
	after firewall
	use logger dns
}

```

Make the service file executable:

```
doas chmod +x /etc/init.d/cloudflared
```

Now, add the service file to OpenRC:

```bash
# Remove the service from the default runlevel (just in case it was added earlier)
doas rc-update del cloudflared

# Add the service to the default runlevel
doas rc-update add cloudflared default

# Start the service immediately
doas rc-service cloudflared start
```

That's it! You have successfully installed and set up Cloudflared on your system.

## Update cloudflared

To update the binary, ssh into the machine. Use a method that does not depend on the cloudflared tunnel as we are going to turn that off.

I used [Tailscale](https://tailscale.com/) for this.

```bash
# Install Tailscale
doas apk add tailscale

# Start their service
doas rc-service tailscale start

# Turn on the client and login
doas tailscale up

# Enable ssh via Tailscale. Also enable the same from Admin panel.
doas tailscale set --ssh
```

From your personal device, login to alpine using Tailscale:

```bash
tailscale ssh alpine
```

And issue the following update commands:

```bash
# Turn off the service
doas rc-service cloudflared stop

# Replace the binary
doas wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64 -O /usr/bin/cloudflared

# Restart the service
doas rc-service cloudflared start
```

Feel free to turn off Tailscale after this as it takes about 40MB of RAM out of measly 417MB available on Pi Zero 2W.

```bash
doas rc-service tailscale stop
```

I have been using the [Browser-rendered SSH terminal](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/use-cases/ssh/ssh-browser-rendering/) via `cloudflared`. It barely takes 5MB of RAM.

## Troubleshooting

If you encounter any issues while following this guide, please check the official [Cloudflared documentation](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) for further help.

Also checkout: [OpenRC Service Script Writing Guide](https://github.com/OpenRC/openrc/blob/master/service-script-guide.md)

## Tip for future self

If you change places, and you need to connect to a new wifi, edit the `/etc/wpa_supplicant/wpa_supplicant.conf` file on the SD card and add this in the bottom:

```bash
network={
        ssid="New place wifi name"
        psk="very_strong_password"
}
```
