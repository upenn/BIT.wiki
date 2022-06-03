## axis

axis is our REDCap server, for more information see [REDCap](REDCap).

## bblrepo1

bblrepo1.pmacs.upenn.edu (previously psycha1.med.upenn.edu) is our data repository server.

bblrepo1 is a PMACS server and is used for automated data dumps from our databases (Oracle, WebCNP, REDCap) and customized data dumps for investigators for active studies which are eventually loaded in Tableau as well. This server uses your PMACS username and password.

bblrepo1 is HIPPA compliant PMACS data repository server.

There are two ways to login:

**Connect via F5**
* Open a terminal
* ssh -Y pennkey@172.16.32.176
* When prompted enter PMACS password

**Connect via PMACS VPN**
* Open a terminal
* ssh -Y pennkey@bblrepo1.pmacs.upenn.edu
* When prompted enter PMACS password

## Saturn

Saturn is our file server.