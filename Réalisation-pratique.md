# Configuration GNS3

![image](https://github.com/JHespelLouis/Projet-Secu/assets/115146900/c55974b0-96b0-47f6-bfca-428d7f22d21c)

## Fichiers de configuration 

### * **Firewall**

<details>

<summary> Firewall interne du réseau</summary>

``` 
<?xml version="1.0"?>
<pfsense>
	<version>23.3</version>
	<lastchange></lastchange>
	<system>
		<optimization>normal</optimization>
		<hostname>pfSense</hostname>
		<domain>home.arpa</domain>
		<dnsallowoverride></dnsallowoverride>
		<group>
			<name>all</name>
			<description><![CDATA[All Users]]></description>
			<scope>system</scope>
			<gid>1998</gid>
		</group>
		<group>
			<name>admins</name>
			<description><![CDATA[System Administrators]]></description>
			<scope>system</scope>
			<gid>1999</gid>
			<member>0</member>
			<priv>page-all</priv>
		</group>
		<user>
			<name>admin</name>
			<descr><![CDATA[System Administrator]]></descr>
			<scope>system</scope>
			<groupname>admins</groupname>
			<uid>0</uid>
			<priv>user-shell-access</priv>
			<bcrypt-hash>$2y$10$dOWrkjTENw3jlbEQ3vAl.O5JckIZZyT9esj1Xje78JeviBASKnCHi</bcrypt-hash>
			<expires></expires>
			<dashboardcolumns>2</dashboardcolumns>
			<authorizedkeys></authorizedkeys>
			<ipsecpsk></ipsecpsk>
			<webguicss>pfSense.css</webguicss>
		</user>
		<nextuid>2000</nextuid>
		<nextgid>2000</nextgid>
		<timeservers>2.pfsense.pool.ntp.org</timeservers>
		<webgui>
			<protocol>https</protocol>
			<loginautocomplete></loginautocomplete>
			<ssl-certref>657dcd3ce31b0</ssl-certref>
		</webgui>
		<disablenatreflection>yes</disablenatreflection>
		<disablesegmentationoffloading></disablesegmentationoffloading>
		<disablelargereceiveoffloading></disablelargereceiveoffloading>
		<ipv6allow></ipv6allow>
		<maximumtableentries>400000</maximumtableentries>
		<powerd_ac_mode>hadp</powerd_ac_mode>
		<powerd_battery_mode>hadp</powerd_battery_mode>
		<powerd_normal_mode>hadp</powerd_normal_mode>
		<bogons>
			<interval>monthly</interval>
		</bogons>
		<hn_altq_enable></hn_altq_enable>
		<already_run_config_upgrade></already_run_config_upgrade>
		<ssh></ssh>
	</system>
	<interfaces>
		<wan>
			<enable></enable>
			<if>em0</if>
			<blockpriv></blockpriv>
			<blockbogons></blockbogons>
			<descr><![CDATA[WAN]]></descr>
			<ipaddr>10.5.0.1</ipaddr>
			<subnet>30</subnet>
			<ipaddrv6>dhcp6</ipaddrv6>
			<dhcp6-duid></dhcp6-duid>
			<dhcp6-ia-pd-len>0</dhcp6-ia-pd-len>
			<adv_dhcp6_prefix_selected_interface>wan</adv_dhcp6_prefix_selected_interface>
			<spoofmac></spoofmac>
		</wan>
		<lan>
			<enable></enable>
			<if>em1</if>
			<ipaddr>10.4.0.254</ipaddr>
			<subnet>24</subnet>
			<ipaddrv6></ipaddrv6>
			<subnetv6></subnetv6>
			<media></media>
			<mediaopt></mediaopt>
			<track6-interface>wan</track6-interface>
			<track6-prefix-id>0</track6-prefix-id>
			<gateway></gateway>
			<gatewayv6></gatewayv6>
		</lan>
		<opt1>
			<if>em2</if>
			<descr><![CDATA[TRUST]]></descr>
			<enable></enable>
			<ipaddr>10.2.0.254</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</opt1>
		<opt2>
			<if>em3</if>
			<descr><![CDATA[DB]]></descr>
			<enable></enable>
			<ipaddr>10.3.0.254</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</opt2>
		<opt3>
			<descr><![CDATA[Vlan10LAN]]></descr>
			<if>em1.10</if>
			<spoofmac></spoofmac>
			<enable></enable>
			<ipaddr>10.4.10.254</ipaddr>
			<subnet>24</subnet>
		</opt3>
		<opt4>
			<descr><![CDATA[Vlan20LAN]]></descr>
			<if>em1.20</if>
			<enable></enable>
			<spoofmac></spoofmac>
			<ipaddr>10.4.20.254</ipaddr>
			<subnet>24</subnet>
		</opt4>
		<opt5>
			<descr><![CDATA[Vlan10DBZone]]></descr>
			<if>em3.10</if>
			<enable></enable>
			<ipaddr>10.3.10.254</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</opt5>
		<opt6>
			<descr><![CDATA[Vlan20DBZone]]></descr>
			<if>em3.20</if>
			<enable></enable>
			<ipaddr>10.3.20.254</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</opt6>
	</interfaces>
	<staticroutes></staticroutes>
	<dhcpd>
		<lan>
			<range>
				<from>192.168.1.100</from>
				<to>192.168.1.199</to>
			</range>
		</lan>
	</dhcpd>
	<dhcpdv6>
		<lan>
			<range>
				<from>::1000</from>
				<to>::2000</to>
			</range>
			<ramode>disabled</ramode>
			<rapriority>medium</rapriority>
		</lan>
	</dhcpdv6>
	<snmpd>
		<syslocation></syslocation>
		<syscontact></syscontact>
		<rocommunity>public</rocommunity>
	</snmpd>
	<diag>
		<ipv6nat>
			<ipaddr></ipaddr>
		</ipv6nat>
	</diag>
	<syslog>
		<filterdescriptions>1</filterdescriptions>
	</syslog>
	<nat>
		<outbound>
			<mode>automatic</mode>
		</outbound>
	</nat>
	<filter>
		<rule>
			<id></id>
			<tracker>1702795573</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>wan</network>
			</source>
			<destination>
				<network>opt3</network>
				<port>443</port>
			</destination>
			<descr><![CDATA[Extranet vers LAN]]></descr>
			<created>
				<time>1702795573</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702795591</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702795602</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>wan</network>
			</source>
			<destination>
				<network>opt4</network>
				<port>443</port>
			</destination>
			<descr><![CDATA[Extranet vers LAN]]></descr>
			<updated>
				<time>1702795602</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702795602</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702795898</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>wan</network>
			</source>
			<destination>
				<address>10.5.0.2</address>
				<port>443</port>
			</destination>
			<descr><![CDATA[VLAN10 access to Web Extranet]]></descr>
			<updated>
				<time>1702795898</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702795898</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<disabled></disabled>
		</rule>
		<rule>
			<type>pass</type>
			<ipprotocol>inet</ipprotocol>
			<descr><![CDATA[Default allow LAN to any rule]]></descr>
			<interface>lan</interface>
			<tracker>0100000101</tracker>
			<source>
				<network>lan</network>
			</source>
			<destination>
				<any></any>
			</destination>
		</rule>
		<rule>
			<type>pass</type>
			<ipprotocol>inet6</ipprotocol>
			<descr><![CDATA[Default allow LAN IPv6 to any rule]]></descr>
			<interface>lan</interface>
			<tracker>0100000102</tracker>
			<source>
				<network>lan</network>
			</source>
			<destination>
				<any></any>
			</destination>
		</rule>
		<rule>
			<id></id>
			<tracker>1702787686</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>any</icmptype>
			<source>
				<network>opt1</network>
			</source>
			<destination>
				<network>opt3</network>
			</destination>
			<descr><![CDATA[TRUST ping VLAN10]]></descr>
			<created>
				<time>1702787686</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702787702</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702820890</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>FileServerIntranet</address>
			</source>
			<destination>
				<network>opt3ip</network>
				<port>445</port>
			</destination>
			<descr><![CDATA[LAN access to Intranet File Server]]></descr>
			<created>
				<time>1702820890</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702838757</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702761434</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>WindowsServer</address>
			</source>
			<destination>
				<network>opt3</network>
				<port>67-68</port>
			</destination>
			<descr><![CDATA[DHCP rule]]></descr>
			<updated>
				<time>1702761434</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702761434</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702789755</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>WindowsServer</address>
			</source>
			<destination>
				<network>opt3</network>
				<port>53</port>
			</destination>
			<descr><![CDATA[DNS rule]]></descr>
			<updated>
				<time>1702789755</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702789755</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702761445</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>WindowsServer</address>
			</source>
			<destination>
				<network>opt4</network>
				<port>67-68</port>
			</destination>
			<descr><![CDATA[DHCP rule]]></descr>
			<created>
				<time>1702761434</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702761464</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702787548</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>WebIntranet</address>
			</source>
			<destination>
				<network>opt3</network>
				<port>80</port>
			</destination>
			<descr></descr>
			<created>
				<time>1702787548</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702788320</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702769144</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>WebIntranet</address>
			</source>
			<destination>
				<network>opt3</network>
				<port>443</port>
			</destination>
			<descr></descr>
			<created>
				<time>1702769144</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702788305</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702787875</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>WebIntranet</address>
			</source>
			<destination>
				<network>opt4</network>
				<port>80</port>
			</destination>
			<descr></descr>
			<updated>
				<time>1702787875</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702787875</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702769182</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>WebIntranet</address>
			</source>
			<destination>
				<network>opt4</network>
				<port>443</port>
			</destination>
			<descr></descr>
			<created>
				<time>1702769182</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702787488</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702820855</tracker>
			<type>pass</type>
			<interface>opt3</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt3ip</network>
			</source>
			<destination>
				<address>FileServerIntranet</address>
				<port>445</port>
			</destination>
			<descr><![CDATA[LAN access to Intranet File Server]]></descr>
			<created>
				<time>1702820855</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702838736</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702761155</tracker>
			<type>pass</type>
			<interface>opt3</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>WindowsServer</address>
				<port>67-68</port>
			</destination>
			<descr><![CDATA[DHCP rule]]></descr>
			<created>
				<time>1702761155</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702761178</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702789808</tracker>
			<type>pass</type>
			<interface>opt3</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>WindowsServer</address>
				<port>53</port>
			</destination>
			<descr><![CDATA[DNS rule]]></descr>
			<updated>
				<time>1702789808</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702789808</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702842911</tracker>
			<type>pass</type>
			<interface>opt3</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt3ip</network>
			</source>
			<destination>
				<address>WindowsServer</address>
				<port>389</port>
			</destination>
			<descr></descr>
			<updated>
				<time>1702842911</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702842911</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702842962</tracker>
			<type>pass</type>
			<interface>opt3</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt3ip</network>
			</source>
			<destination>
				<address>WindowsServer</address>
				<port>636</port>
			</destination>
			<descr></descr>
			<updated>
				<time>1702842962</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702842962</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702842998</tracker>
			<type>pass</type>
			<interface>opt3</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt3ip</network>
			</source>
			<destination>
				<address>WindowsServer</address>
				<port>88</port>
			</destination>
			<descr></descr>
			<updated>
				<time>1702842998</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702842998</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702784076</tracker>
			<type>pass</type>
			<interface>opt3</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt3ip</network>
			</source>
			<destination>
				<address>WebIntranet</address>
				<port>80</port>
			</destination>
			<descr><![CDATA[VLAN10 access to Web Intranet]]></descr>
			<created>
				<time>1702784076</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702843286</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702765378</tracker>
			<type>pass</type>
			<interface>opt3</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt3ip</network>
			</source>
			<destination>
				<address>WebIntranet</address>
				<port>443</port>
			</destination>
			<descr><![CDATA[VLAN10 access to Web Intranet]]></descr>
			<created>
				<time>1702765378</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702843295</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702841408</tracker>
			<type>pass</type>
			<interface>opt3</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt3ip</network>
			</source>
			<destination>
				<any></any>
				<port>443</port>
			</destination>
			<descr></descr>
			<created>
				<time>1702841408</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702841424</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702843369</tracker>
			<type>pass</type>
			<interface>opt3</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt3ip</network>
			</source>
			<destination>
				<address>DBMed</address>
				<port>3306</port>
			</destination>
			<descr></descr>
			<created>
				<time>1702843369</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702843826</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702761304</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>WindowsServer</address>
				<port>67-68</port>
			</destination>
			<descr><![CDATA[DHCP rule]]></descr>
			<created>
				<time>1702761155</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702761178</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702843219</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<network>opt4ip</network>
			</source>
			<destination>
				<address>WindowsServer</address>
				<port>53</port>
			</destination>
			<descr><![CDATA[DNS rule]]></descr>
			<updated>
				<time>1702843219</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702843219</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702785316</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>any</icmptype>
			<source>
				<address>10.4.20.12</address>
			</source>
			<destination>
				<address>10.4.10.12</address>
			</destination>
			<descr><![CDATA[VLAN20 ping VLAN10]]></descr>
			<created>
				<time>1702785316</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702785714</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702842928</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt4ip</network>
			</source>
			<destination>
				<address>WindowsServer</address>
				<port>389</port>
			</destination>
			<descr></descr>
			<updated>
				<time>1702842928</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702842928</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702843011</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt4ip</network>
			</source>
			<destination>
				<address>WindowsServer</address>
				<port>88</port>
			</destination>
			<descr></descr>
			<updated>
				<time>1702843011</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702843011</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702842981</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt4ip</network>
			</source>
			<destination>
				<address>WindowsServer</address>
				<port>636</port>
			</destination>
			<descr></descr>
			<updated>
				<time>1702842981</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702842981</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702843258</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt4ip</network>
			</source>
			<destination>
				<address>WebIntranet</address>
				<port>80</port>
			</destination>
			<descr><![CDATA[VLAN20 access to Web Intranet]]></descr>
			<updated>
				<time>1702843258</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702843258</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702765406</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt4ip</network>
			</source>
			<destination>
				<address>WebIntranet</address>
				<port>443</port>
			</destination>
			<descr><![CDATA[VLAN20 access to Web Intranet]]></descr>
			<updated>
				<time>1702765406</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702765406</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702841457</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt4ip</network>
			</source>
			<destination>
				<any></any>
				<port>443</port>
			</destination>
			<descr></descr>
			<created>
				<time>1702841457</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702843141</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702843439</tracker>
			<type>pass</type>
			<interface>opt4</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>opt4ip</network>
			</source>
			<destination>
				<address>DBClients</address>
				<port>3306</port>
			</destination>
			<descr></descr>
			<created>
				<time>1702843439</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702843841</time>
				<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<separator>
			<opt1>
				<sep0>
					<row>fr2</row>
					<text><![CDATA[Windows Server]]></text>
					<color>bg-info</color>
					<if>opt1</if>
				</sep0>
				<sep1>
					<row>fr5</row>
					<text><![CDATA[Web]]></text>
					<color>bg-info</color>
					<if>opt1</if>
				</sep1>
			</opt1>
			<opt3>
				<sep0>
					<row>fr3</row>
					<text><![CDATA[Active Directory]]></text>
					<color>bg-info</color>
					<if>opt3</if>
				</sep0>
				<sep1>
					<row>fr6</row>
					<text><![CDATA[https/http]]></text>
					<color>bg-info</color>
					<if>opt3</if>
				</sep1>
				<sep2>
					<row>fr9</row>
					<text><![CDATA[Database]]></text>
					<color>bg-info</color>
					<if>opt3</if>
				</sep2>
			</opt3>
			<opt4>
				<sep0>
					<row>fr3</row>
					<text><![CDATA[Active Directory]]></text>
					<color>bg-info</color>
					<if>opt4</if>
				</sep0>
				<sep1>
					<row>fr6</row>
					<text><![CDATA[http/https]]></text>
					<color>bg-info</color>
					<if>opt4</if>
				</sep1>
				<sep2>
					<row>fr9</row>
					<text><![CDATA[Database]]></text>
					<color>bg-info</color>
					<if>opt4</if>
				</sep2>
			</opt4>
			<wan></wan>
			<lan></lan>
		</separator>
	</filter>
	<shaper></shaper>
	<ipsec>
		<client></client>
	</ipsec>
	<aliases>
		<alias>
			<name>WindowsServer</name>
			<type>host</type>
			<address>10.2.0.3</address>
			<descr></descr>
			<detail><![CDATA[Windows Server]]></detail>
		</alias>
		<alias>
			<name>FileServerIntranet</name>
			<type>host</type>
			<address>10.2.0.1</address>
			<descr></descr>
			<detail><![CDATA[Entry added Sat, 16 Dec 2023 22:18:24 +0000]]></detail>
		</alias>
		<alias>
			<name>WebIntranet</name>
			<type>host</type>
			<address>10.2.0.2</address>
			<descr></descr>
			<detail><![CDATA[Entry added Sat, 16 Dec 2023 22:18:42 +0000]]></detail>
		</alias>
		<alias>
			<name>DBMed</name>
			<type>host</type>
			<address>10.3.10.1</address>
			<descr></descr>
			<detail><![CDATA[Entry added Sat, 16 Dec 2023 22:20:18 +0000]]></detail>
		</alias>
		<alias>
			<name>DBClients</name>
			<type>host</type>
			<address>10.3.20.1</address>
			<descr></descr>
			<detail><![CDATA[Entry added Sat, 16 Dec 2023 22:20:06 +0000]]></detail>
		</alias>
	</aliases>
	<proxyarp></proxyarp>
	<cron>
		<item>
			<minute>*/1</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/sbin/newsyslog</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic daily</command>
		</item>
		<item>
			<minute>15</minute>
			<hour>4</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>6</wday>
			<who>root</who>
			<command>/etc/rc.periodic weekly</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>5</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic monthly</command>
		</item>
		<item>
			<minute>1,31</minute>
			<hour>0-5</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 adjkerntz -a</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_bogons.sh</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>1</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.dyndns.update</command>
		</item>
		<item>
			<minute>*/60</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /usr/local/sbin/expiretable -v -t 3600 virusprot</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>12</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_urltables</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>0</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_pkg_metadata</command>
		</item>
	</cron>
	<wol></wol>
	<rrd>
		<enable></enable>
	</rrd>
	<widgets>
		<sequence>system_information:col1:open:0,disks:col1:open:0,netgate_services_and_support:col2:open:0,interfaces:col2:open:0,log:col2:open:0</sequence>
		<period>10</period>
	</widgets>
	<openvpn></openvpn>
	<dnshaper></dnshaper>
	<unbound>
		<enable></enable>
		<dnssec></dnssec>
		<active_interface></active_interface>
		<outgoing_interface></outgoing_interface>
		<custom_options></custom_options>
		<hideidentity></hideidentity>
		<hideversion></hideversion>
		<dnssecstripped></dnssecstripped>
	</unbound>
	<vlans>
		<vlan>
			<if>em1</if>
			<tag>10</tag>
			<pcp></pcp>
			<descr><![CDATA[Med]]></descr>
			<vlanif>em1.10</vlanif>
		</vlan>
		<vlan>
			<if>em1</if>
			<tag>20</tag>
			<pcp></pcp>
			<descr><![CDATA[Sec]]></descr>
			<vlanif>em1.20</vlanif>
		</vlan>
		<vlan>
			<if>em3</if>
			<tag>10</tag>
			<pcp></pcp>
			<descr><![CDATA[Vlan10]]></descr>
			<vlanif>em3.10</vlanif>
		</vlan>
		<vlan>
			<if>em3</if>
			<tag>20</tag>
			<pcp></pcp>
			<descr><![CDATA[Vlan20]]></descr>
			<vlanif>em3.20</vlanif>
		</vlan>
	</vlans>
	<qinqs></qinqs>
	<revision>
		<time>1702844151</time>
		<description><![CDATA[admin@10.4.0.1 (Local Database): Firewall: Rules - disabled a firewall rule.]]></description>
		<username><![CDATA[admin@10.4.0.1 (Local Database)]]></username>
	</revision>
	<gateways></gateways>
	<captiveportal></captiveportal>
	<dnsmasq></dnsmasq>
	<ntpd>
		<gps></gps>
	</ntpd>
	<cert>
		<refid>657dcd3ce31b0</refid>
		<descr><![CDATA[GUI default (657dcd3ce31b0)]]></descr>
		<type>server</type>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUViekNDQTFlZ0F3SUJBZ0lJYTZYM3RoWnI1SW93RFFZSktvWklodmNOQVFFTEJRQXdWakUwTURJR0ExVUUKQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlRaV3htTFZOcFoyNWxaQ0JEWlhKMGFXWnBZMkYwWlRFZQpNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOVGRrWTJRelkyVXpNV0l3TUI0WERUSXpNVEl4TmpFMk1UVTFOMW9YCkRUSTFNREV4TnpFMk1UVTFOMW93VmpFME1ESUdBMVVFQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlQKWld4bUxWTnBaMjVsWkNCRFpYSjBhV1pwWTJGMFpURWVNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOVGRrWTJRegpZMlV6TVdJd01JSUJJakFOQmdrcWhraUc5dzBCQVFFRkFBT0NBUThBTUlJQkNnS0NBUUVBeXI1VVV1RUR5VzYzClVPR01pWGJZaUdabXliSHp0K09EVEJvNlE2dHlSdktKSVhKdTZTK3dFeHJGSjJTY2h0eDJNeGVJaWhoZmtwLzkKMzE5Zm1QMVNva3NkaW9iQ1NKTnM5ckxOQnczZDdyYmlhaUJOa1gzOFdUQ1BRM1N3dDJ1VHdNNGhVd2NxRnN2UQpLeE9JMFIvYUhtNTlYcGZhZ1Fyc0JLV0JlR1N1eFlIOWpNWXo4cG5Ja3RQM3pKRDNraVpvekRQK040NWlhTE1OCjdJamdpa2hwSlpCdFpjVy83Vmt5YklMNlZDSE5oaTR3dGtEcnNYbnQ4b3k3cUhUd3lUOGxGVVlSRUJXZTVtTjYKaXR1MVBmVjFmNjIwUTdBT2wyb2ZZbytTbzNNbFVaekhxWVVxT1lJYW9CSm1yMGc5V1d1V3pzZ25remUxakt6TwpuNTYrRnp0RjN3SURBUUFCbzRJQlB6Q0NBVHN3Q1FZRFZSMFRCQUl3QURBUkJnbGdoa2dCaHZoQ0FRRUVCQU1DCkJrQXdDd1lEVlIwUEJBUURBZ1dnTURNR0NXQ0dTQUdHK0VJQkRRUW1GaVJQY0dWdVUxTk1JRWRsYm1WeVlYUmwKWkNCVFpYSjJaWElnUTJWeWRHbG1hV05oZEdVd0hRWURWUjBPQkJZRUZKYUxnMHRPZHBnMzhWeHhLcWliRkc1UwpYRjBTTUc4R0ExVWRJd1JvTUdhaFdxUllNRll4TkRBeUJnTlZCQW9USzNCbVUyVnVjMlVnUjFWSklHUmxabUYxCmJIUWdVMlZzWmkxVGFXZHVaV1FnUTJWeWRHbG1hV05oZEdVeEhqQWNCZ05WQkFNVEZYQm1VMlZ1YzJVdE5qVTMKWkdOa00yTmxNekZpTUlJSWE2WDN0aFpyNUlvd0p3WURWUjBsQkNBd0hnWUlLd1lCQlFVSEF3RUdDQ3NHQVFVRgpCd01DQmdnckJnRUZCUWdDQWpBZ0JnTlZIUkVFR1RBWGdoVndabE5sYm5ObExUWTFOMlJqWkROalpUTXhZakF3CkRRWUpLb1pJaHZjTkFRRUxCUUFEZ2dFQkFLWWVDcVRzeWhzalpZTkFUUE9EUEVRbldhTUcyMGxobGErM0RSOHIKcDNQd2trdUxKeWxXL21rMG55ZzFHdHJaRGVsdjErL2FqWnJsVjlYSTV5cW9sUWlNM3RLOVhuS0F3VjNWK01BWgo2TGZET0k4Q3R1cXlPQkZOS2h0WThGYnVsWTkzYXpIUVpORWc1d2pEdUR4TURNY0ViNDFrUTVpTHhVclNib0wzClllT09MZlJQKzdlcjhVMktSWU5yd014UHBVOTl2eUVWVDEyNVQ0WlFtTVdlQ1FtK0ZsM3FQVmp6RGs5LzB6ck0Kbmk0L1pIenh6cGpTVS9OSGRtdVBWSHE1ZUZLRzJaK0VpdEV1WE5pZHBsWll3YS81UG9wSGxiUkVkVTJLVVNWWgppaFlyKzR5K1JiU1FCNmpwekoyZHlTbU1KektEODlNWWpKRktNOGo3aVlnMDNldz0KLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUV2Z0lCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQktnd2dnU2tBZ0VBQW9JQkFRREt2bFJTNFFQSmJyZFEKNFl5SmR0aUlabWJKc2ZPMzQ0Tk1HanBEcTNKRzhva2hjbTdwTDdBVEdzVW5aSnlHM0hZekY0aUtHRitTbi8zZgpYMStZL1ZLaVN4Mktoc0pJazJ6MnNzMEhEZDN1dHVKcUlFMlJmZnhaTUk5RGRMQzNhNVBBemlGVEJ5b1d5OUFyCkU0alJIOW9lYm4xZWw5cUJDdXdFcFlGNFpLN0ZnZjJNeGpQeW1jaVMwL2ZNa1BlU0ptak1NLzQzam1Kb3N3M3MKaU9DS1NHa2xrRzFseGIvdFdUSnNndnBVSWMyR0xqQzJRT3V4ZWUzeWpMdW9kUERKUHlVVlJoRVFGWjdtWTNxSwoyN1U5OVhWL3JiUkRzQTZYYWg5aWo1S2pjeVZSbk1lcGhTbzVnaHFnRW1hdlNEMVphNWJPeUNlVE43V01yTTZmCm5yNFhPMFhmQWdNQkFBRUNnZ0VBTjRzbUtlQ0llNDV2L1dJVmNQR1V4K1dhQW1iVXVNdkZSRHVwTzdIRUtJaTQKcGVlbVdBOGZBMVRocjNXaVpsWU9zZGVnS2drY1lkeWdIaXFRVTZjUEZQUlVQd2ZGUVVIV1o4MjdXdFBqT2N0egp3eFJmZTkwU25kS3VaUklhZWQyb2lIbFFhdUU3R0N5MU5wL3U2eS81UHo0UTdiSFhoR1BjSGpmRGZSckVRTXByClVQYjVJNGxzeitJVHh5Rm1rQXBsK3hpNCtxYjZhcEJVdDVueHcxeGVreWZ4TWVkUUZLSkNlRHBScFY1TnNEb2UKVllBa3ZveGtBdnRWRVBlQ2U0Mms4L1dLT09tMWhyOTQ4amZmVFJCdVBveGlsbEhuNzcrR3MvdzlEenBuNjJDdwpYdDVaUG1GMWFxR3E2NTduVzM0Q05rZGVxS3Yxc1UyT3FZZVdEcUJFUVFLQmdRRDNHS3VrZDBnZk1tRURaVVQyClE5Q1QybFdsVzNEWXdocmVCVVVwWFFwNFhqZ3FkVE1kTnBUa3l0VXEvWXRjelpQWmtmZzRFZTN2V2d4VXVYNFAKOG5BTDBqWkdPZEZPMEhIQlNtQnVQRitoVDJscE55d0d0S0htaENTUkxyQjlBZlN0Y1FxbVVTSzkwV3RpNmFvUApmZnNCWi93ZVpNTHAwZHBRTU1xTFJwenlud0tCZ1FEU0RJY1FlN1A3VE9ObWM5QW5zbnhpeDJsaXI0QjdZS3p4CmNpNHpwYU1JVlQ0bVRBMi9zZEpMMTZLZWRVN01naHhOdVBLMnRSaW14RUZaOG5FNnFrNmYzMnpQaDFPeXlETjUKRFNQZnVqU0JNdGg5MnZSQkFtaFFpMlNZa002UG5uSSswL0RBRk5rbzFhYnFDQnRQV2ZEbDN3QUpZV2dOQlpGUQpEb0xDM1BZa3dRS0JnUUNWVnRLK0p0MXZCV3ErdTZEdldkTWcyUTkwVGd5bzVMK0tPaE12eWF5L1RPcVROcHc2CjVyY2NoRDVMcWt0bFBsWkNZOGRxVStQRENtQnpnRnhoVlB4RkdMcDJ2UkQwbW1SMkZ2YXJDVkFlMVRqM1AwSWIKbDJaV1JMMDVCY2ZpOWFDa2hyS1NERzE3M2FzU2IvaTVQa0hLK3NiVXM3OWR3OWczS1JYeEVTOWdMd0tCZ0FuVgpSRTFsUFJ1NmticXVHVVNDZW9nMVJaMjFFWksxQitPVnNNd0NLUXV1MGVZQkVYT3o0MkJoaTk5WEpvVTBZaGJSClhhdG45dXQzckllRmJmK05FWGt5Z0dtR3NFaGlUdWFQMHVvYVVYTHE2bStaM0cxZXEzdDV5dy9KVjZJcGpMZWMKUEYwQm5Oam9oNVBWSlZJbHA3MWJIeWxSUWdtNkJQOTJibkNvMzIwQkFvR0JBT0dPc1JKc3FzSWVFOW4zaU9SSgp3Zm1kelFxTG5IMDNxQ3h6MVVPaXFGOURIVDVvc1dsd3FTVnVEb2NyZy91VDI5TThqenZUNE1NUlBQbEFnaDhFClQzUE1aazVEUUF2VFJLam81N3loTjg4Q1JOR2lBUW4rWnkwZFpWOXRjOHdzUE9ZRUFaTkdFQ2ttT3BSNWU4WmgKNlVYWm1MQ0hOeVFMU2VRNmRObEVudk9tCi0tLS0tRU5EIFBSSVZBVEUgS0VZLS0tLS0K</prv>
	</cert>
	<ppps></ppps>
	<dhcrelay>
		<enable></enable>
		<interface>opt3,opt4</interface>
		<server>10.2.0.3</server>
		<carpstatusvip>none</carpstatusvip>
	</dhcrelay>
</pfsense>

```
</details>

<details>

<summary> Firewall de la DMZ</summary>

``` 
<?xml version="1.0"?>
<pfsense>
	<version>23.3</version>
	<lastchange></lastchange>
	<system>
		<optimization>normal</optimization>
		<hostname>pfSense</hostname>
		<domain>home.arpa</domain>
		<dnsallowoverride></dnsallowoverride>
		<group>
			<name>all</name>
			<description><![CDATA[All Users]]></description>
			<scope>system</scope>
			<gid>1998</gid>
		</group>
		<group>
			<name>admins</name>
			<description><![CDATA[System Administrators]]></description>
			<scope>system</scope>
			<gid>1999</gid>
			<member>0</member>
			<priv>page-all</priv>
		</group>
		<user>
			<name>admin</name>
			<descr><![CDATA[System Administrator]]></descr>
			<scope>system</scope>
			<groupname>admins</groupname>
			<uid>0</uid>
			<priv>user-shell-access</priv>
			<bcrypt-hash>$2y$10$z/zWJ6AXlhmYJhh2PIfmfOmY92fPNKQVpfEat0NN1ZbqSGPC6N4ja</bcrypt-hash>
			<expires></expires>
			<dashboardcolumns>2</dashboardcolumns>
			<authorizedkeys></authorizedkeys>
			<ipsecpsk></ipsecpsk>
			<webguicss>pfSense.css</webguicss>
		</user>
		<nextuid>2000</nextuid>
		<nextgid>2000</nextgid>
		<timeservers>2.pfsense.pool.ntp.org</timeservers>
		<webgui>
			<protocol>https</protocol>
			<loginautocomplete></loginautocomplete>
			<ssl-certref>657dc8796464a</ssl-certref>
		</webgui>
		<disablenatreflection>yes</disablenatreflection>
		<disablesegmentationoffloading></disablesegmentationoffloading>
		<disablelargereceiveoffloading></disablelargereceiveoffloading>
		<ipv6allow></ipv6allow>
		<maximumtableentries>400000</maximumtableentries>
		<powerd_ac_mode>hadp</powerd_ac_mode>
		<powerd_battery_mode>hadp</powerd_battery_mode>
		<powerd_normal_mode>hadp</powerd_normal_mode>
		<bogons>
			<interval>monthly</interval>
		</bogons>
		<hn_altq_enable></hn_altq_enable>
		<already_run_config_upgrade></already_run_config_upgrade>
		<ssh></ssh>
	</system>
	<interfaces>
		<wan>
			<enable></enable>
			<if>em0</if>
			<mtu></mtu>
			<ipaddr>dhcp</ipaddr>
			<ipaddrv6>dhcp6</ipaddrv6>
			<subnet></subnet>
			<gateway></gateway>
			<blockpriv></blockpriv>
			<blockbogons></blockbogons>
			<dhcphostname></dhcphostname>
			<media></media>
			<mediaopt></mediaopt>
			<dhcp6-duid></dhcp6-duid>
			<dhcp6-ia-pd-len>0</dhcp6-ia-pd-len>
		</wan>
		<lan>
			<enable></enable>
			<if>em2</if>
			<descr><![CDATA[DMZ]]></descr>
			<ipaddr>10.1.0.254</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</lan>
		<opt1>
			<if>em1</if>
			<descr><![CDATA[INT]]></descr>
			<enable></enable>
			<ipaddr>10.5.0.2</ipaddr>
			<subnet>30</subnet>
			<spoofmac></spoofmac>
		</opt1>
	</interfaces>
	<staticroutes></staticroutes>
	<dhcpd>
		<lan>
			<range>
				<from>192.168.1.100</from>
				<to>192.168.1.199</to>
			</range>
		</lan>
	</dhcpd>
	<dhcpdv6>
		<lan>
			<range>
				<from>::1000</from>
				<to>::2000</to>
			</range>
			<ramode>disabled</ramode>
			<rapriority>medium</rapriority>
		</lan>
	</dhcpdv6>
	<snmpd>
		<syslocation></syslocation>
		<syscontact></syscontact>
		<rocommunity>public</rocommunity>
	</snmpd>
	<diag>
		<ipv6nat>
			<ipaddr></ipaddr>
		</ipv6nat>
	</diag>
	<syslog>
		<filterdescriptions>1</filterdescriptions>
	</syslog>
	<nat>
		<outbound>
			<mode>automatic</mode>
		</outbound>
	</nat>
	<filter>
		<rule>
			<id></id>
			<tracker>1702845001</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>WindowsServerExtranet</address>
				<port>67</port>
			</destination>
			<descr></descr>
			<updated>
				<time>1702845001</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702845001</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702845061</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>WindowsServerExtranet</address>
				<port>445</port>
			</destination>
			<descr></descr>
			<updated>
				<time>1702845061</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702845061</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702795274</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>WebExtranet</address>
				<port>80</port>
			</destination>
			<descr></descr>
			<created>
				<time>1702795274</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702845014</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702795187</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>WebExtranet</address>
				<port>443</port>
			</destination>
			<descr></descr>
			<created>
				<time>1702795187</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702845022</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<type>pass</type>
			<ipprotocol>inet</ipprotocol>
			<descr><![CDATA[Default allow LAN to any rule]]></descr>
			<interface>lan</interface>
			<tracker>0100000101</tracker>
			<source>
				<network>lan</network>
			</source>
			<destination>
				<any></any>
			</destination>
		</rule>
		<rule>
			<type>pass</type>
			<ipprotocol>inet6</ipprotocol>
			<descr><![CDATA[Default allow LAN IPv6 to any rule]]></descr>
			<interface>lan</interface>
			<tracker>0100000102</tracker>
			<source>
				<network>lan</network>
			</source>
			<destination>
				<any></any>
			</destination>
		</rule>
		<rule>
			<id></id>
			<tracker>1702795431</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>WebExtranet</address>
			</source>
			<destination>
				<network>opt1</network>
				<port>443</port>
			</destination>
			<descr></descr>
			<updated>
				<time>1702795431</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</updated>
			<created>
				<time>1702795431</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1702845419</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<created>
				<time>1702845419</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702845461</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1702795954</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>10.5.0.2</address>
			</source>
			<destination>
				<address>WebExtranet</address>
				<port>443</port>
			</destination>
			<descr><![CDATA[LAN access to Extranet]]></descr>
			<created>
				<time>1702795954</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</created>
			<updated>
				<time>1702796242</time>
				<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
			</updated>
			<disabled></disabled>
		</rule>
		<separator>
			<wan></wan>
			<opt1></opt1>
		</separator>
	</filter>
	<shaper></shaper>
	<ipsec>
		<client></client>
	</ipsec>
	<aliases>
		<alias>
			<name>WebExtranet</name>
			<type>host</type>
			<address>10.1.0.2</address>
			<descr></descr>
			<detail><![CDATA[Entry added Sun, 17 Dec 2023 06:39:15 +0000]]></detail>
		</alias>
		<alias>
			<name>FileServerExtranet</name>
			<type>host</type>
			<address>10.1.0.1</address>
			<descr></descr>
			<detail><![CDATA[Entry added Sun, 17 Dec 2023 20:28:48 +0000]]></detail>
		</alias>
		<alias>
			<name>WindowsServerExtranet</name>
			<type>host</type>
			<address>10.1.0.3</address>
			<descr></descr>
			<detail><![CDATA[Entry added Sun, 17 Dec 2023 20:29:15 +0000]]></detail>
		</alias>
	</aliases>
	<proxyarp></proxyarp>
	<cron>
		<item>
			<minute>*/1</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/sbin/newsyslog</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic daily</command>
		</item>
		<item>
			<minute>15</minute>
			<hour>4</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>6</wday>
			<who>root</who>
			<command>/etc/rc.periodic weekly</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>5</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic monthly</command>
		</item>
		<item>
			<minute>1,31</minute>
			<hour>0-5</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 adjkerntz -a</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_bogons.sh</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>1</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.dyndns.update</command>
		</item>
		<item>
			<minute>*/60</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /usr/local/sbin/expiretable -v -t 3600 virusprot</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>12</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_urltables</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>0</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_pkg_metadata</command>
		</item>
	</cron>
	<wol></wol>
	<rrd>
		<enable></enable>
	</rrd>
	<widgets>
		<sequence>system_information:col1:open:0,disks:col1:open:0,interfaces:col2:open:0,log:col2:open:0</sequence>
		<period>10</period>
	</widgets>
	<openvpn></openvpn>
	<dnshaper></dnshaper>
	<unbound>
		<enable></enable>
		<dnssec></dnssec>
		<active_interface></active_interface>
		<outgoing_interface></outgoing_interface>
		<custom_options></custom_options>
		<hideidentity></hideidentity>
		<hideversion></hideversion>
		<dnssecstripped></dnssecstripped>
	</unbound>
	<vlans></vlans>
	<qinqs></qinqs>
	<revision>
		<time>1702845473</time>
		<description><![CDATA[admin@10.1.0.1 (Local Database): Firewall: Rules - disabled a firewall rule.]]></description>
		<username><![CDATA[admin@10.1.0.1 (Local Database)]]></username>
	</revision>
	<gateways></gateways>
	<captiveportal></captiveportal>
	<dnsmasq></dnsmasq>
	<ntpd>
		<gps></gps>
	</ntpd>
	<cert>
		<refid>657dc8796464a</refid>
		<descr><![CDATA[GUI default (657dc8796464a)]]></descr>
		<type>server</type>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUViekNDQTFlZ0F3SUJBZ0lJTW82QXhNYzBVdWd3RFFZSktvWklodmNOQVFFTEJRQXdWakUwTURJR0ExVUUKQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlRaV3htTFZOcFoyNWxaQ0JEWlhKMGFXWnBZMkYwWlRFZQpNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOVGRrWXpnM09UWTBOalJoTUI0WERUSXpNVEl4TmpFMU5UVXpOMW9YCkRUSTFNREV4TnpFMU5UVXpOMW93VmpFME1ESUdBMVVFQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlQKWld4bUxWTnBaMjVsWkNCRFpYSjBhV1pwWTJGMFpURWVNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOVGRrWXpnMwpPVFkwTmpSaE1JSUJJakFOQmdrcWhraUc5dzBCQVFFRkFBT0NBUThBTUlJQkNnS0NBUUVBdU9pK3JJbW0vL2dOCjRETjhKTUxKajkrdUN5QWloaG5JVjc2cHg2dS9lYlFGaGRETU1iODNoMXFaNS9QRkhoRko3WlpGSFJyaVExZzEKU1pNOFI0VzVuT3ZwRE5lVHdqVm9ucC9mWEdFMFNhRDRqZkZZU1U1VzZ5NHIrdHFOMTJrQytQSnFnMHNNbUhHTwpzNHVpWFI4NDM2UmdmcllVZzNobEZxK0gwMVpCZ1hnZWNXeHZYU3kwWnduSkRqaFVVTW81bnJhcTJyVzh3RW9lCkRUenZlWURhN3c0a0Z0Y0gyYXdQUjJuVVZubnhKdXlKMmM0eHExMVJLT09SOWZSWDJYVjVNbTRDcWhhcm9IOEsKandvUzI3bkdEUjM2c3k0eUt2Mmd0a3ZuQjFCcHN4VHQyempuaGt1UGhBbTJxS3cvKzRnRE9HcEp6VUI2eDlSdApTaHJiNjM0MmJ3SURBUUFCbzRJQlB6Q0NBVHN3Q1FZRFZSMFRCQUl3QURBUkJnbGdoa2dCaHZoQ0FRRUVCQU1DCkJrQXdDd1lEVlIwUEJBUURBZ1dnTURNR0NXQ0dTQUdHK0VJQkRRUW1GaVJQY0dWdVUxTk1JRWRsYm1WeVlYUmwKWkNCVFpYSjJaWElnUTJWeWRHbG1hV05oZEdVd0hRWURWUjBPQkJZRUZIbHlUVXlRVFR3OEFUcFRRRVo2b3dNWQpNMjlJTUc4R0ExVWRJd1JvTUdhaFdxUllNRll4TkRBeUJnTlZCQW9USzNCbVUyVnVjMlVnUjFWSklHUmxabUYxCmJIUWdVMlZzWmkxVGFXZHVaV1FnUTJWeWRHbG1hV05oZEdVeEhqQWNCZ05WQkFNVEZYQm1VMlZ1YzJVdE5qVTMKWkdNNE56azJORFkwWVlJSU1vNkF4TWMwVXVnd0p3WURWUjBsQkNBd0hnWUlLd1lCQlFVSEF3RUdDQ3NHQVFVRgpCd01DQmdnckJnRUZCUWdDQWpBZ0JnTlZIUkVFR1RBWGdoVndabE5sYm5ObExUWTFOMlJqT0RjNU5qUTJOR0V3CkRRWUpLb1pJaHZjTkFRRUxCUUFEZ2dFQkFFWlczM2xWSkpVUGZPUDNJajFTVHF2anFYQWVlWXJmYWdVYUVNN20KTE4zU0I0VVhndUlBVWV3dUpNejZ5Rzhkb0RyVjRtWm5UK0J4ZWhUNDMwd21sWGtZdDVxQVRLQThqZHB2TFhtNwp5aTVpWVJpYTQvKzJzekV2QS9wQlBTTnBtTkJCdGlSb0pGbE1DbU9SajAxb1Urd1U2RjZVOEs5NTNhVDltZHVxCmVQZUFFRjhtU2RhcHpNRmhUOTgwWldOZnQ3ZjZxenc1S0Q2MHBZaXg0Y2NNZ2poVGltTUZIN3F4N3RjV212TGwKT3VxN0xjOFhvOU9nMWdxMVVSWW80MXlMdHg0OU1hUFZmd0JHSWRJMDhCNVQ2TCtlMDlycm1CVGZyZit5aVAxcQpndG13eUhoRWpPcXBiZXVCb0ovNUdheWYzbWtkd3p5Z2hNRmFxR2g5VUV3RlYwZz0KLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUV2UUlCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQktjd2dnU2pBZ0VBQW9JQkFRQzQ2TDZzaWFiLytBM2cKTTN3a3dzbVAzNjRMSUNLR0djaFh2cW5IcTc5NXRBV0YwTXd4dnplSFdwbm44OFVlRVVudGxrVWRHdUpEV0RWSgprenhIaGJtYzYra00xNVBDTldpZW45OWNZVFJKb1BpTjhWaEpUbGJyTGl2NjJvM1hhUUw0OG1xRFN3eVljWTZ6Cmk2SmRIempmcEdCK3RoU0RlR1VXcjRmVFZrR0JlQjV4Ykc5ZExMUm5DY2tPT0ZSUXlqbWV0cXJhdGJ6QVNoNE4KUE85NWdOcnZEaVFXMXdmWnJBOUhhZFJXZWZFbTdJblp6akdyWFZFbzQ1SDE5RmZaZFhreWJnS3FGcXVnZndxUApDaExidWNZTkhmcXpMaklxL2FDMlMrY0hVR216Rk8zYk9PZUdTNCtFQ2Jhb3JELzdpQU00YWtuTlFIckgxRzFLCkd0dnJmalp2QWdNQkFBRUNnZ0VBRVd2SUx4eEc4aDNPUE4zTTUrKzhLc1J4c3RXanV3dXB6dTZGTTIwd2ZJaGoKN3RBVnRPZ2xsS2lLRUlyc2V1RTVIRnZJaGkzMnZFNk9zckJmQVFRTjBVVitydm1PajhFVmFzQjRQRTFpTGordQp1enpPU3hYSTVaNXpnVTVmQjdqNmtUYlJweTRHY1VSZG8vZlhZN3VoMFp3OGhTT2xlaDk1TXJKMTh3alE0aUFrCkVVbFBmYnU2WWQ4MHNuZCt6cGVCZThMK0V6WnRzUm9qU09mOHdWNENVL0dwS3I3NEtNeUY3MnQrOFJTaE0vdFMKSElrT3dmdW43OGR0clo1Z1RLYlZjcEhJYUh6UzljUU14NlZ1SXdWMzRrcGVGaGx4Z2JIaTU3UWp5Yld5RFBYegp2OTlPbmF2R0lxRFJKRzAvaVVVeDdVTW5HZzlHb0FKb1FVN0FKSDYzaVFLQmdRRDlUM2lpUVFiQUkraGtsRGRkCmNIbVNQcHVMejRPc3JOSGdsZ3ZMOVhuTmRTa3RKOXZWOVFYRjN1REVDR1o4T0dGTW93Rys5b2FnUnJmTUpFZncKOUtBOUJ3bXdmYys0YndFUWpqRnovV0xnTGxON1RnN21ibnpIcVlBZHVjSGdxeDNmOFFUam12cEFXTURlb1RINAorTkQ1SVBmMkVLQjJXb2hMREVuL0JYSzNPUUtCZ1FDNjMxbTk3dmV6Sk5HandtZzdZdnlXdlEvcHNpTXordGxZCm1aS0xWdmdvL01RYUxkblg5QllPTkdGcGdUeFluQVBkbHpBbU5aNmVWUnNtRVlWWlpiQVByNThucE1ZQ1NBYVIKUTl2aVhtaGJYQTMxcElrTzNiZkhnaURkUmNpWEpGMlpXdDdsak0vckFQUjdCYjJuSGJlWFNjd29YQ2FYYjI1cApNVnROZnYveTV3S0JnRlA0YlRmME1HV3ZRWkZkNU1DUDBXMGVYZmZKMFkrRE5vdXBrYjJKNFZldmQvZmxGNlhrCmRJWjBiTFB2U1BIeXlxWlovdkVyemRNQnZsbm95UVJpUTJBWG5pbW9leHhiaDlIU0lTaWZIWkROS3BWY2Vlbi8KUkZQM3AyV3pOMGJmMHFaeXdqa2xIY0lJNmQ2ak51cWVxTDk5STFXcGkxZlFpUSsvd2lQTXpZdFpBb0dBTmhkVQppSy9WTHh1bk92bVk1aWUrNlhzTVVoN29KYkdrbkFySDZtRmdMNjBLcm5FN0wxRk4yUXE4YjZlaTZoc3UyME5hCkFwVmV0b0gzKzhyeWlHL3d5SG1UWGd4SjdIc2d1NGVpN0NGYm42WkR2Q2pHSzNGdU11ZXR6NTdWY3pwcGhXeFMKUEt2SHUwUnBmL3FuYk9vakxEMkdST0Izb3puMEFhcnh2THJZSjEwQ2dZRUE4UHIwWFQySk9URzRGanhXL1h1TAo4d1ErWmNwSnQyWTY3b0hEd3RvaUx6NDdZK0Vwd3JXaE1lQ2VYRElCVFU4RlVPbWFvcTQ3c0lqZG9hT1hITktyCjNHdjBvVGFnaDBlamdPOGNGOGdyWCtsOG1NcUJ4V2lta2pUaUhKbVE4WTRZZTFVcjhib2ZTKzhaSzlVVW1QMlgKV3NtR3FHTEZ4bVdNU3JucHNkbkllNUU9Ci0tLS0tRU5EIFBSSVZBVEUgS0VZLS0tLS0K</prv>
	</cert>
	<ppps></ppps>
</pfsense>

```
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
