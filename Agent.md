## Agent

Riverside uses Golang agents deployed on internal network hosts to collect traffic. All agent logging will be saved in an `agent.log` file in the `riverside/agent` folder. __The only dependencies needed for the agent if using the pre-compiled binaries are located in the "DPI Dependencies" section, and this only applies for Linux agents.__

### Configuration

The agent reads from `agent.yml`, and if one does not already exist, it will be created when the agent is first run. An example is included in this repository as `agent.yml.example`.

If you would like to compile the binaries natively, please follow the below instructions depending on the OS.

The `agent` has the following commands with accompanying options when running:

```sh
./agent -h
Local traffic capture agent

Usage:
  agent [command]

Available Commands:
  config      Show configuration settings
  help        Help about any command
  listen      Listen for traffic
  ping        Test connectivity to collection server

Flags:
  -d, --debug                    Turn debug mode on
  -h, --help                     help for agent
  -p, --operatingSystem string   Force operating system for debugging purposes
  -s, --serverAddress string     Server to connect to
  -v, --version                  version for agent

Use "agent [command] --help" for more information about a command.
```

As a note, I listen listen on all interfaces by default, but if you uncomment this line, you will only listen on the primary interfaces.

```go
// This was removes virtual, docker, and loopback interfaces.
if strings.HasPrefix(interfaceName, "veth") || strings.HasPrefix(interfaceName, "docker") || strings.HasPrefix(interfaceName, "lo") || strings.HasPrefix(interfaceName, "vmnet") || strings.HasPrefix(interfaceName, "br-") {
 // Ignore virtual, docker, and loopback interfaces
 continue
}
```

### Linux

There are some dependencies that will be required to compile the agent natively on your host.

#### Host Dependencies

```sh
sudo apt update
sudo apt install build-essential libpcap-dev curl
```

Install the following two `go` packages and export your `GOPATH`:

```sh
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
export PATH="$PATH:$(go env GOPATH)/bin"
```

Add this line to your `bashrc` file:

```sh
export PATH="$PATH:$(go env GOPATH)/bin"
```

#### DPI Dependencies

I use the [go-dpi library](https://github.com/mushorg/go-dpi/wiki/Installation-guide) for this project on top of [gopacket](https://github.com/google/gopacket). Currently, DPI is only supported for Linux agents. **These dependencies will need to be run as root and will still need to be downloaded even if using the pre-compiled binaries.**

```sh
sudo bash

curl -1sLf 'https://dl.cloudsmith.io/public/wand/libwandio/cfg/setup/bash.deb.sh' | bash
curl -1sLf 'https://dl.cloudsmith.io/public/wand/libwandder/cfg/setup/bash.deb.sh' | bash
curl -1sLf 'https://dl.cloudsmith.io/public/wand/libtrace/cfg/setup/bash.deb.sh' | bash
curl -1sLf 'https://dl.cloudsmith.io/public/wand/libflowmanager/cfg/setup/bash.deb.sh' | bash
curl -1sLf 'https://dl.cloudsmith.io/public/wand/libprotoident/cfg/setup/bash.deb.sh' | bash

sudo apt update
sudo apt install -y liblinear4 liblinear-dev libtrace4-dev libtrace4 autoconf libtool git make build-essential
git clone --branch 3.2-stable https://github.com/ntop/nDPI/ /tmp/nDPI
cd /tmp/nDPI && ./autogen.sh && ./configure && make && make install && cd -

git clone https://github.com/LibtraceTeam/libflowmanager /opt/libflowmanager
cd /opt/libflowmanager
./bootstrap.sh
./configure
make
make install

git clone https://github.com/LibtraceTeam/libprotoident /opt/libprotoident
cd /opt/libprotoident
./bootstrap.sh
./configure
make
make install
```

**UPDATE: A NEW VERSION OF THE LIBTRACE LIBRARY REQUIRES THE FOLLOWING CHANGE FOR THE LIBPROTOIDENT DEPENDENCY.**

1. Use `ldd ./agent` to see what libraries it is missing. It should list `==> not found`  for .so shared object files that it is still looking for.
2. Use the `locate` command to find the file on the filesystem. As an example, if you see:

```sh
libtrace.so.4 ==> not found
```

Then search for just the "root" of that file like so:

```
locate libtrace.so
```

If you don't have the `locate` command, you can install it like so:

```
sudo apt install mlocate
```

And then update the local cache with:

```
sudo updatedb
```

Then you can run `locate` with any filename across your filesystem. If you find one like `libtrace.so.7`, copy it in the the directory that it is looking for other libraries, with the filename that it should expect. As an example:

```
sudo cp /usr/lib/x86_64-linux-gnu/libtrace.so.7 /lib/x86_64-linux-gnu/libtrace.so.4
```

When `ldd ./agent` is able to see all the locations of the shared libraries, `./agent` should run. Don't forget you need to use `-d` to see any error messages, if it seems to stop running. You will need sudo permissions to listen.

```
sudo ./agent listen -s 127.0.0.1:1533
```

When building from source, you will also need to include the specific header file for the `liblinear` dependency:

```go
CGO_CFLAGS="-I/usr/include/liblinear" go build
```

#### Building & Running

To build the agent on a Linux host, navigate to `riverside/agent` and run the following line:

```sh
go build
```

Use the below syntax to run the agent and listen on a Linux host's network interfaces, where `-s` specifies the server IP and port.

```sh
sudo ./agent listen -s localhost:1533
```

You will need root privileges to run the agent as it needs permission to capture traffic on the host interfaces. To see any possible error messages, run the agent with debug mode:

```sh
sudo ./agent listen -s localhost:1533 -d
```

### Windows

The Windows agent does not support DPI at this moment in time but does require some additional dependencies before it will compile.

#### Dependencies

For installing `protoc` command on Windows, download the Windows binary [here](https://github.com/protocolbuffers/protobuf/releases/tag/v3.20.1). Then add the binary to your PATH environment variable.

To compile the protocol buffer file using `protoc`: 

```sh
protoc --go_out=. --go_opt=paths=source_relative --go-grpc_out=. --go-grpc_opt=paths=source_relative viz.proto
```

#### Building & Running

To build the agent on a Windows host, navigate to `riverside\agent` and run the following line:

```sh
GOOS=windows GOARCH=amd64 go build
```

Use the below syntax to run the agent and listen on a Windows host's network interfaces, where `-s` specifies the server IP and port.

```sh
./agent listen -s localhost:1533
```

To run the agent on Windows, you will need administrator privileges to capture traffic on the host interfaces.