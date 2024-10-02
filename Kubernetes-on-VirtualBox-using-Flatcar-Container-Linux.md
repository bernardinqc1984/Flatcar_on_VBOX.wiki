# Deploy Kubernetes on VirtualBox using Flatcar Container Linux


## Requirements :

1. Fedora 40 as management server

2. VirtualBox installed on Fedora 40 with all the commands line available such as VBoxManage.

3. Create a working directory : 

        mkdir -p ~/flatcar ; cd ~/flatcar


## Running Flatcar Linux Container on VirtualBox

1. Building the virtualbox :

There is a script to simplify your journey, the only thing you need to do, it is downloading the script.

        wget https://raw.githubusercontent.com/flatcar/scripts/main/contrib/create-coreos-vdi

        chmod +x create-coreos-vdi

To run the script, you can specify a destination location and the Flatcar Container Linux version.

In this case, the destination location will be: **/data/VirtualBox/Templates**

        ./create-coreos-vdi -d /data/VirtualBox/Templates 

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

        wget https://raw.github.com/flatcar/scripts/main/contrib/create-basic-configdrive

   2.2 Make it executable
 
        chmod +x create-basic-configdrive

   2.3 Create de config-drive with your ssh key inside the image

        ./create-basic-configdrive -H my_vm01 -S ~/.ssh/id_rsa.pub

   2.4 Result

_**An ISO file named my_vm01.iso will be created that will configure a virtual machine to accept your SSH key and set its name to my_vm01.**_


### Deploying a new virtual machine on VirtualBox 

****Use the built image as the base image. Clone that image for each new virtual machine and set the desired disk size.****


1. For VM1

        VBoxManage clonehd /data/VirtualBox/Templates/flatcar_production_3975.2.1.vdi my_vm01.vdi

   1.1 Resize virtual disk to 20 GB

        VBoxManage modifyhd my_vm01.vdi --resize 20480


2. For VM2

        VBoxManage clonehd /data/VirtualBox/Templates/flatcar_production_3975.2.1.vdi my_vm02.vdi

   2.1 Resize virtual disk to 20 GB

       VBoxManage modifyhd my_vm02.vdi --resize 20480


3. For VM3

       VBoxManage clonehd /data/VirtualBox/Templates/flatcar_production_3975.2.1.vdi my_vm03.vdi

   3.1 Resize virtual disk to 20 GB

       VBoxManage modifyhd my_vm03.vdi --resize 20480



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

        ssh core@localhost -p2222


## Deploy Kubernetes using kubespray


### Clone kubespray repository

        git clone https://github.com/kubernetes-sigs/kubespray.git

:+1: In this case the kubernetes version that we will be using will **1.29.5** because of the flatcar version which is **3975.21** that uses **containerd-1.17.17** https://www.flatcar.org/releases

        cd kubespray

### Install Ansible on RHEL based systems

        sudo yum -y install epel-release
        sudo yum -y install python39 python39-pip

### Install requirements

        sudo pip install -r requirements.txt
   
   
      ansible [core 2.16.11]

        config file = /home/charlesz/Documents/GIT/kubespray/ansible.cfg

        configured module search path = ['/home/charlesz/Documents/GIT/kubespray/library']

        ansible python module location = /usr/lib/python3.12/site-packages/ansible

        ansible collection location = /home/charlesz/.ansible/collections:/usr/share/ansible/collections

        executable location = /usr/bin/ansible

        python version = 3.12.6 (main, Sep  9 2024, 00:00:00) [GCC 14.2.1 20240801 (Red Hat 14.2.1-1)] (/usr/bin/python3)

        jinja version = 3.1.4

        libyaml = True
   

### Copy sample inventory to your desired file that will contain server ips / hostnames.

        cp -rfp inventory/sample inventory/k8scluster

        $ vim inventory/k8scluster/inventory.ini
        # Configure 'ip' variable to bind kubernetes services on a
        # ## different ip than the default iface
        # ## We should set etcd_member_name for etcd cluster. The node that is not a etcd member do not need to set the value, or can set the      empty string value.
        [all]
        master01  ansible_host=192.168.1.154  etcd_member_name=etcd1 ansible_user=core
        node01  ansible_host=192.168.1.155  etcd_member_name= ansible_user=core
        node02  ansible_host=192.168.1.156  etcd_member_name= ansible_user=core

        [kube_control_plane]
        master01

        [etcd]
        master01

        [kube_node]
        node02
        node01

        [calico_rr]

        [k8s_cluster:children]
        kube_control_plane
        kube_node


:+1:  For Flatcar Linux we need to set binaries directory to **/opt/bin**

        $ vim inventory/k8scluster/group_vars/all/all.yml
        bin_dir: /opt/bin

### For Flatcar Linux we need to set binaries directory to /opt/bin

        ansible-playbook -i inventory/k8scluster/inventory.ini  --become --become-user=root cluster.yml -e '{"ansible_interpreter_python_fallback":["/opt/bin/pypy3/bin/python"]}'


### Result

        PLAY RECAP *********************************************************************************************************************************************************************************
        master01                   : ok=580  changed=39   unreachable=0    failed=0    skipped=1121 rescued=0    ignored=2   
        node01                     : ok=381  changed=21   unreachable=0    failed=0    skipped=678  rescued=0    ignored=2   
        node02                     : ok=381  changed=21   unreachable=0    failed=0    skipped=682  rescued=0    ignored=2   

        Wednesday 02 October 2024  07:44:24 -0400 (0:00:00.419)       0:23:39.452 ***** 
        =============================================================================== 
        download : Download_file | Download item ------------------------------------------------------------------------------------------------------------------------------------------- 61.44s
        /home/charlesz/Documents/GIT/kubespray/roles/download/tasks/download_file.yml:58 ----------------------------------------------------------------------------------------------------------
        container-engine/containerd : Download_file | Download item ------------------------------------------------------------------------------------------------------------------------ 57.50s
        /home/charlesz/Documents/GIT/kubespray/roles/download/tasks/download_file.yml:58 ----------------------------------------------------------------------------------------------------------
        download : Download_file | Download item ------------------------------------------------------------------------------------------------------------------------------------------- 47.97s
        /home/charlesz/Documents/GIT/kubespray/roles/download/tasks/download_file.yml:58 ----------------------------------------------------------------------------------------------------------
        download : Download_file | Download item ------------------------------------------------------------------------------------------------------------------------------------------- 44.01s
        /home/charlesz/Documents/GIT/kubespray/roles/download/tasks/download_file.yml:58 ----------------------------------------------------------------------------------------------------------
        container-engine/crictl : Download_file | Download item ---------------------------------------------------------------------------------------------------------------------------- 41.98s
        /home/charlesz/Documents/GIT/kubespray/roles/download/tasks/download_file.yml:58 ----------------------------------------------------------------------------------------------------------
        download : Download_file | Download item ------------------------------------------------------------------------------------------------------------------------------------------- 36.49s
        /home/charlesz/Documents/GIT/kubespray/roles/download/tasks/download_file.yml:58 ----------------------------------------------------------------------------------------------------------
        container-engine/runc : Download_file | Download item ------------------------------------------------------------------------------------------------------------------------------ 35.96s
        /home/charlesz/Documents/GIT/kubespray/roles/download/tasks/download_file.yml:58 ----------------------------------------------------------------------------------------------------------
        container-engine/nerdctl : Download_file | Download item --------------------------------------------------------------------------------------------------------------------------- 32.82s
        /home/charlesz/Documents/GIT/kubespray/roles/download/tasks/download_file.yml:58 ----------------------------------------------------------------------------------------------------------
        bootstrap-os : Create remote_tmp for it is used by another module ------------------------------------------------------------------------------------------------------------------ 30.92s
        /home/charlesz/Documents/GIT/kubespray/roles/bootstrap-os/tasks/main.yml:35 ---------------------------------------------------------------------------------------------------------------
        kubernetes-apps/ansible : Kubernetes Apps | Lay Down CoreDNS templates ------------------------------------------------------------------------------------------------------------- 24.57s
        /home/charlesz/Documents/GIT/kubespray/roles/kubernetes-apps/ansible/tasks/coredns.yml:2 --------------------------------------------------------------------------------------------------
        download : Download_file | Download item ------------------------------------------------------------------------------------------------------------------------------------------- 24.19s
        /home/charlesz/Documents/GIT/kubespray/roles/download/tasks/download_file.yml:58 ----------------------------------------------------------------------------------------------------------
        kubernetes/kubeadm : Restart all kube-proxy pods to ensure that they load the new configmap ---------------------------------------------------------------------------------------- 23.65s
        /home/charlesz/Documents/GIT/kubespray/roles/kubernetes/kubeadm/tasks/main.yml:204 --------------------------------------------------------------------------------------------------------
        kubernetes-apps/ansible : Kubernetes Apps | Start Resources ------------------------------------------------------------------------------------------------------------------------ 21.67s
        /home/charlesz/Documents/GIT/kubespray/roles/kubernetes-apps/ansible/tasks/main.yml:30 ----------------------------------------------------------------------------------------------------
        container-engine/containerd : Containerd | Unpack containerd archive --------------------------------------------------------------------------------------------------------------- 20.06s
        /home/charlesz/Documents/GIT/kubespray/roles/container-engine/containerd/tasks/main.yml:34 ------------------------------------------------------------------------------------------------
        network_plugin/cni : CNI | Copy cni plugins ---------------------------------------------------------------------------------------------------------------------------------------- 19.78s
        /home/charlesz/Documents/GIT/kubespray/roles/network_plugin/cni/tasks/main.yml:10 ---------------------------------------------------------------------------------------------------------
        network_plugin/calico : Calico | Copy calicoctl binary from download dir ----------------------------------------------------------------------------------------------------------- 19.27s
        /home/charlesz/Documents/GIT/kubespray/roles/network_plugin/calico/tasks/install.yml:12 ---------------------------------------------------------------------------------------------------
        download : Download_file | Download item ------------------------------------------------------------------------------------------------------------------------------------------- 18.38s
        /home/charlesz/Documents/GIT/kubespray/roles/download/tasks/download_file.yml:58 ----------------------------------------------------------------------------------------------------------
        container-engine/crictl : Copy crictl binary from download dir --------------------------------------------------------------------------------------------------------------------- 14.29s
        /home/charlesz/Documents/GIT/kubespray/roles/container-engine/crictl/tasks/crictl.yml:14 --------------------------------------------------------------------------------------------------
        network_plugin/calico : Calico | Create calico manifests --------------------------------------------------------------------------------------------------------------------------- 13.07s
        /home/charlesz/Documents/GIT/kubespray/roles/network_plugin/calico/tasks/install.yml:371 --------------------------------------------------------------------------------------------------
        container-engine/crictl : Extract_file | Unpacking archive ------------------------------------------------------------------------------------------------------------------------- 11.14s
        /home/charlesz/Documents/GIT/kubespray/roles/download/tasks/extract_file.yml:2 ------------------------------------------------------------------------------------------------------------



### Login to one of the ckuster machines


        $ ssh core@192.168.1.154
          The authenticity of host '192.168.1.154 (192.168.1.154)' can't be established.
          ED25519 key fingerprint is SHA256:LgZMHuqoI4TdypWAhnTkMHZ3ejMuXUnn4oaQQ+GvLeE.
          This host key is known by the following other names/addresses:
               ~/.ssh/known_hosts:20: master01
          Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
          Warning: Permanently added '192.168.1.154' (ED25519) to the list of known hosts.
          Last login: Wed Oct  2 11:21:28 UTC 2024 from 192.168.1.145 on pts/2
          Flatcar Container Linux by Kinvolk stable 3975.2.1
          Failed Units: 1
            user-configdrive.service
          core@master01 ~ $ 

### On the master / control plane node(s) the API server should be bound on port 6443

        core@master01 ~ $ ss -tunelp | grep 6443
        tcp   LISTEN 0      4096                                   *:6443             *:*    ino:12620 sk:15 cgroup:/kubepods.slice/kubepods- burstable.slice/kubepods-burstable-pod90b4f4fdab3cd95b5c5881e0ff2e5a1b.slice/cri-containerd-8f380291351a34830005a01c20a7c90eb80d87f8f10114d6b8fd4330ebfffa67.scope v6only:0 <->


### Listing containers with crictl command


        core@master01 ~ $ sudo crictl ps
        CONTAINER           IMAGE               CREATED             STATE               NAME                      ATTEMPT             POD ID              POD
        5398eae7c59e3       e579eb50f57be       2 hours ago         Running             kube-scheduler            10                  ac77b6a0c764d       kube-scheduler-master01
        426a06d910dcd       2242ad7f7c41a       2 hours ago         Running             kube-controller-manager   12                  cf5f1fb566276       kube-controller-manager-master01
        67f066efb170e       b6d1a4be0743f       3 hours ago         Running             autoscaler                1                   0d4de8c73538e       dns-autoscaler-6f4b597d8c-fnn8f
        4dc5f27883077       5c6ffd2b2a1d0       3 hours ago         Running             calico-node               1                   1f89e33a053a2       calico-node-t2ngp
        aa7151ced805c       cbb01a7bd410d       3 hours ago         Running             coredns                   1                   bb16e502928ac       coredns-69db55dd76-xvrdk
        1ce2b5e1404ee       59d295ba73230       3 hours ago         Running             node-cache                2                   ebabb5029c13c       nodelocaldns-zvqvd
        48c782509742e       2019bbea5542a       3 hours ago         Running             kube-proxy                1                   7403a60393f56       kube-proxy-zl8jl
        8f380291351a3       b36112597a5f1       3 hours ago         Running             kube-apiserver            1                   b501e9dc0cd66       kube-apiserver-master01


### Copy kubeconfig file

        core@master01 ~ $ ls /etc/kubernetes/admin.conf

#### Create ~/.kube directory and copy the file.

        core@master01 ~ $ mkdir -p ~/.kube

        core@master01 ~ $ sudo cp /etc/kubernetes/admin.conf ~/.kube/config 

        core@master01 ~ $ sudo chown core:core ~/.kube/config

#### You should be able to query your cluster using kubectl command line tool.

        core@master01 ~ $ kubectl  get nodes -o wide
        NAME       STATUS   ROLES           AGE   VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE                                             KERNEL-VERSION   CONTAINER-RUNTIME
        master01   Ready    control-plane   47h   v1.29.5   192.168.1.154   <none>        Flatcar Container Linux by Kinvolk 3975.2.1 (Oklo)   6.6.48-flatcar   containerd://1.7.16
        node01     Ready    <none>          47h   v1.29.5   192.168.1.155   <none>        Flatcar Container Linux by Kinvolk 3975.2.1 (Oklo)   6.6.48-flatcar   containerd://1.7.16
        node02     Ready    <none>          47h   v1.29.5   192.168.1.156   <none>        Flatcar Container Linux by Kinvolk 3975.2.1 (Oklo)   6.6.48-flatcar   containerd://1.7.16


#### Copy kubeconfig file on the management server
From the management server

        $ mkdir -p ~/.kube

        $ scp core@master01:~/.kube/config .
          config                                                                                                                                                   100% 5661     2.6MB/s   00:00

        $ mv config ~/.kube/

#### Change the IP address in the config file

        $ sed -i -e 's/127\.0\.0\.1/192\.168\.1\.145/g' config


        $ kubectl get nodes -o wide
        NAME       STATUS   ROLES           AGE   VERSION   INTERNAL-IP     EXTERNAL-IP   OS-IMAGE                                             KERNEL-VERSION   CONTAINER-RUNTIME
        master01   Ready    control-plane   47h   v1.29.5   192.168.1.154   <none>        Flatcar Container Linux by Kinvolk 3975.2.1 (Oklo)   6.6.48-flatcar   containerd://1.7.16
        node01     Ready    <none>          47h   v1.29.5   192.168.1.155   <none>        Flatcar Container Linux by Kinvolk 3975.2.1 (Oklo)   6.6.48-flatcar   containerd://1.7.16
        node02     Ready    <none>          47h   v1.29.5   192.168.1.156   <none>        Flatcar Container Linux by Kinvolk 3975.2.1 (Oklo)   6.6.48-flatcar   containerd://1.7.16




