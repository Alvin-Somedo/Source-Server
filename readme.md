UTILIZEI DEBIAN NO WSL PARA COMPILAR

chmod 777 setrules.sh
chmod 777 gfaction/operations/opgen.pl;
chmod 777 rpcgen
chmod 777 rpc/xmlcoder.pl

install libxml-dom-perl
install libxml2-dev:i386
install libssl-dev:i386
install libpcre3-dev:i386
install libssl1.0-dev:i386

First time Build:
make configure

Afterwards:
make

To copy binaries to server folder
1. edit install target path as desired, defaults to /pwserver
2. run make install 


# SourceServer174

Game server source code for private server development.

## Components

- **cnet/** - Network daemons (gauthd, gamedbd, gdeliveryd, etc.)
- **cgame/** - Game server (gs)
- **cskill/** - Skill system
- **share/** - Shared resources and tools

## Building

### Prerequisites

```bash
# Install required dependencies (32-bit development environment)
sudo apt-get install gcc-multilib g++-multilib libmysqlclient-dev:i386 \
                     libssl-dev:i386 libdb-dev:i386 ant libxml-dom-perl
```

### Build Instructions

1. Clean previous builds:

   ```bash
   ./build.sh clean
   ```

2. Configure the build:

   ```bash
   ./build.sh configure
   ```

3. Build all components:

   ```bash
   ./build_new.sh
   ```

Note: The build uses `-j1` to avoid overloading the system. Build order is important as components depend on each other.

## Binary Outputs

After successful compilation, the following binaries will be created:

- `cnet/gauthd/gauthd` - Authentication server
- `cnet/gamedbd/gamedbd` - Game database server
- `cnet/gdeliveryd/gdeliveryd` - Delivery server
- `cnet/gfaction/gfactiond` - Faction server
- `cnet/uniquenamed/uniquenamed` - Unique name service
- `cnet/glinkd/glinkd` - Link server
- `cgame/gs/gs` - Game server

## Notes

- All backdoor code has been removed
- License checks have been disabled
- This is a 32-bit build environment
