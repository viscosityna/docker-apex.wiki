# Dockerized APEX Instance Workshop

## Required Software in PC.

* ssh client, *recommended* putty for Windows PC's.
* sftp client, *recommended* Filezilla for Windows PC's.

## **All the commands will be executed from the connected user's home (/home/ubuntu).**

```
cd ~
```

## Install Docker.

### **We will be working with Ubuntu Xenial 16.04 (LTS).**

Open in your browser the URL to [Get Docker CE for Ubntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/).

### Uninstall old versions.

```
$ sudo apt-get remove docker docker-engine docker.io
```

It’s OK if apt-get reports that none of these packages are installed.

### Install using the repository.

1. Update the apt package index.

	```
	$ sudo apt-get update
	```

2. Install packages to allow apt to use a repository over HTTPS.

	```
	$ sudo apt-get install \
	    apt-transport-https \
	    ca-certificates \
	    curl \
	    git \
	    software-properties-common
	```

3. Add Docker’s official GPG key.

	```
	$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
	```

	Verify that you now have the key with the fingerprint `9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88`, by searching for the last 8 characters of the fingerprint.

	```
	$ sudo apt-key fingerprint 0EBFCD88
	```

	Output should be like below:

	> pub   `4096R/0EBFCD88 2017-02-22`
	>      Key fingerprint = `9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88`
	> uid                  Docker Release (CE deb) <docker@docker.com>
	> sub   `4096R/F273FCD8 2017-02-22`


4. Set up the stable repository.

	```
	$ sudo add-apt-repository \
	   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
	   $(lsb_release -cs) \
	   stable"
	```

5. Update the apt package index.

	```
	$ sudo apt-get update
	```

6. Install the latest version of Docker CE.

	```
	$ sudo apt-get install docker-ce
	```

7. Add your user to the `docker` unix group.

	```
	sudo usermod -aG docker ubuntu
	```

	After your user to the `docker` unix group you will have to logout from the session and log back in.

## Get Oracle Database software

1. Open in your browser https://edelivery.oracle.com and **Sign In**.
2. In the **search box** type `Oracle Database 12c Standard Edition 2` and click **Search**.
3. From the list of results click on the link that says `DLP: Oracle Database 12c Standard Edition 2 12.2.0.1.0 (Oracle Database Standard Edition 2)`.
4. Click on the **cart** icon right next to search bar.
5. Select only the item that says `Oracle Database 12.2.0.1.0` and under the **Platform/Languages** field select `Linux x86-x64` then click on the button **Continue**.
6. Review and accept the terms and conditions then click on the button **Continue**.
7. Click on the link that says **WGET Options** placed on the top and/or bottom on the right side.
8. Click on the button **Download .sh** and save in local computer.
9. Upload the file `wget.sh` to your Virtual Machine.
10. Make `wget.sh` executable.
	```
	$ chmod +x wget.sh
	```
11. Execute `wget.sh`.
	*Very important you force the execution of `wget.sh` through `bash` by executing the command as below:*

	**Please note that the download process will take a couple minutes so be PACIENT :) .**
	
	```
	$ bash wget.sh
	```

## Get Oracle APEX software

1. Open in your browser http://www.oracle.com/technetwork/developer-tools/apex/downloads/index.html.
2. Review and accept the terms and conditions.
3. Click on the **Download** link right next to where it says `Oracle Application Express 5.1.4 - All languages`.
4. Upload the file `apex_5.1.4.zip` to your Virtual Machine.