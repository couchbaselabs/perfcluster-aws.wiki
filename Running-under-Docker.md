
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

## Refresh code

```
$ cd ~/perfcluster-aws
$ git pull
```

## Copy your ssh keys into the container

There's probably a better way:

* Inside the container, run `ssh-keygen`
* Download the `~/.ssh/id_rsa.pub` file locally to `~/Desktop/docker_id_rsa.pub`
* Save this into a playbook called putkey.yml:

```
---
- hosts: tag_Type_syncgateway:tag_Type_gateload:tag_Type_couchbaseserver
  remote_user: centos
  tasks:
    - authorized_key: user=centos key="{{ lookup('file', '~/Desktop/docker_id_rsa.pub') }}"
```
* Run `ansible-playbook -l $KEYNAME putkey.yml`

## Verify SSH key

Verify by finding one of the hostnames and running 

```
ansible ec2-54-237-94-9.compute-1.amazonaws.com -i inventory -m ping -u centos
``` 

(replacing ec2-54.. with actual hostname)

## Continue README

Follow the steps in the rest of the [README](https://github.com/couchbaselabs/perfcluster-aws/blob/master/README.md), except for the **Python Dependencies** section, which is no longer needed.

## Known issues

* [ControlPersist + CoreOS issue](https://github.com/coreos/bugs/issues/376)