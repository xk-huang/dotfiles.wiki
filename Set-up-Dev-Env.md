## Prepare Account

### Create SSH key
First, you need to create your own ssh key on you local machine (like the one you are using, not the server located somewhere you do not know).

Here is a small test, if you do not know what is `~/.ssh/id_rsa.pub` or `~/.ssh/id_ed25519.pub`,
you will need to first read this [tutorial from Github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) (Or any other tutorials you like, just search ssh, server, deep learning). 
It will guide your through the process of generating keys, upload keys, and connect server with ssh. Or you can search the Internet.

(Note that I usually do not set `passphrase` when creating the ssh key.)

If you have known the concept already, I have prepared the commands for you:

```shell
# Create a pair of ssh keys
ssh-keygen -t ed25519 -C ANY_STING 
# Hit [enter] all the way down, as I usually do not set the `passphrase`.
# -C ANY_STING, is typically your email.
# -f ./id_ed25519, to specify key path if you do not want to save in the default path `~/.ssh/`.

# This will show your public key, copy it down for later usage.
ssh-keygen -y -f ~/.ssh/id_ed25519
# Or just open the file `~/.ssh/id_ed25519.pub`
```

### Create account on the remote server

After accessing the remote cluster, we need to create our own accounts:

1. First, run `sudo -i` to enter the root mode.

2. Then, edit the script below, add `PASSWORD` to whatever you like, add `USER_NAME`, and add `SSH_PUB_KEY`.
    - Note that you can access your **local** ssh key by open the `~/.ssh/id_*.pub` file (Check the end of [Create SSH key](https://github.com/xk-huang/dotfiles/wiki/Set-up-Dev-Env/_edit#create-ssh-key).
    - An example, `PASSWORD=My_eVERY_H@Rd_P@33W0rd`, `USER_NAME=monkey`, `SSH_PUB_KEY='ssh-ed25519 ??? true_monkey@gmail.com'`.

```shell
PASSWORD=
USER_NAME=
SSH_PUB_KEY=

useradd $USER_NAME -ms /bin/bash

echo "${USER_NAME}:${PASSWORD}" | chpasswd

docker
if [[ $? == 0 ]]; then
    echo "Has docker"
    usermod -aG docker $USER_NAME
else
    echo "No docker"
fi
# usermod -aG sudo $USER_NAME

su $USER_NAME
mkdir $HOME/.ssh -p
touch $HOME/.ssh/authorized_keys
echo "$SSH_PUB_KEY" >> $HOME/.ssh/authorized_keys
chmod 700 $HOME/.ssh/
chmod 600 $HOME/.ssh/authorized_keys
```