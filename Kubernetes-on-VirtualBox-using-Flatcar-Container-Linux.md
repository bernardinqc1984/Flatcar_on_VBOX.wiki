# Deploy Kubernetes on VirtualBox using Flatcar Container Linux


## Requirements :

1. Fedora 40 as management server

2. VirtualBox installed on Fedora 40 with all the commands line available such as VBoxManage.

3. Create a working directory : 

`mkdir -p ~/flatcar ; cd ~/flatcar`


## Running Flatcar Linux Container on VirtualBox

1. Building the virtualbox :

There is a script to simplify your journey, the only thing you need to do, it is downloading the script.

`wget https://raw.githubusercontent.com/flatcar/scripts/main/contrib/create-coreos-vdi`

`chmod +x create-coreos-vdi`

To run the script, you can specify a destination location and the Flatcar Container Linux version.

In this case, the destination location will be: **/data/VirtualBox/Templates**

`./create-coreos-vdi -d /data/VirtualBox/Templates `

_This command line will download a Virtualbox Flatcar disk image and put it in the destination location  **"/data/VirtualBox/Templates/flatcar_production_3975.2.1.vdi"**_


## If you desire to use a specific image, please follow the procedure below.

### Choose a channel 

In this case, we will be choosing the Stable Channel (Flatcar Container Linux is designed to be updated automatically with different schedules per channel)

1. Now, we are going to create a disk image from this channel by running the command line below :

`./create-coreos-vdi -V stable -d  /data/VirtualBox/Templates `  ⇾ for Stable Channel (download the Flatcar Stable image) 

`./create-coreos-vdi -V beta  -d /data/VirtualBox/Templates `    ⇾ for Beta Channel (download the Flatcar Beta image)

`./create-coreos-vdi -V alpha  -d /data/VirtualBox/Templates `   ⇾ for Alpha Channel (download the Flatcar Alpha image)


_**After the script has finished successfully, the Flatcar Container Linux image will be available at the specified destination location or at the current location. The file name will be something like:**_

` flatcar_production_3975.2.1.vdi `  ⇾ (The current stable version of Flatcar Container Linux is 3975.2.1.)

2. Creating a config-drive 

   2.1 You need a config-drive to configure at least one SSH key to access the virtual machines.

`wget https://raw.github.com/flatcar/scripts/main/contrib/create-basic-configdrive`

   2.2 Make it executable

`chmod +x create-basic-configdrive`

   2.3 Create de config-drive with your ssh key inside the image

`./create-basic-configdrive -H my_vm01 -S ~/.ssh/id_rsa.pub`

   2.4 Result

_**An ISO file named my_vm01.iso will be created that will configure a virtual machine to accept your SSH key and set its name to my_vm01.**_


### Deploying a new virtual machine on VirtualBox 

****Use the built image as the base image. Clone that image for each new virtual machine and set the desired disk size.****


1. For VM1

`VBoxManage clonehd /data/VirtualBox/Templates/flatcar_production_3975.2.1.vdi my_vm01.vdi`

1.1 Resize virtual disk to 20 GB

`VBoxManage modifyhd my_vm01.vdi --resize 20480`


2. For VM2

`VBoxManage clonehd /data/VirtualBox/Templates/flatcar_production_3975.2.1.vdi my_vm02.vdi`

2.1 Resize virtual disk to 20 GB

`VBoxManage modifyhd my_vm02.vdi --resize 20480`



3. For VM3

`VBoxManage clonehd /data/VirtualBox/Templates/flatcar_production_3975.2.1.vdi my_vm03.vdi`

3.1 Resize virtual disk to 20 GB

`VBoxManage modifyhd my_vm03.vdi --resize 20480`



### Deploying a new virtual machine on VirtualBox 