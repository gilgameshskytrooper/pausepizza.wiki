To install on Ubuntu 16.04, you can either run the executables and provided under [releases](https://github.com/gilgameshskytrooper/pausepizza/releases), or install from source (downloading the executables and throwing them in `rc.local` is the easiest method).

# Install Executables
Go to [the releases page](https://github.com/gilgameshskytrooper/pausepizza/releases) of this project and download the most recent release.

In Cmomand line,
```
cd path_you_want_to_install_pausepizza_backends
wget https://github.com/gilgameshskytrooper/pausepizza/releases/download/v1.0.0/pausepizza.v1.0.0.zip
unzip pausepizza.v1.0.0.zip
```

Then, open up your favorite editor in `sudo`, and add the following lines at the end.
```
/pausepizza_backends/customer_web_server &
/pausepizza_backends/kitchen_web_server &
```

# Install from Source

## Install Pre-requisites
In order to build from source, you will need to set up a golang environment.

Download recent version of Golang.
```
sudo add-apt-repository ppa:longsleep/golang-backports
sudo apt-get update
sudo apt-get install golang-go
```

(Add the longsleep/golang-backports private package archive to the apt package manager, update the apt package manager so it finds the most recent version of golang, and install golang.)

Then you need to define the `$GOPATH` shell environment so that you can start using Go to build programs. Paste the following into `~/.profile` (for Bash, or find out how to do the equivalent if you are using a different shell)
```
export GOPATH=/home/[username]/go
export PATH=$PATH:$(go env GOPATH)/bin
```

After adding the above lines, you will need to source the environment file.
```
source ~/.profile
```

Download using Go tools

```
go get -u github.com/gilgameshskytrooper/pausepizza.git
cd $GOPATH/src/github.com/gilgameshskytrooper/pausepizza/src/customer_web_server
go get ./...
cd $GOPATH/src/github.com/gilgameshskytrooper/pausepizza/src/kitchen_web_server
go get ./...
```

At this point, the program probably WILL NOT work.

The reason being the `auth/list.json`, `superadmin/list.json`, and `kitchen_web_server/auth/email.go` files are missing.

However, all of these files will have examples in the directories `assets/v5/auth/`, `assets/v5/superadmin/`, and `src/kitchen_web_server/auth/` respectively.

After fixing these files, you will be able to build them as follows:
```
cd $GOPATH/src/github.com/gilgameshskytrooper/pausepizza/
./buildprograms
```

Then add to `/etc/rc.local` in order to start these programs at boot automatically.

```
cd /home/[username]/go/src/github.com/gilgameshskytrooper/pausepizza/customer_web_server &
cd /home/[username]/go/src/github.com/gilgameshskytrooper/pausepizza/kitchen_web_server &
```
