##  Artax Masternode Guide (Cold Node: Windows or Mac Local Wallet + Linux VPS)
written by @ihackcoinz and @NinjaFoot

### Phase 1: Perform these steps on your local Windows Wallet
1. Open the Debug Console: Click “Tools -> Debug Console” on the top wallet menu bar
2. Generate Masternode Key and record it (Enter into Debug Console)
    <BR>`masternode genkey`
3. Generate XAX masternode address and record it (Enter into Debug Console)
 <BR>`getaccountaddress <alias-name>`
4. Send exactly 2500 XAX to the address generated above
5. Generate txid and output index for receipt of 2500 XAX (Enter into Debug Console)
    <BR>`masternode outputs`
6. Open the masternode configuration file 
 <BR>Windows: `C:\Users\<username>\AppData\Roaming\ArtaxCore\masternode.conf`
 <BR>Mac: `~/Library/Application Support/ArtaxCore/masternode.conf`
7. Enter the following into a single line within the masternode configuration file:<BR>
`<alias-name> <VPS IP address>:21527 <masternode key> <txid for 2500 XAX> <output index for 2500 XAX>`
8. Save masternode configuration file
9. (optional) Encrypt Windows Wallet: Click “Settings -> Encrypt Wallet...”
10. Backup Windows Wallet: Click “File -> Backup Wallet...”
11. Close Windows Wallet
Phase 2: Perform these steps on your Ubuntu 16.04 VPS
1. Acquire an Ubuntu 16.04 VPS with at least 1GB of RAM from vultr.com (or other provider)
2. Enable swap memory on VPS:
free
dd if=/dev/zero of=/var/swap.img bs=1024k count=1000 mkswap /var/swap.img
swapon /var/swap.img
free
3. Install Dependencies - Run these commands in order, one at a time:
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
sudo apt-get install git
sudo apt-get install software-properties-common
sudo apt-get install build-essential libtool autotools-dev pkg-config libssl-dev sudo apt-get install libboost-all-dev
sudo apt-get install libevent-dev
sudo apt-get install libminiupnpc-dev
sudo apt-get install autoconf
sudo apt-get install automake
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev
   
4. Build Artax from Source
cd ~
git clone https://github.com/Artax-Project/Artax cd Artax
sudo chmod +x autogen.sh
sudo ./autogen.sh
sudo ./configure
sudo chmod +x share/genbuild.sh
sudo make
5. Run Daemon to populate wallet configuration folder (~/.artaxcore)
    cd ~/Artax/src
    ./artaxd –daemon
6. Kill Daemon
    killall artaxd
7. Open configuration file
    vi ~/.artaxcore/artax.conf
8. Enter the following information into the configuration file (press ‘i’ to insert text, and ‘:wq’ to save)
rpcuser=<long random string> rpcpassword=<longer random string> rpcallowip=127.0.0.1
bind=<VPS IP address>:21527 masternode=1 masternodeprivkey=<masternode key> addnode=159.203.161.244 addnode=104.131.44.238 addnode=178.62.57.88 addnode=159.65.94.40
9. Run Daemon to synchronize wallet
    ./artaxd –daemon
10. Monitor synchronization status until ‘"blocks": <current block num>’ is synchronized with explorer ./artax-cli getinfo
Phase 3: Perform these steps on your local Windows Wallet
1. Open Windows Wallet
2. Click the “Masternodes” tab
3. Click the “My Masternodes” sub-tab
4. Select the masternode you would like to start (click)
5. Click the “Start alias” button
6. You should receive a message stating that your masternode has started successfully