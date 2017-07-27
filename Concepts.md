This page globally explains the features and concepts of the system.

# Network

The basic idea of this project is to give the capability to any process to access to services, events and data shared by other processes in the network.
Any process that registers in the network will be able to access to these sevices/events/data, without having to know where they are implemented, or which entity is providing them.
In the same way, a registered process can provide services and data to the other processes of the network.

Hierarchically speaking, a network is structured like this:
* Running code units are identified as processes.
* A process is running on a host
* Hosts are gathered in a domain
* Domains are interconnected in a Network

# Domains

A domain is representing a place where hosts are physically located.
For example, a first domain could represent your home, while another can represent your workplace.
For mobile hosts (laptops, mobile devices...), when they're not connected to an identified domain, they are considered to be in the www domain (Wild Wild West).

# Hosts

An host can be any computer or device running an operating system, and able to connect to a domain.
This can be a laptop, a desktop, a smartphone, a tablet, a smart TV, etc...