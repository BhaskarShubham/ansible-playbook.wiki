
# RIL Jio JCP App Server & Edge Node Run Book

The purpose of this Run Book is to explain how to install App Server and Edge Node on JCP Servers.
Below table matrix defines the list of components installed on servers with their versions.

| **Software** | **Version** |
|:-----------|------------:|
|   Java 1.7 (Hadoop Nodes & Edge Node)    |    jdk-7u75   |
| Java 1.7 (App Server) | jdk-7u79 |
| Apache Tomcat | 7.0.59 |
| Apache Webserver | 2.2.15 |
| vsftpd | 2.2.2 |
| FTP client | ftp-0.17-51.1 |


Below table matrix defines the location where the components are to be installed on each App Servers. 

| **Software to be Installed** | **Location** |
|:-----------|------------:|
|   Java   |    /u01/app/oracle/java/jdk1.7.0_79   |
| Apache Tomcat (two Instances) | /data/tomcat-jcp1, /data/tomcat-jcp2 |
| Apache Webserver | /etc/httpd/ |

**Operating System** : Centos 6.6

**Binaries Available**: /root/JCPbinaries


##Installation of Java

Java binary is present under `/root/JCPbinaries`. Extract `jdk-7u79-linux-x64.tar.gz` on following location `/u01/app/oracle/java/`.

Execute following commands to install Java after extraction of java binary to its desired location.
`alternatives --install "/usr/bin/java" "java" “/u01/app/oracle/java/jdk1.7.0_79/bin/java” 1`

If you have multiple versions of Java installed, you can list all of them and then make a choice using the following command-
`alternatives --config java`

Set **JAVA_HOME**: Add the following commands to your environment file

`export JAVA_HOME=/u01/app/oracle/java/jdk1.7.0_79/bin/java/jdk
export PATH=$PATH:$JAVA_HOME/bin
`

Make Symbolic link `/opt/java` for `/u01/app/oracle/java/jdk1.7.0_79/`


##Installation of Apache (Webserver)

Centos 6.6 comes with Apache installed already with 2.2.15, check if system doesn’t have Apache installed then install Apache 2.2.15 (Latest Version till date for Centos 6.6)

Install RPM file `httpd-2.2.15-39.el6.centos.x86_64.rpm` present in `/root/JCPbinaries`.
`rpm -i  httpd-2.2.15-39.el6.centos.x86_64.rpm` this will install to its default location `/etc/httpd`.

Make following changes in /etc/httpd/conf/httpd.conf file-

Search for `ServerTokens` and set to `Prod`

Search for `IfModule prefork.c` and set `MaxClients  500`.

Search for `ServerSignature` ans set it to `Off`.

Set following at the end of the file -

`<Proxy balancer://loadBalancer>`

   `BalancerMember ajp://localhost:8091 route=tomcatA  loadfactor=50 timeout=500`

   `BalancerMember ajp://localhost:8092 route=tomcatB  loadfactor=50 timeout=500`

`</Proxy>`

    ProxyPass / balancer://loadBalancer/ lbmethod=byrequests stickysession=JSESSIONID|jsessionid nofailover=Off

    ProxyPassReverse / balancer://loadBalancer/


For more details check httpd.conf file on any existing App Server in any environment.

 








