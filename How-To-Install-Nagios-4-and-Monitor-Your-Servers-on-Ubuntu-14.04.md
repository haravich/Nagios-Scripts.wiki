# Install Nagios 4

### Create Nagios User and Group

    `sudo useradd nagios`
    `sudo groupadd nagcmd`
    `sudo usermod -a -G nagcmd nagios`

### Install Build Dependencies

    `sudo apt-get update`
    `sudo apt-get install build-essential libgd2-xpm-dev openssl libssl-dev xinetd apache2-utils unzip php5`

## Install Nagios Core

    `cd ~`
    `curl -L -O https://assets.nagios.com/downloads/nagioscore/releases/nagios-4.1.1.tar.gz`
    `tar xvf nagios-*.tar.gz`
    `cd nagios-4.1.1`
    `./configure --with-nagios-group=nagios --with-command-group=nagcmd`
    `make all`
    `sudo make install`
    `sudo make install-commandmode`
    `sudo make install-init`
    `sudo make install-config`
    `sudo /usr/bin/install -c -m 644 sample-config/httpd.conf /etc/apache2/sites-available/nagios.conf`
    `sudo usermod -G nagcmd www-data`

## Install Nagios Plugins

    `cd ~`
    `curl -L -O http://nagios-plugins.org/download/nagios-plugins-2.1.1.tar.gz`
    `tar xvf nagios-plugins-2.1.1.tar.gz`
    `cd nagios-plugins-2.1.1`
    `./configure --with-nagios-user=nagios --with-nagios-group=nagios --with-openssl`
    `make`
    `sudo make install`

## Install NRPE

    `cd ~`
    `curl -L -O http://downloads.sourceforge.net/project/nagios/nrpe-2.x/nrpe-2.15/nrpe-2.15.tar.gz`
    `tar xvf nrpe-2.15.tar.gz`
    `cd nrpe-2.15`
    `./configure --enable-command-args --with-nagios-user=nagios --with-nagios-group=nagios --with-ssl=/usr/bin/openssl --with-ssl-lib=/usr/lib/x86_64-linux-gnu`
    `make all`
    `sudo make install`
    `sudo make install-xinetd`
    `sudo make install-daemon-config`

### Open nrpe to run in xinetd

    `sudo vi /etc/xinetd.d/nrpe`

Edit the line where it starts with `only_from`
Here I used <ip_address> to denote the IP Address of the Nagios Server
Example: 192.168.0.100 --> <ip_address>

    `only_from = 127.0.0.1 <ip_address>`

Save and Exit

    `sudo service xinetd restart`

Now, Nagios-Core is installed

### Configure Nagios

    `sudo vi /usr/local/nagios/etc/objects/contacts.cfg`

Edit the line where it starts `email`

    `email                           nagios@localhost        ; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******`

Save and Exit

### Configure check_nrpe Command

    `sudo vi /usr/local/nagios/etc/objects/commands.cfg`

Go to last and append the following Line

    `define command{`
            `command_name check_nrpe`
            `command_line $USER1$/check_nrpe -H $HOSTADDRESS$ -c $ARG1$`
    `}`

Save and Exit

## Configure Apache

    `sudo a2enmod rewrite`
    `sudo a2enmod cgi`

### Create Basic Authentication file

    `sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin`

Enter the password when prompted
This password is used to login in the Web Console of Nagios

## Create Symbolic link to Nagios in Apache

    `sudo ln -s /etc/apache2/sites-available/nagios.conf /etc/apache2/sites-enabled/`

## Restart Nagios and Apache

    `sudo service nagios restart`
    `sudo service apache2 restart`

## Accessing the Nagios Web Interface

    `http://<ip_address>/nagios`
