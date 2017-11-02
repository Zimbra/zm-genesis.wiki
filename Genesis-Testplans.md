# Genesis Testplans

This wiki covers the details about the coverage offered by various test plans. Please note that the detailed steps to run a test plan are given in README.md. 

## 1. conf/genesis/HA/ALLmultinodefoss.txt

This has the list of all the testcases that work with multinode setup.

### Environment used:

`Node1: Proxy+MTA+LDAP`    
`Node2: Mailbox`

### Execution summary:

`Approx execution time: 2 hours`                                                                                                         
`Test Cases: 324`   
`Total Actions: 5342`   
`Expected failures: 0`

### Coverage offered:

* Various IMAP commands that are supported in RFC with both NIO off and on
* IMAP Search sanity
* IMAP extensions such as catenate, literalplus etc
* Shared folder sanity with different IMAP commands
* POP3 sanity
* Install sanity that covers  
* In-depth testing of zmprov
* Sanity of lot of critical utilities zmmailbox, zmsoap etc
* sanity of various services such as zmmailbox, zmproxyctl etc
* Sanity of different types of admin utilities


