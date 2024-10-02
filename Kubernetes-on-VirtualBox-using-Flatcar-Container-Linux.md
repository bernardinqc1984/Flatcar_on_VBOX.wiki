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

#### VM1 (master01) 

* Open VirtualBox Manager and go to Machine > New.

>   Name: master01

> ISO Image: ~/flatcar/my_vm01.iso

> Type : the desired machine name and choose ‘Linux’ as the type and ‘Linux 2.6 / 3.x / 4.x / 5.x (64 bit)’ as the version.

Next, **Hardware** :

> Base Memory : 8192MB
> Processors : 4

Next, **Virtual Hard disk**

>  choose "Use an existing virtual hard drive file" (my_vm01.vdi) and find the new cloned image.
>  Next, make sure that all the informations in the summary are correct and hit the "Finish" button to create the virtual machine.


#### VM2 (node01) 


* Open VirtualBox Manager and go to Machine > New.

>   Name: node01

> ISO Image: ~/flatcar/my_vm01.iso

> Type : the desired machine name and choose ‘Linux’ as the type and ‘Linux 2.6 / 3.x / 4.x / 5.x (64 bit)’ as the version.

Next, **Hardware** :

> Base Memory : 4096MB
> Processors : 2

Next, **Virtual Hard disk**

>  choose "Use an existing virtual hard drive file" (my_vm02.vdi) and find the new cloned image.
>  Next, make sure that all the informations in the summary are correct and hit the "Finish" button to create the virtual machine.


#### VM3 (node02)


* Open VirtualBox Manager and go to Machine > New.

>   Name: node02

> ISO Image: ~/flatcar/my_vm01.iso

> Type : the desired machine name and choose ‘Linux’ as the type and ‘Linux 2.6 / 3.x / 4.x / 5.x (64 bit)’ as the version.

Next, **Hardware** :

> Base Memory : 4096MB
> Processors : 2

Next, **Virtual Hard disk**

>  choose "Use an existing virtual hard drive file" (my_vm02.vdi) and find the new cloned image.
>  Next, make sure that all the informations in the summary are correct and hit the "Finish" button to create the virtual machine.

:+1: To easily log into the virtual machines, I recommend you to go to the virtual machine settings and click the Network and change the parameter **Attached to** from **NAT** to Bridge Adapter, this way, **your virtual machine will get an IP address from your router**.

ssh core@VM_IP_Address

If you want to keep using the NAT with the NAT IP 10.0.2.15, go to the virtual machine settings and click the Network tab then Port Forwarding. Add the rule “Host Port: 2222; Guest Port 22” then connect using the command.

`ssh core@localhost -p2222`


## Deploy Kubernetes





