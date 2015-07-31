The simplest way to install `domdb` is with Vagrant and a supporting virtual machine environment such as VirtualBox.

After installing Vagrant and VirtualBox, clone the `domdb` repository. In the directory containing the `Vagrantfile`, run the command

```
vagrant up
```

and wait while Vagrant installs the software. Once it does, you can use the command-line interface by logging into your virtual machine (using ssh on Linux or Mac, and a tool such as PuTTY on Windows). The default username is `vagrant` and the default password is `vagrant`. Once logged in, you can run the command-line interface by typing these commands:

```
cd /vagrant
python cli.py
```