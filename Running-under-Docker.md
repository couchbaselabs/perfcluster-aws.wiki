
## Install Docker

See [Docker installation documentation](https://docs.docker.com/installation/)

## Start a container

```shell
$ docker run -ti tleyden5iwx/perfcluster-aws /bin/bash
```

You should now see a new prompt: 

```shell
root@c1c1403499c3:/#
```

## Copy your ssh keys into the container

I did the following, despite feeling a bit clunky.  There's probably a better way:

* Inside the container, run `ssh-keygen`
* Overwrite the contents of the following files with the actual keys from your workstation
    * `/root/.ssh/id_rsa`
    * `/root/.ssh/id_rsa.pub` 

## Modify the ansible.cfg

For whatever reason, the default ssh transport does not seem to work.  I ended up getting errors such as [these](https://gist.github.com/tleyden/6a40b3e2a34b285358c1).

To use the paramiko ssh library, add this line to `/root/perfcluster-aws/ansible/playbooks/ansible.cfg`:

```
transport = paramiko
```

under the `host_key_checking = False` line.

## Continue README

Follow the steps in the rest of the [README](https://github.com/couchbaselabs/perfcluster-aws/blob/master/README.md), except for the **Install Prerequisites** section, which is no longer needed.