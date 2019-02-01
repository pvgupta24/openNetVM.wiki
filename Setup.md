### Setting up openNetVM on VirtualBox

#### Network adapter configurations
1) Keep default NAT adapter for connecting to the internet.

2) Setup a Host-only adapter for ssh connection by following [this](https://muffinresearch.co.uk/howto-ssh-into-virtualbox-3-linux-guests/). Instead of eth1, use the logical name shown in `sudo lshw -C network`.

#### Setting up openssh server to connect from host terminal
1) Install in VM, sudo apt-get install openssh-server

2) Connecting to Virtual Box
Start and poweroff the VM using:

`VBoxManage startvm ACN`

`VBoxManage controlvm ACN poweroff`

(ACN is the name of the VM here-)

Connect using
`ssh pvg@192.168.56.10`

 (pvg is user of guest machine (ACN))

3) Clone this repository and run `./scripts/corehelper.py`

Python2 has to be installed for this.

4) Replace dpdk submodule with [dpdk stable](http://core.dpdk.org/download/) and rename it to dpdk.

5) Follow install.md after that.