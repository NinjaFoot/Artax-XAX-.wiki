## Artax Masternode Auto-Install Script Guide 

This guide will assist you in setting up an Artax Masternode using an auto-install script

Prerequisites:
1. VPS Running Ubuntu 16.04 with at least 512MB RAM
2. 2500 XAX 

### Phase 1: Perform these steps on your local Windows or Mac Wallet
1. Open the Debug Console: Click “`Tools -> Debug Console`” on the top wallet menu bar<BR>

2. Generate Masternode Key and record it (Enter into Debug Console):
    <BR>`masternode genkey`<BR>

3. Generate XAX masternode address and record it (Enter into Debug Console):
 <BR>`getaccountaddress <alias-name>`

4. Send exactly 2500 XAX to the address generated above

5. Generate txid and output index for receipt of 2500 XAX (Enter into Debug Console):
    <BR>`masternode outputs`<BR><BR>(This will return a message that contains a long code followed by a single digit. The long code is your transaction id (txid) and the single digit is the output index.)

6. Open the masternode configuration file from this location: 
 <BR>Windows Wallet:<BR> `C:\Users\<username>\AppData\Roaming\ArtaxCore\masternode.conf`
 <BR>Mac Wallet:<BR>`~/Library/Application Support/ArtaxCore/masternode.conf`

7. Enter the following into a **single line** within the masternode configuration file:<BR>
`<alias-name> <VPS IP address>:21527 <masternode key> <txid for 2500 XAX> <output index for 2500 XAX>`

8. Save masternode configuration file

9. (optional) Encrypt Windows/Mac Wallet: Click “`Settings -> Encrypt Wallet...`”

10. Backup Windows/Mac Wallet: Click “`File -> Backup Wallet...`”

11. Close Windows/Mac Wallet<BR>

### Phase 2: Run these commands on your Ubuntu Linux 16.04 VPS
Connect your VPS with an SSH client like PuTTy (Windows) or Terminal (Mac) and run the following:

1. `wget https://github.com/NinjaFoot/Artax-XAX-/releases/download/1.1/install_artax_mn_1.1.sh`<br>
2. `sudo chmod +x install_artax_mn_1.1.sh`<br>
3. `./install_artax_mn_1.1.sh`<br>

### Phase 3: Perform these steps on your local Windows or Mac Wallet
1. Open Windows/Mac Wallet
2. Click the “`Masternodes`” tab
3. Click the “`My Masternodes`” sub-tab
4. Select the masternode you would like to start (click)
5. Click the “`Start alias`” button
6. You should receive a message stating that your masternode has started successfully

Credit and notes: Thanks to @HawkEye for creating the original script, @Boostx for editing it. 

The version of the script used in this guide is a customized edit which differs from the original in the following ways:

1. A 2GB swap file will be created instead of 4GB
2. 'externalip=' will be used instead of 'bind=' when populating artax.conf
3. Some editing of the prompt text (spelling and clarity)