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