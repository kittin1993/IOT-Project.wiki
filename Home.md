Welcome to the IOT-Project wiki!
Install Oracle java on Ubuntu

sudo apt-get install python-software-properties
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update

sudo apt-get install oracle-java8-installer

Independent Study

sudo fio --filename=/pretest/1M_file --rw=read --bs=128k --iodepth=32 --ioengine=libaio --direct=1 --name=volume-initialize --size=1000000 --output=1M_fio_result_s_1 --write_lat_log=1M_lat_s_1

sudo dd if=/dev/urandom of=10G_file bs=1000000 count=10000



