SystemDashboard intends to provide a comprehensive go-to web application which is enough to prevent ssh logins to a terminal to find out what's wrong or just check on the current status of a system. 

It should be an easy choice to use SystemDashboard regardless of platform due to the multi-platform** support and the zeroconf** integration.

** in development

## Current features

- Monitor CPU, Memory and Load average live (1s, 10s, 10s update frequencies)
- Monitor system temperature and other sensors (fan speed in the works)
- Monitor network listeners, incoming connections, near-by systems, traffic. 
- Monitor disk usage, temperature, read/write speeds
- Monitor user logins and lastlog 
- Monitor top (CPU/Memory) running processes
- Stream log files
- Monitor RAID status and rebuild status

(We will need to add some screenshots here)

## In development

- Reboot the server
- Authentication via PAM
- SMART disk support
- Zeroconf & sibling awareness 

### Authentication & Authorization

We want to be able to authorize all users registered in the system to be able to view at least something of that system. We may therefore need to restrict the features depending on a) who is running system dashboard, and b) whether or not that user has sudo access. 

Authorization means that the user should only be allowed to view what is rightfully theirs to view, but if the user is effectively a sudo superuser, then they should be allowed to view anything. 

### Sibling awareness 

Each SystemDashboard will announce itself via zeroconf, and will listen for zeroconf broadcasts, each UI will link to the other siblings via the homepage allowing you to seamlessly switch between different systems. This awareness between siblings means that each browser instance can monitor all of the servers on the network generating an alert if one of the servers goes offline. 

The intention here is to have the clients operate using a "buddy" system, where the user can receive the most information possible with the minimum effort. 