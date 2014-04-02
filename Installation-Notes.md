# General Instructions

## From released tarball or zip

**Download:** [Latest version](https://github.com/s3fs-fuse/s3fs-fuse/releases)

  * tar xvzf s3fs-fuse-1.74.tar.gz
  * cd s3fs-fuse-1.74/
  * ./autogen.sh
  * ./configure --prefix=/usr
  * make
  * make install (as root)


### From github repository

  * git clone git@github.com:s3fs-fuse/s3fs-fuse
  * cd s3fs-fuse/
  * autoreconf --install (or ./autogen.sh)
  * ./configure --prefix=/usr
  * make
  * make install (as root)


# Notes for Specific Operating Systems

## Debian / Ubuntu

Tested on Ubuntu 10.10, Ubuntu 12.04.3 LTS

Install prerequisites before compiling:
 * apt-get install build-essential
 * apt-get install libfuse-dev
 * apt-get install fuse-utils
 * apt-get install libcurl4-openssl-dev
 * apt-get install libxml2-dev
 * apt-get install mime-support 
 * apt-get install automake
 * apt-get install libtool


## Fedora / CentOS

Tested on Fedora 14 Desktop Edition and CentOS 5.5 (*Note:* on Nov 25, 2010 with s3fs version 1.16, newer versions of s3fs have not been formally tested on these platforms)

**Note:** See the comment below on how to get FUSE 2.8.4 installed on CentOS 5.5

Install prerequisites before compiling:
  * yum install gcc
  * yum install libstdc++-devel
  * yum install gcc-c++
  * yum install fuse
  * yum install fuse-devel
  * yum install curl-devel
  * yum install libxml2-devel
  * yum install openssl-devel
  * yum install mailcap
  * yum install automake

### Installing on centOS 6 (s3fs version 1.74)  

Please make sure you understand what this script is doing before using to make sure it won't cause any other issues. Use at your own risk.


\#Run as root...

yum install -y gcc libstdc++-devel gcc-c++ curl-devel libxml2-devel openssl-devel mailcap

\#Can't use yum for fuse need a different version than is available

wget http://sourceforge.net/projects/fuse/files/fuse-2.X/2.8.5/fuse-2.8.5.tar.gz/download

tar zxvf fuse-2.8.5.tar.gz

cd fuse-2.8.5/ && ./configure && make && make install

echo -e '\\n/usr/local/lib' >> /etc/ld.so.conf

ldconfig

wget http://s3fs.googlecode.com/files/s3fs-1.74.tar.gz

tar zxvf s3fs-1.74.tar.gz

(cd s3fs-1.74/ && autoreconf --install && export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig && ./configure --prefix=/usr && make && make install)
