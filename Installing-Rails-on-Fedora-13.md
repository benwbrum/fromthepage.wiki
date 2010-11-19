<h2>Special instructions for installing Rails on a blank Fedora 13</h2>

```console
yum install zlib zlib-devel zlib-static
yum groupinstall "Web Server"
yum install gcc
yum install make

# Install ruby from scratch, since Fedora doesn't believe in ruby 1.8.7
wget ftp://ftp.ruby-lang.org//pub/ruby/1.9/ruby-1.9.2-p0.tar
mv ruby-1.8.7-p302.tar.gz /usr/local/src/
cd /usr/local/src/
tar -zxvf ruby-1.8.7-p302.tar.gz 
cd ruby-1.8.7-p302
./configure
make
make install

# Install Gem
cd
wget http://production.cf.rubygems.org/rubygems/rubygems-1.3.7.tgz
tar xzf rubygems-1.3.7.tgz 
cd rubygems-1.3.7
ruby setup.rb 

yum install ImageMagick
yum install ImageMagick-devel 

gem install hpricot oai will_paginate rmagick
gem install -v 2.3.5 rails
# 1 hour

# we need a database
yum install mysql
yum install ruby-mysql
yum install git

gem install passenger
yum install gcc-c++ 
yum install curl-devel
yum install openssl-devel
yum install httpd-devel
yum install apr-devel
cd /usr/local/src/ruby-1.8.7-p302
cd ext
cd openssl/
ruby extconf.rb
make
make install
cd

passenger-install-apache2-module
#
# Follow the instructions displayed for editing your /etc/conf/httpd.conf file


```