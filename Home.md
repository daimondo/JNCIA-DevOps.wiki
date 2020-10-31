# **JNCIA-DevOps Study Notes**

## **Junos Automation Stack**
Automation Overview:

**jsd process** is responsible for the JET API. The JET API provides the ability for 3rd party vendors to create compatible applications that utilise the JET API. Makes writing API for Routing Protocols Daemon / Interfaces Daemon / Firewall Daemon easier and consistent. 
**mgd process** is the management process. The XML API and YANG run on top of this process. NETCONF, REST API, CLI, and Python/SLAX on-box run on top XML API. NETCONF also runs on top of YANG. 
Ansible & Salt are automation tools that run on top of Python, PyEZ. 
Puppet & Chef are automation tolls that run on top of Ruby and RubyEZ. These both require Agents to be configured on the remote devices. 

**XML **Request:
<rpc>
     <get-software-information>
     </get-software-information>
</rpc>

Response:
<rpc-reply>
          <software-information>
             ...
             <junos-version>18.1R1.9</junos-version>
             ...
          </software-information>
</rpc-reply>

**REST API** Request:
curl http://192.168.1.1:3000/rpc/get-software-information -u "admin:admin123" -H "Content-Type: application/xml" -H "Accept: application/xml"



## **XML & Xpath**


## **XML API & NETCONF**


## **JSON & YAML**


## **Ansible**


## **Python**

## **Junos PyEZ**


## **Junos REST API**


