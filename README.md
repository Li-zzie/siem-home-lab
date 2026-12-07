\# SIEM Home Lab



\## Project overview



I've been building a small home SIEM lab to get some practical experience with security monitoring and SOC-style investigations.



The aim was to set up Splunk, get Linux authentication logs flowing into it, and use the data to investigate activity, identify failed login attempts and create detections.



I wanted to get hands-on with the sort of tasks involved in monitoring and investigating suspicious activity, rather than just learning the theory.



## Environment

- **Host machine:** Windows 11
- **Virtual machine:** Ubuntu (Oracle VirtualBox)
- **SIEM:** Splunk Enterprise
- **Log source:** Ubuntu authentication logs (`/var/log/auth.log`)
- **Index:** `main`
- **Sourcetype:** `linux_secure`

## What I've built

- Installed and configured Splunk Enterprise on an Ubuntu virtual machine.
- Configured Splunk to monitor and ingest Linux authentication logs.
- Used SPL to search and investigate authentication activity.
- Investigated successful and failed authentication events.
- Extracted usernames and source IP addresses from SSH login failures.
- Created a search to identify repeated failed SSH login attempts.
- Built a Splunk dashboard to display failed SSH login activity.
- Created a scheduled alert to detect repeated failed login attempts.


## Testing and investigation

After configuring log ingestion, I explored the authentication events being collected, including successful sessions, failed logins and SSH activity.

I found four failed authentication events for my splunk account. These were from when I'd initially been trying to sign in to Ubuntu and had entered my password incorrectly.

I also looked at successful session activity, including graphical login sessions, sudo, pkexec and recurring CRON activity.

To explore SSH authentication, I enabled the SSH service on Ubuntu and generated controlled failed login attempts by connecting to localhost using an invalid username.

The first test produced one failed SSH login from 127.0.0.1. I then generated five additional failed attempts to test a repeated-login detection search. This returned six failures in total from the same local address.

## Detection and monitoring

I created an SPL search to identify five or more failed SSH password attempts from the same source IP address.

I used this search to configure a scheduled Splunk alert, running every five minutes and triggering when matching results were found. I confirmed that the alert was enabled and appeared in Splunk's Triggered Alerts.

I also created a dashboard called SSH Security Monitoring, containing four panels:

- Total failed SSH logins

- Failed SSH logins over time

- SSH failures by source IP

- Failed logins by IP and username


## Screenshots

- SSH Security Monitoring dashboard

- SSH detection search

- Triggered alert


## Project documentation

- Lab setup

- Authentication investigation

- SSH detection and monitoring

> 💗  \*\*A little work in progress\*\*

>

> This is an ongoing project! I've started with Linux authentication monitoring and SSH login detection, and I'll be gradually expanding the lab as I explore more security monitoring and investigation techniques.

