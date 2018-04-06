Artax Masternode Auto-Install Script Guide 

This guide will assist you in setting up an Artax Masternode using an auto-install script

Prerequisites:
1. VPS Running Ubuntu 16.04 with at least 512MB RAM
2. 2500 XAX 

Run these commands on your Ubuntu Linux 16.04 VPS:

`wget https://github.com/NinjaFoot/Artax-XAX-/releases/download/1.1/install_artax_mn_1.1.sh`<br>
`sudo chmod +x install_artax_mn_1.1.sh`<br>
`./install_artax_mn_1.1.sh`<br>

Credit and notes: Thanks to @HawkEye for creating the original script, @Boostx for editing it. 

The version of the script used in this guide is a customized edit in which differs from the original in the following ways:

1. A 2GB swap file will be created instead of 4GB
2. 'externalip=' will be used instead of 'bind=' when populating artax.conf
3. Some editing of the prompt text (spelling and clarity)