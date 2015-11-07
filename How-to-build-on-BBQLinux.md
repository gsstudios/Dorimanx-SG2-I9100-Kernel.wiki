# You can build this kernel easily on BBQLinux (http://www.bbqlinux.org/), an Arch based distro for Android Devs.
# Install it and simply do these commands:

# Use 64BIT installation or build will fail!!!

To compile you need:
* sudo pacman -S bc

set your shell to bash
* chsh -s /bin/bash YOUR-USER(best if it will be root)

set permissions on temp!
* sudo chmod -R 777 /tmp

Clean TMP
* sudo rm -rf /tmp/*

To clone this repo
* mkdir ~/samsung-i9100
* cd ~/samsung-i9100
* git clone https://github.com/dorimanx/Dorimanx-SG2-I9100-Kernel.git
* git clone https://github.com/dorimanx/initramfs3.git

allow access for login as root to ssh
* vi /etc/ssh/sshd_config

look for
* PermitRootLogin yes

uncomment
* PermitRootLogin yes
* save file. (shift :wq)

To enable SSH access to machine:
* open terminal
* sudo systemctl start sshd

to start it, and to make it start always at boot
* sudo systemctl enable sshd.service
* ssh is online now :)

Install normal text editor!
* sudo pacman -S vim
* export EDITOR=/usr/bin/vi
* sudo rm /usr/bin/vi
* sudo cp /usr/bin/vim /usr/bin/vi
* echo "syntax on" > $HOME/.vimrc
* echo "colo elflord" >> $HOME/.vimrc
* echo "export EDITOR=vi" >> ~/.bashrc

setup git to help you to work :)
* cd ~/samsung-i9100/Dorimanx-SG2-I9100-Kernel
tell git who are you!
* git config --global user.name John Doe
* git config --global user.email johndoe@example.com
set helpers
* git config --global push.default simple
* git config --global alias.last 'log -1 HEAD'
* git config --global alias.unstage 'reset HEAD --'
* git config --global alias.hard 'reset --hard'
* git config --global alias.co checkout
* git config --global alias.br branch
* git config --global alias.ci commit
* git config --global alias.st status
* git config --global color.diff auto
* git config --global color.ui auto
* git config --global color.status auto
* git config --global color.branch auto

check all config
* git config -l
set auto complite commands for git when using bash shell
* cp /usr/share/git/completion/git-completion.bash ~/.git-completion.bash
* vi ~/.bashrc
add at the bottom if file
* source ~/.git-completion.bash
* save! shift :wq
to make it work exit and loggin to ssh/terminal again.

To start the build
********************************************
!!!!Login to SSH/Terminal as ROOT user!!!!!!
********************************************
now if you are ROOT, then build, if you are not ROOT, go away.

* cd ~/samsung-i9100/Dorimanx-SG2-I9100-Kernel
* sh load_config.sh
* sh build_kernel.sh

Enjoy!