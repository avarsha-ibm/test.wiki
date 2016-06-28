
# Building Apache Mesos
Apache Mesos 0.28.0 has been successfully built and tested on Linux on z Systems. The following instructions can be used for RHEL 7, SLES 12(SP1) and Ubuntu 16.04.

##### General Notes:
i) When following the steps below please use a standard permission user unless otherwise specified.

ii) A directory  ```/<source_root>/ ``` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it. 

### Section 1: Install the following dependencies
SLES12(SP1):
```
sudo zypper install -y wget tar gcc gcc-c++ git patch java-1_8_0-openjdk-devel libzypp-devel libapr1 libapr1-devel subversion subversion-devel cyrus-sasl-devel cyrus-sasl-crammd5 python-devel libclang
```

RHEL7:
```
sudo yum install -y make git tar wget java-1.8.0-openjdk-devel gcc gcc-c++ patch libzip-devel zlib-devel libcurl-devel apr apr-util apr-devel subversion subversion-devel cyrus-sasl-md5 python-devel which
```
Ubuntu:
```
apt-get install -y tar wget git build-essential python-dev openjdk-8-jdk libcurl4-nss-dev libsasl2-dev libsasl2-modules maven libapr1-dev libsvn-dev zlib1g-dev libssl-dev
```

##### Set environment variables on SLES12(SP1) and RHEL7 only:

SLES12(SP1):
```
export JAVA_HOME=/usr/lib64/jvm/java-1.8.0
export PATH=/usr/lib64/jvm/java-1.8.0/bin:$PATH
```
RHEL7:
```
export JAVA_HOME=/usr/lib/jvm/java-1.8.0
export PATH=/usr/lib/jvm/java-1.8.0/bin:$PATH
```
##### Install Maven using the following steps:

```
cd /<source_root>/
wget http://mirror.fibergrid.in/apache/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
tar zxvf apache-maven-3.3.9-bin.tar.gz
export PATH=/<source_root>/apache-maven-3.3.9/bin:$PATH
```

### Section 2: Download and configure Mesos
```
cd /<source_root>/
wget http://www.apache.org/dist/mesos/0.28.0/mesos-0.28.0.tar.gz
tar -zxf mesos-0.28.0.tar.gz
cd mesos-0.28.0
mkdir build
cd build
../configure
```
### Section 3: Create and apply patch
Create a mesos_patch file in ```/<source_root>/mesos-0.28.0/``` folder, with the content from [here] (https://github.com/avarsha-ibm/test/wiki/patch-file)

Apply patch
```
cd /<source_root>/mesos-0.28.0/
patch -p1 < mesos_patch 
```
### Section 4: Build mesos 
```
cd /<source_root>/mesos-0.28.0/build
make
```
### Section 5: Install Mesos
```
sudo make install
```
### Section 6: Start mesos master
```
./bin/mesos-master.sh --ip=<host_ip> --work_dir=/var/lib/mesos
```
Note:Ensure work directory exists and has proper permissions
### Section 7: Start mesos agent
```
./bin/mesos-agent.sh --master=<host_ip>:5050
```
### Section 8: Url to access Mesos web page
```
http://<host_ip>:5050
```
