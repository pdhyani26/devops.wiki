## NAGIOS
Nagios is one of the monitoring tools that is used for Continuous monitoring of systems, applications, services, and business processes etc. in DevOps culture. In the event of a failure, Nagios can alert technical staff of the problem, allowing them to begin remediation processes before outages affects business processes, end-users, or customers. With Nagios you don’t have to explain why an unseen infrastructure outage affect your organization’s bottom line.
## Files are installed here (for nagios 3):

/etc/nagios3 

/etc/nagios3/conf.d

/etc/nagios-plugins/conf 

/usr/share/nagios3/htdocs/images/logos
 
/usr/sbin/nagios3 

/usr/sbin/nagios3stats

## Version(for current reference): Nagios Core 4.4.1****
## Port number: 5666, 5667 and 5668
## Features:
Attempts to distribute the server load of running Nagios (for larger sites) and the load placed on devices being checked.
Utilizes topology to determine dependencies: Nagios differentiates between what is down vs. what is not available. For example:
A router may be defined as a parent for a server.

•	Now Nagios checks for server and marks it as down.

•	It then checks the parent (in our example, the router)

•	If parent is also down, then server is marked as unreachable.

•	If Parent is up, the server is marked as really down.

## Service state: 

When configuring a service you have the following notification options: 

•	d:> DOWN: The service is down (not available) 

•	u:> UNREACHABLE: When the host is not visible 

•	r:> RECOVERY: (OK) Host is coming back up 

•	f:> FLAPPING: When a host first starts or stops or it's state is undetermined. (learn how flapping is done)

•	n:> NONE: Don't send any notifications

By default Nagios does a node check 3 times before it will change the nodes state to down.
Periodically Nagios checks each service for each node and determines if state has changed. State changes are: 

•	CRITICAL 

•	WARNING 

•	UNKNOWN

There can be soft and hard states as:

In case of the SOFT state, the service or host check results are not OK or not up to the mark, even in case if service check has not been rechecked the number of times that are specified for it (Parameters: Set in /usr/local/nagios/etc/nagios.cfg) moreover the times that is being specified by the max_check_attempts directive. Recovery of the component from such Soft error is called Soft Recovery.
When a host or service check result is not ‘OK’ and it has been checked for the number of times, specified by the max_check_attempts directive in the host definition(Parameters: Set in /usr/local/nagios/etc /nagios.cfg), then this error is known as Hard Error. Recovery of any service from this error is known as Hard Recovery.
For each state change you can assign: 

•	Notification options (as mentioned before) 

•	Event handlers (scripts, actions to take)

Services check(s) only happen when a node responds (ping check or “is_alive” is yes):

## State stalking: 
It is used for logging purpose in Nagios. When stalking is enabled for any service or host then Nagios watch it very carefully and store any changes that if found in the check result of that resource.

## Active and passive check:
The major difference between active and passive check is that Active checks are initiated by Nagios itself, while Passive checks are performed by external applications.

## Few Configuration Files:

•	cgi.cfg :>  Controls the web interface and security options. 

•	commands.cfg :> The commands that Nagios uses for notifications. 

•	nagios.cfg :> Main configuration file. 

•	conf.d/* :>  All other configuration goes here!

## NRPE (Nagios Remote Plugin Executor): 
NRPE or Nagios remote plugin executor is designed to allow execution of plugins on remote Linux or UNIX based machines. These plugins are executed to monitor the usage of CPU load and memory usage like a local resource of remote machines. It is required as this information is not usually exposed publicly to an external machine and for this purpose, NRPE agent is installed on remote machines.
NRPE add-on or plugin has two components that work together to perform the task:

•	A ‘**check_nrpe**’ plugin that resides on the local machine and it is used for monitoring

•	The NRPE daemon that can run on remote machines

**Plugins** are basically scripts of Perl and Shell that can be run through the command line to check the service status of the host. Nagios can also use the result of the plugins that determine the present status of host or services of the network.

On a server, Nagios either **runs as a service or daemon**. Plugins that resides on the same server are being run by the Nagios; basically, they contact the hosts or servers of your network or on the internet. We can check the status by web interface; even notifications can also be received by email or SMS when something happens.

**Nagios is object oriented:** Nagios has object configuration format where you can create object definitions that can inherit the properties from other hostnames or object definitions. In this way, you can specify the component relationships easily. The components are considered as objects by the Nagios.
The three variables that affect recursion and inheritance are:
•	Name
•	Use
•	Register
Here, Name is just a placeholder that can be used by the other objects. Use variable can be used to define parent object, whose properties are to be used. Registers are also used for storing values that can be either 0 or 1. Register values cannot be inherited.

