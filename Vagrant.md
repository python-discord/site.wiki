A short list of helpful commands to clean up vagrant boxes and general house-keeping

#### List machines

List all your currently created virtual machines
```
$ vagrant global-status
        id       name      provider   state    directory
        -----------------------------------------------------------
        32c8db5  box01 virtualbox poweroff /home/user/git/project01
        336b754  box02 virtualbox running  /home/user/git/project02
        395d4c0  box03 virtualbox poweroff /home/user/git/project03
        8ea6f08  box04 virtualbox poweroff /home/user/git/project04
        2b29a8a  box05 virtualbox poweroff /home/user/git/project05
        1abab12  box06 virtualbox poweroff /home/user/git/project06
```

#### Delete machines

Delete machines you no longer care about with `vagrant destroy -f <id>`

```
$ vagrant destroy -f 395d4c0
        ==> gitlab: Destroying VM and associated drives...
```

#### List the virtual machines images download
```
$ vagrant box list
        ubuntu/xenial64 (virtualbox, 20171221.0.0)
        ubuntu/xenial64 (virtualbox, 20180126.0.0)
```

#### Download the latest image

Go to a project directory containing a `Vagrantfile` with a reference to the image you want to update.

Then run the command `vagrant box update` to update the image

```
$ vagrant box update
        ==> testbox: Checking for updates to 'ubuntu/xenial64'
            testbox: Latest installed version: 20180126.0.0
            testbox: Version constraints:
            testbox: Provider: virtualbox
        ==> testbox: Updating 'ubuntu/xenial64' with provider 'virtualbox' from version
        ==> testbox: '20180126.0.0' to '20180224.0.0'...
        ==> testbox: Loading metadata for box 'https://vagrantcloud.com/ubuntu/xenial64'
        ==> testbox: Adding box 'ubuntu/xenial64' (v20180224.0.0) for provider: virtualbox
            testbox: Downloading: https://vagrantcloud.com/ubuntu/boxes/xenial64/versions/20180224.0.0/providers/virtualbox.box
            testbox: Progress: 100% (Rate: 2875k/s, Estimated time remaining: --:--:--)
        ==> testbox: Successfully added box 'ubuntu/xenial64' (v20180224.0.0) for 'virtualbox'!
```

#### Delete outdated images

Get rid of the old images that aren't in use

```
$ vagrant box prune
        The following boxes will be kept...
        ubuntu/xenial64 (virtualbox, 20180224.0.0)

        Checking for older boxes...
        Removing box 'ubuntu/xenial64' (v20171221.0.0) with provider 'virtualbox'...
```
