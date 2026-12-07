\# Lab Setup



\## Environment



The lab is running on my Windows 11 machine using Oracle VirtualBox, with Ubuntu installed as a virtual machine. Splunk Enterprise is installed directly on the Ubuntu VM.



| Component | Setup |

|---|---|

| Host machine | Windows 11 |

| Virtualisation | Oracle VirtualBox |

| Virtual machine | Ubuntu |

| SIEM | Splunk Enterprise |

| Log source | `/var/log/auth.log` |

| Index | `main` |

| Sourcetype | `linux\_secure` |



\## Splunk installation



I installed Splunk Enterprise on the Ubuntu VM and configured it to run under a dedicated `splunk` user.



Splunk Web is accessed through the browser at:



`http://localhost:8000`



\## Log ingestion



I configured a file monitor input in Splunk to collect authentication events from:



`/var/log/auth.log`



The input was configured with:



\- \*\*Index:\*\* `main`

\- \*\*Sourcetype:\*\* `linux\_secure`

\- \*\*Host:\*\* `ubuntu-splunk`



I checked that the events were arriving successfully using the following search:



```spl

index=main source="/var/log/auth.log"

```



The events appeared in Splunk with the expected host, source and sourcetype fields.



\## SSH setup



I also installed and enabled the OpenSSH server on Ubuntu so I could generate SSH authentication events for testing.



The service was enabled using:



```bash

sudo systemctl enable --now ssh

```



I used localhost connections for the controlled login-failure tests described in the investigation and detection documentation.

