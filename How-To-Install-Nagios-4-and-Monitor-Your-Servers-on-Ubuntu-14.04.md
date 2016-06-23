# Install Nagios 4.1.1
> Nagios is the Industry Standard in IT Infrastructure Monitoring

Nagios is a powerful monitoring system that enables organizations to identify and resolve IT infrastructure problems before they affect critical business processes.

### What Nagios Provides?

By using Nagios, you can:
    
    1) Plan for infrastructure upgrades before outdated systems cause failures
    2) Respond to issues at the first sign of a problem
    3) Automatically fix problems when they are detected
    4) Coordinate technical team responses
    5) Ensure your organization's SLAs are being met
    6) Ensure IT infrastructure outages have a minimal effect on your organization's bottom line
    7) Monitor your entire infrastructure and business processes

### Installation Dependency

We need to install Apache, PHP and some libraries like gcc, glibc, glibc-common and GD libraries and its development libraries before installing Nagios 4.1.1 with source. And to do so we can use yum default package installer

### Create Nagios User and Group

Create a new nagios user and nagcmd group account and set a password

    sudo useradd nagios
    sudo groupadd nagcmd

Next, add both the nagios user and the apache user to the nagcmd group.

    sudo usermod -a -G nagcmd nagios

### Install Build Dependencies

    sudo apt-get update
    sudo apt-get install build-essential libgd2-xpm-dev openssl libssl-dev xinetd apache2-utils unzip php5

## Install Nagios Core

Create a directory for your Nagios installation and all its future downloads.

    mkdir /root/nagios
    
Go to /root/nagios

    cd /root/nagios

Now download latest Nagios Core 4.1.1

    curl -L -O https://assets.nagios.com/downloads/nagioscore/releases/nagios-4.1.1.tar.gz

We need to extract downloaded package with tar command as follows

    tar xvf nagios-4.1.1.tar.gz

When you extract these tarballs with tar command, two new folders will appear in that 
directory

    cd nagios-4.1.1

Now, first we will configure Nagios Core and to do so we need to go to Nagios directory and run configure file and if everything goes fine, it will show the output in the end as sample output. Please see below

    ./configure --with-nagios-group=nagios --with-command-group=nagcmd

**Sample Output**

    Nagios executable:  nagios
    Nagios user/group:  nagios,nagios
    Command user/group:  nagios,nagcmd
    Event Broker:  yes
    Install ${prefix}:  /usr/local/nagios
    Install ${includedir}:  /usr/local/nagios/include/nagios
    Lock file:  ${prefix}/var/nagios.lock
    Check result directory:  ${prefix}/var/spool/checkresults
    Init directory:  /etc/rc.d/init.d
    Apache conf.d directory:  /etc/httpd/conf.d
    Mail program:  /bin/mail
    Host OS:  linux-gnu
    Web Interface Options:
    ------------------------
    HTML URL:  http://localhost/nagios/
    CGI URL:  http://localhost/nagios/cgi-bin/
    Traceroute (used by WAP):  /bin/traceroute

Review the options above for accuracy.  If they look okay, type 'make all' to compile the main program and CGIs.

Make all to compile the source and use `make install` to Install

    make all
    sudo make install

**Sample Output**

    *** Main program, CGIs and HTML files installed ***
    You can continue with installing Nagios as follows (type 'make' without any arguments for a list of all possible options):
    make install-init
       - This installs the init script in /etc/rc.d/init.d

    make install-commandmode
       - This installs and configures permissions on the directory for holding the external command file

    make install-config
       - This installs sample config files in /usr/local/nagios/etc


Install the command mode

    sudo make install-commandmode

Install the initialization script

    sudo make install-init

Install the sample configuration files

    sudo make install-config

Copy sample config to apache sites-available

    sudo /usr/bin/install -c -m 644 sample-config/httpd.conf /etc/apache2/sites-available/nagios.conf

Add apache user in nagios group

    sudo usermod -G nagcmd www-data

## Install Nagios Plugins

Now, we will download nagios plugins in /root/nagios and install it as directed below

    cd /root/nagios
    curl -L -O http://nagios-plugins.org/download/nagios-plugins-2.1.1.tar.gz
    tar xvf nagios-plugins-2.1.1.tar.gz
    cd nagios-plugins-2.1.1
    ./configure --with-nagios-user=nagios --with-nagios-group=nagios --with-openssl
    make
    sudo make install

## Install NRPE

Now, we will download NRPE plugin in /root/nagios and install it as directed below

    cd /root/nagios
    curl -L -O http://downloads.sourceforge.net/project/nagios/nrpe-2.x/nrpe-2.15/nrpe-2.15.tar.gz
    tar xvf nrpe-2.15.tar.gz
    cd nrpe-2.15
    ./configure --enable-command-args --with-nagios-user=nagios --with-nagios-group=nagios --with-ssl=/usr/bin/openssl --with-ssl-lib=/usr/lib/x86_64-linux-gnu
    make all
    sudo make install
    sudo make install-xinetd
    sudo make install-daemon-config

### Open nrpe to run in xinetd

    sudo vi /etc/xinetd.d/nrpe

Edit the line where it starts with `only_from`
Here I used <ip_address> to denote the IP Address of the Nagios Server
Example: 192.168.0.100 `<ip_address>`

    only_from = 127.0.0.1 <ip_address>

Save and Exit

    sudo service xinetd restart

Now, Nagios-Core is installed

### Configure Nagios

    sudo vi /usr/local/nagios/etc/objects/contacts.cfg

Edit the line where it starts `email`

    email                           nagios@localhost        ; <<***** CHANGE THIS TO YOUR EMAIL ADDRESS ******

Save and Exit

### Configure check_nrpe Command

    sudo vi /usr/local/nagios/etc/objects/commands.cfg

Go to last and append the following Line

    define command{
            command_name check_nrpe
            command_line $USER1$/check_nrpe -H $HOSTADDRESS$ -c $ARG1$
    }

Save and Exit

## Configure Apache

    sudo a2enmod rewrite
    sudo a2enmod cgi

### Create Basic Authentication file

    sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin

Enter the password when prompted
This password is used to login in the Web Console of Nagios

## Create Symbolic link to Nagios in Apache

    sudo ln -s /etc/apache2/sites-available/nagios.conf /etc/apache2/sites-enabled/

## Restart Nagios and Apache

    sudo service nagios restart
    sudo service apache2 restart

## Accessing the Nagios Web Interface

    http://<ip_address>/nagios
