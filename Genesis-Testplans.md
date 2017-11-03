# Genesis Testplans

This wiki covers the details about the coverage offered by various test plans. Please note that the detailed steps to run a test plan are given in [README.md](https://github.com/Zimbra/zm-genesis). 

## 1. [conf/genesis/HA/ALLmultinodefoss.txt](https://github.com/Zimbra/zm-genesis/blob/develop/conf/genesis/HA/ALLmultinodefoss.txt)

This has the list of all the testcases that work with multinode setup.

### Environment used:

`Node1: Proxy+MTA+LDAP`    
`Node2: Mailbox`       

`Build: 8.8.3.GA.1872.UBUNTU16.64 FOSS`  

### Execution summary:

`Approx execution time: 2 hours`                                                                                                         
`Test Cases: 324`   
`Total Actions: 5342`   
`Expected failures: 0` _(as per environment mentioned above)_

### Coverage offered:

* Various IMAP commands that are supported in RFC with both NIO off and on
* IMAP Search sanity
* IMAP extensions such as catenate, literalplus etc
* Shared folder sanity with different IMAP commands
* POP3 sanity
* Install sanity that validates various installation artifacts 
* In-depth testing of zmprov with available switches
* Sanity of lot of critical utilities zmmailbox, zmsoap etc
* sanity of various services such as zmmailbox, zmproxyctl etc
* Sanity of different types of admin utilities

## 2. [conf/genesis/HA/ALLsinglenodefoss.txt](https://github.com/Zimbra/zm-genesis/blob/develop/conf/genesis/HA/ALLsinglenodefoss.txt)

This has the list of all the testcases that work with singlenode setup.

### Environment used:

`Node1: All services`     
`Build: 8.8.3.GA.1872.UBUNTU16.64 FOSS`      

### Execution summary:

`Approx execution time: 5 hours`                                                                                                         
`Test Cases: 422`   
`Expected failures: 0` _(as per environment mentioned above)_

### Coverage offered:

* Various IMAP commands that are supported in RFC with both NIO off and on
* IMAP Search testing
* IMAP extensions such as catenate, literalplus etc
* Shared folder sanity with different IMAP commands
* POP3 protocol sanity
* Install sanity that validates various installation artifacts 
* In-depth testing of zmprov with available switches
* Sanity of lot of critical utilities zmmailbox, zmsoap etc
* sanity of various services such as zmmailbox, zmproxyctl etc
* Sanity of almost all the admin utilities available with FOSS build

## 3. [conf/genesis/HA/UATmultinodefoss.txt](https://github.com/Zimbra/zm-genesis/blob/develop/conf/genesis/HA/UATsinglenodefoss.txt)

This has the list of user acceptance tests. The same testplan can be run against a single node installation as part of acceptance testing.

### Environment used:

`Node1: Proxy+MTA+LDAP`    
`Node2: Mailbox`       

`Build: 8.8.3.GA.1872.UBUNTU16.64 FOSS`  

### Execution summary:

`Approx execution time: 1 hour`                                                                                                         
`Test Cases: 127`   
`Total Actions: 2328`   
`Expected failures: 0` _(as per environment mentioned above)_

### Coverage offered:

* Basic IMAP protocol sanity
* POP3 sanity
* Basic Install sanity 
* Sanity of admin utilities 
