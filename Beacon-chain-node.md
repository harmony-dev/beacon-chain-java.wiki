TBD

## Installation guide

### Prerequisites
To run a node you need to install Java 8 or later. There are many guidelines in Internet, even the [official one](https://java.com/en/download/help/download_options.xml), from Oracle.

### Build from sources
Clone the repo and execute build command:
```bash
git clone --v0.2.0 https://github.com/harmony-dev/beacon-chain-java.git
cd beacon-chain-java
./gradlew clean build -x test
```
Unpack the distribution:
```bash
unzip start/node/build/distributions/node-0.2.0.zip
```
Use default config to check it out:
```bash
cd node-0.2.0/bin
./node default --validators=0-15
```