Welcome to the FAQ page!

#### How is lift different than port mapping software, like "nmap"?
Port mapping software has a different goal; it focuses on what network services are available returns data from those ports. Port mapping software is mostly discovery-driven, with identification being a secondary or tertiary goal. Lift focuses on identification of devices, rather than the discovery of what services are running. Lift assumes services are running on whatever port you specify. THIS IS NOT A REPLACEMENT FOR PORT MAPPING SOFTWARE. Like most tools, lift is built to be part toolbox. Rather than build a swiss army knife, lift is designed to be a single tool with a defined scope such as a hammer or a screw driver. A toolbox should be like [masscan](http://tools.kali.org/information-gathering/masscan) for massive scans, [nmap](https://nmap.org/) for service enumeration/port mapping, lift for identification. 

#### Is lift legal? 
Do knives kill people? No. People with knives do. This is a tool. Wield accordingly.

#### How fast is the lift tool? 
 TBD


## Glossary
#### low impact
Low impact could also mean low interaction. The goal of this was to be a quick and quiet way to identify devices without the devices knowing. Originally, lift used only default ssl certs to detect devices, which is the lowest possible interaction. Due the way lift is written, detection via SSL will not generate a log entry in most cases. How? It does this by opening an SSL/TLS socket connection, negotiating the cert and disconnecting. If this yields no results, it will do a get request to port 443. If that fails then a get to port 80. The goal is to not be noisy. Also, some IoT devices do not respond well to nmap and topple over if heavily port scanned. 

#### quiet/noisy 
TBD

#### devices topple over
TBD

#### devices know
Stay tuned for an example of a log file on a device that is being scanned by nmap. 
