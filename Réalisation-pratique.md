# Configuration GNS3

![Capture d'écran 2023-12-19 154600](https://github.com/JHespelLouis/Projet-Secu/assets/115146900/e10c796e-bc58-4ae2-84b7-731815e71d35)

## Fichiers de configuration 

### * **Firewall**

<details>

<summary> Firewall interne du réseau</summary>


![image](https://github.com/JHespelLouis/Projet-Secu/assets/93406828/ecbd7152-acb7-41a1-9848-62185788bc16)
![image](https://github.com/JHespelLouis/Projet-Secu/assets/93406828/cb571a6d-1c07-4b63-9e5d-0cbabd28b300)
![image](https://github.com/JHespelLouis/Projet-Secu/assets/93406828/9e00ed21-9518-4a74-890f-21d442c5b7f9)
![image](https://github.com/JHespelLouis/Projet-Secu/assets/93406828/1c650349-f2f6-4fb7-8829-df1f0f376cf9)
![image](https://github.com/JHespelLouis/Projet-Secu/assets/93406828/98625422-82ef-4516-ad68-e1dd105fb7d9)

</details>

<details>

<summary> Firewall de la DMZ</summary>

![image](https://github.com/JHespelLouis/Projet-Secu/assets/93406828/b0a46738-d2ea-413a-b993-0a08b06a8aab)
![image](https://github.com/JHespelLouis/Projet-Secu/assets/93406828/43aa7686-7dcd-43d7-9cc4-e94e24ba38a6)
![image](https://github.com/JHespelLouis/Projet-Secu/assets/93406828/32c5aee1-fac6-4f55-b6da-7666288c4f17)
![image](https://github.com/JHespelLouis/Projet-Secu/assets/93406828/6b9c9f87-668f-45d1-a6f0-78625c433074)


</details>

***

### * **Switch**

<details>

<summary> SW-01 </summary>

![image](https://github.com/JHespelLouis/Projet-Secu/assets/127421223/2c1f68ce-033d-455a-b2e4-5abdb8528296)

</details>

<details>

<summary> SW-02 </summary>

![image](https://github.com/JHespelLouis/Projet-Secu/assets/127421223/e16a45f2-98e2-461d-8a2f-8b9bc077eb94)

</details>

<details>

<summary> SW-03 </summary>

![image](https://github.com/JHespelLouis/Projet-Secu/assets/127421223/f13f2f0d-78cb-4f09-918b-22f827508831)

</details>

<details>

<summary> SW-04 </summary>

![image](https://github.com/JHespelLouis/Projet-Secu/assets/127421223/fdc54cb3-1c02-49b6-8e0c-87d690ab7929)

</details>


***
### * **Serveur Web**

<details>

<summary> Serveur Web interne </summary>

```
<VirtualHost *:443>
        DocumentRoot /var/www/meditechbelgica
        ServerName meditechbelgica.lab

        SSLEngine on
        SSLCertificateFile /etc/ssl/certs/meditechbelgica.crt
        SSLCertificateKeyFile /etc/ssl/private/meditechbelgica.key

        <Directory /var/www/meditechbelgica>
                Options Indexes FollowSymLinks
                AllowOverride ALL
                Require all granted
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

```

</details>

<details>

<summary> Serveur Web externe </summary>

``` 
# This is the main Apache server configuration file.  It contains the
# configuration directives that give the server its instructions.
# See http://httpd.apache.org/docs/2.4/ for detailed information about
# the directives and /usr/share/doc/apache2/README.Debian about Debian specific
# hints.
#
#
# Summary of how the Apache 2 configuration works in Debian:
# The Apache 2 web server configuration in Debian is quite different to
# upstream's suggested way to configure the web server. This is because Debian's
# default Apache2 installation attempts to make adding and removing modules,
# virtual hosts, and extra configuration directives as flexible as possible, in
# order to make automating the changes and administering the server as easy as
# possible.

ServerName meditechbelgica.lab

# It is split into several files forming the configuration hierarchy outlined
# below, all located in the /etc/apache2/ directory:
#
#	/etc/apache2/
#	|-- apache2.conf
#	|	`--  ports.conf
#	|-- mods-enabled
#	|	|-- *.load
#	|	`-- *.conf
#	|-- conf-enabled
#	|	`-- *.conf
# 	`-- sites-enabled
#	 	`-- *.conf
#
#
# * apache2.conf is the main configuration file (this file). It puts the pieces
#   together by including all remaining configuration files when starting up the
#   web server.
#
# * ports.conf is always included from the main configuration file. It is
#   supposed to determine listening ports for incoming connections which can be
#   customized anytime.
#
# * Configuration files in the mods-enabled/, conf-enabled/ and sites-enabled/
#   directories contain particular configuration snippets which manage modules,
#   global configuration fragments, or virtual host configurations,
#   respectively.
#
#   They are activated by symlinking available configuration files from their
#   respective *-available/ counterparts. These should be managed by using our
#   helpers a2enmod/a2dismod, a2ensite/a2dissite and a2enconf/a2disconf. See
#   their respective man pages for detailed information.
#
# * The binary is called apache2. Due to the use of environment variables, in
#   the default configuration, apache2 needs to be started/stopped with
#   /etc/init.d/apache2 or apache2ctl. Calling /usr/bin/apache2 directly will not
#   work with the default configuration.


# Global configuration
#

#
# ServerRoot: The top of the directory tree under which the server's
# configuration, error, and log files are kept.
#
# NOTE!  If you intend to place this on an NFS (or otherwise network)
# mounted filesystem then please read the Mutex documentation (available
# at <URL:http://httpd.apache.org/docs/2.4/mod/core.html#mutex>);
# you will save yourself a lot of trouble.
#
# Do NOT add a slash at the end of the directory path.
#
#ServerRoot "/etc/apache2"

#
# The accept serialization lock file MUST BE STORED ON A LOCAL DISK.
#
#Mutex file:${APACHE_LOCK_DIR} default

#
# PidFile: The file in which the server should record its process
# identification number when it starts.
# This needs to be set in /etc/apache2/envvars
#
PidFile ${APACHE_PID_FILE}

#
# Timeout: The number of seconds before receives and sends time out.
#
Timeout 300

#
# KeepAlive: Whether or not to allow persistent connections (more than
# one request per connection). Set to "Off" to deactivate.
#
KeepAlive On

#
# MaxKeepAliveRequests: The maximum number of requests to allow
# during a persistent connection. Set to 0 to allow an unlimited amount.
# We recommend you leave this number high, for maximum performance.
#
MaxKeepAliveRequests 100

#
# KeepAliveTimeout: Number of seconds to wait for the next request from the
# same client on the same connection.
#
KeepAliveTimeout 5


# These need to be set in /etc/apache2/envvars
User ${APACHE_RUN_USER}
Group ${APACHE_RUN_GROUP}

#
# HostnameLookups: Log the names of clients or just their IP addresses
# e.g., www.apache.org (on) or 204.62.129.132 (off).
# The default is off because it'd be overall better for the net if people
# had to knowingly turn this feature on, since enabling it means that
# each client request will result in AT LEAST one lookup request to the
# nameserver.
#
HostnameLookups Off

# ErrorLog: The location of the error log file.
# If you do not specify an ErrorLog directive within a <VirtualHost>
# container, error messages relating to that virtual host will be
# logged here.  If you *do* define an error logfile for a <VirtualHost>
# container, that host's errors will be logged there and not here.
#
ErrorLog ${APACHE_LOG_DIR}/error.log

#
# LogLevel: Control the severity of messages logged to the error_log.
# Available values: trace8, ..., trace1, debug, info, notice, warn,
# error, crit, alert, emerg.
# It is also possible to configure the log level for particular modules, e.g.
# "LogLevel info ssl:warn"
#
LogLevel warn

# Include module configuration:
IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

# Include list of ports to listen on
Include ports.conf


# Sets the default security model of the Apache2 HTTPD server. It does
# not allow access to the root filesystem outside of /usr/share and /var/www.
# The former is used by web applications packaged in Debian,
# the latter may be used for local directories served by the web server. If
# your system is serving content from a sub-directory in /srv you must allow
# access here, or in any related virtual host.
<Directory />
	Options FollowSymLinks
	AllowOverride None
	Require all denied
</Directory>

<Directory /usr/share>
	AllowOverride None
	Require all granted
</Directory>

<Directory /var/www/>
	Options Indexes FollowSymLinks
	AllowOverride None
	Require all granted
</Directory>

#<Directory /srv/>
#	Options Indexes FollowSymLinks
#	AllowOverride None
#	Require all granted
#</Directory>




# AccessFileName: The name of the file to look for in each directory
# for additional configuration directives.  See also the AllowOverride
# directive.
#
AccessFileName .htaccess

#
# The following lines prevent .htaccess and .htpasswd files from being
# viewed by Web clients.
#
<FilesMatch "^\.ht">
	Require all denied
</FilesMatch>


#
# The following directives define some format nicknames for use with
# a CustomLog directive.
#
# These deviate from the Common Log Format definitions in that they use %O
# (the actual bytes sent including headers) instead of %b (the size of the
# requested file), because the latter makes it impossible to detect partial
# requests.
#
# Note that the use of %{X-Forwarded-For}i instead of %h is not recommended.
# Use mod_remoteip instead.
#
LogFormat "%v:%p %h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" vhost_combined
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
LogFormat "%h %l %u %t \"%r\" %>s %O" common
LogFormat "%{Referer}i -> %U" referer
LogFormat "%{User-agent}i" agent

# Include of directories ignores editors' and dpkg's backup files,
# see README.Debian for details.

# Include generic snippets of statements
IncludeOptional conf-enabled/*.conf

# Include the virtual host configurations:
IncludeOptional sites-enabled/*.conf

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet

```
</details>

# Difficultés rencontrées et solutions apportées

Nous avons rencontré de nombreuses difficultés, en particulier lors de la collaboration en groupe. La contrainte principale résidait dans l'impossibilité de travailler simultanément en raison de nos horaires de travail similaires et de la machine virtuelle qui ne le permettait pas. Cette synchronisation limitée a compliqué la progression du projet, malgré nos efforts. De plus, la durée restante pour achever le projet semblait insuffisante compte tenu de la complexité des tâches restantes.

Malgré le temps considérable que nous avons investi, il reste encore beaucoup à faire pour atteindre nos objectifs.
