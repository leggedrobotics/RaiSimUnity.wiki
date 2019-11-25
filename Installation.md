# RaiSimUnity builds

You can download the latest builds of RaiSimUnity for Linux (tested on Ubuntu 18.04) on [Release page](https://github.com/leggedrobotics/RaiSimUnity/releases). 

# Getting source codes

If you want to edit and build RaiSimUnity by your own, you can get source code as follows:

## Prerequisite 

1. Install [git](https://git-scm.com/) by 

```sh 
$ sudo apt install git 
```

2. Install [git-lfs](https://git-lfs.github.com/).

```sh
$ curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash
$ sudo apt-get install git-lfs
```

## Downloading source

1. Download source and resource files via git and git-lfs. 

```sh 
$ git clone https://github.com/eastskykang/RaiSimUnity.git
$ cd RaiSimUnity
$ git lfs pull origin
```

2. Check every resources are properly downloaded by git-lfs. You should see texture JPEG files properly in ```Assets/Resources/texture/cc0/``` directory.
 