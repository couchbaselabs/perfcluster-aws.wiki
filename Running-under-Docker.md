
## Install Docker

See [Docker installation documentation](https://docs.docker.com/installation/)

## Start a container

```shell
$ docker run -ti tleyden5iwx/sync-gateway-tests /bin/bash
```

The rest of the commands should be run **inside** the container created in the previous step.

## Clone Repo

```
$ cd /opt
$ git clone https://github.com/couchbaselabs/perfcluster-aws.git
```

## Copy SSH key from Host -> Container

In order to be able to ssh from your container into any of the hosts on AWS using public key auth, which is required to run most of the ansible commands, you will need to have an ssh keypair in your container that corresponds to your registered AWS key.   This assumes that ssh keypair is on your host in `~/.ssh/id_rsa` .

## SSH keys

### Method 1: Copy your key inside the docker container

Assume that in your container, you already have these keys:

```
[root@87ff5502835a .ssh]# ls -alh /root/.ssh
total 28K
drwx------ 2 root root 4.0K Nov  5 19:53 .
dr-xr-x--- 6 root root 4.0K Nov  5 19:31 ..
-rw------- 1 root root 1.7K Nov  5 18:56 id_rsa
-rw-r--r-- 1 root root  399 Nov  5 18:56 id_rsa.pub
-rw-r--r-- 1 root root 1.7K Nov  5 19:40 known_hosts
```

Use `docker cp` or any other method to copy your keys inside your container.  Assuming your aws keypair is named `tleyden`, you would want to name your ssh keys similarly, and so would end up with:

```
[root@87ff5502835a .ssh]# ls -alh /root/.ssh
total 28K
drwx------ 2 root root 4.0K Nov  5 19:53 .
dr-xr-x--- 6 root root 4.0K Nov  5 19:31 ..
-rw------- 1 root root 1.7K Nov  5 18:56 id_rsa
-rw-r--r-- 1 root root  399 Nov  5 18:56 id_rsa.pub
-rw------- 1 root root 1.7K Nov  5 19:52 id_rsa_tleyden
-rw-r--r-- 1 root root  401 Nov  5 19:53 id_rsa_tleyden.pub
-rw-r--r-- 1 root root 1.7K Nov  5 19:40 known_hosts
```

Now, you have to tell your ssh client to use that key with these steps:

```
$ ssh-agent
$ ssh-add id_rsa_tleyden
$ eval "$(ssh-agent)"
$ ssh-add id_rsa_tleyden
```

### Method 2: Generate a new key inside docker container and authorize key on all AWS instances

Lets say you have a key on your osx workstation called you_id_rsa_osx, and you’ve created a docker container and inside your docker container you’ve created a second key, called you_id_rsa_docker.  You started the cluster on your OSX workstation, and used the you_id_rsa_osx as the key in the aws cloudformation settings.  

but since you want to also be able to connect to your cluster from inside the docker container, you need to get the you_id_rsa_docker into all of the aws instances.  The way you can do that is:

* Save you_id_rsa_docker somewhere on your osx workstation
* Update the `putkey.yml` file to point to the you_id_rsa_docker file
* `ansible-playbook -l $KEYNAME putkey.yml`

## Verify SSH key

Verify by finding one of the hostnames and running the following command inside your docker container:

```
$ cd ansible/playbooks
$ ansible ec2-54-237-94-9.compute-1.amazonaws.com -i inventory -m ping -u centos
``` 

(replacing ec2-54.. with actual hostname)

## Continue README

Follow the steps in the rest of the [README](https://github.com/couchbaselabs/perfcluster-aws/blob/master/README.md), except for the **Python Dependencies** section, which is no longer needed.

