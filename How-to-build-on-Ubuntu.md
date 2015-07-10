# This kernel is compiled on Ubuntu Server/Desktop 64BIT ONLY!!!.
# Kernel not support 32BIT!

## It is important to keep this one, otherwise the kernel will be compiled but it won't boot as the script will fire errors.

## It is important to install this otherwise the linaro GCC will fire errors
sudo apt-get install ia32-libs lib32ncurses5-dev ccache imagemagick libxml2-utils optipng zip tar bash vim

## Set you ssh shell to bash
chsh -s /bin/bash YOUR-USER(best if will be root)

## set permissions on temp!
sudo chmod -R 777 /tmp

## Clean TMP
sudo rm -rf /tmp/*

## Install normal text editor!
export EDITOR=/usr/bin/vim
update-alternatives --config editor
## choose  /usr/bin/vim.basic
echo "syntax on" > $HOME/.vimrc
echo "colo elflord" >> $HOME/.vimrc

## To clone this repo
sudo apt-get install git
mkdir ~/samsung-i9100
cd ~/samsung-i9100
git clone https://github.com/dorimanx/Dorimanx-SG2-I9100-Kernel.git
git clone https://github.com/dorimanx/initramfs3.git

## setup git to help you to work :)
cd ~/samsung-i9100/Dorimanx-SG2-I9100-Kernel
## tell git who are you!
git config --global user.name John Doe
git config --global user.email johndoe@example.com


## to make it work exit and loggin to ssh/terminal again.

# To start the build
##***********************************
##!!!!Login to SSH as ROOT user!!!!!!
##***********************************

## now if you are ROOT, then build, if you are not ROOT, go away.
cd ~/samsung-i9100/Dorimanx-SG2-I9100-Kernel
sh load_config.sh
sh build_kernel.sh

