# PATTERNS MOTIVATION

## FACADE PATTERN 
The facade pattern is used to hide the complexity from the user. In our case, the user can reach a single method (authenticate()) which activates the whole system. Although the user could log in the system without facade pattern, in order to decrease the number of the process, to serve an easy to use the system and to provide a logical flow, facade pattern is implemented.
### PARTICIPANTS
* Facade:
	* OperatingSystem
* Subsystem Classes: 
	* LocalAPIPluggableAuthentication
	* LdapAPIPluggableAuthentication 
	* KerberosAPIPluggableAuthentication 


***

## ITERATOR PATTERN 
Iterator pattern is used to access the elements of a collection. In our case, we have a general collection which contains users defined in OS. In order to find a user from the collection, users are iterated one by one in findUser() and getUid() methods.
### PARTICIPANTS
* Iterator: 
	* AbstractIterator
* Concrete Iterator: 
	* Iterator
* Aggregate:
	* AbstractCollection
* Concrete  Aggregate:
	* Collection

***


## ADAPTER PATTERN 
The adapter pattern is used to connect incompatible interfaces. In our case, we have three API classes which are Local, LDAP, and Kerberos, and also one interface. In order to reach these three classes over a single class, the adapter pattern is implemented. Each class has an adapter and these adapters are created as a singleton. Adapters extend classes and implement the interface. Methods in each class orient the flow to the Authenticator Mechanism which template method is used in. In this case, the adapter pattern and template pattern are used intertwined. Access is provided to functions in different classes over a method (authenticate()) by courtesy of the adapter pattern. 

### PARTICIPANTS
* Target:
	* PluggableAuthentication
* Adapter:
	* LocalAPIPluggableAuthentication
	* LocalAPIPluggableAuthentication
	* LocalAPIPluggableAuthentication
* Client: 
	* OperatingSystem
* Adaptee: 
	* LocalAPI
	* LdapAPI
	* KerberosAPI

***

## TEMPLATE PATTERN
The template pattern is used to define a structure and the sequence of the algorithm. In our case, since the template pattern and the adapter pattern are used intertwined, methods in extended classes by adapter are proceeded step by step in the template method. When a distinction between classes (Local, LDAP, and Kerberos) is encountered, that different method is defined as abstract, template pattern is extended in class, and the function can be written in different ways. Although we have three different authentication APIs in our system, the code flow of each API is the same in our Project. Therefore, the flow is planned as the following. First, the user is found in the database and his/her password is matched. Then, to be implemented methods are defined by concerned API. Since userFind() and verifyPassword() are the same in all APIs, they are identified as final. The special method of APIs (isloggedin()) is defined as abstract.

### PARTICIPANTS
* AbstractClass:
	* AuthenticationMechanism
* ConcreteClass:
	* LocalAuthenticator
	* LdapAuthenticator
	* KerberosAuthenticator


***

## SINGLETON PATTERN
Singleton pattern is used to ensure that only a single object is created in a class. In our case, all adapters are created as a singleton. In each adapter, there is only one object. Since classes’ constructors are private, the new() method cannot be used. Therefore, firstly an object which is assigned as “null” is created and then a getInstance() method is defined for each access role code.

### PARTICIPANTS
*  LocalAPIPluggableAuthentication,
*  LdapAPIPluggableAuthentication,
*  KerberosAPIPluggableAuthentication


***
