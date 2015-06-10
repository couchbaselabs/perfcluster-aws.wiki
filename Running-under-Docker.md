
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

I did the following, despite feeling a bit clunky.  There's probably a better way:

* Inside the container, run `ssh-keygen`
* Overwrite the contents of the following files with the actual keys from your workstation
    * `/root/.ssh/id_rsa`
    * `/root/.ssh/id_rsa.pub` 

## Continue README

Follow the steps in the rest of the [README](https://github.com/couchbaselabs/perfcluster-aws/blob/master/README.md), except for the **Python Dependencies** section, which is no longer needed.

## Known issues

* [ControlPersist + CoreOS issue](https://github.com/coreos/bugs/issues/376)