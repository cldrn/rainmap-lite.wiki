Welcome to the rainmap-lite wiki!
##What is Rainmap Lite?
RainmapLite is a simple Django web application for running Nmap scans from any web browser. It has a responsive interface allowing users to schedule scans easily from any mobile device.

##How does it work?
The Django application stores the Nmap commands to execute in a SQLite database. Another script reads the commands and executes them periodically as configured by the user. Reports are sent via email so access to a SMTP server is required (Gmail is fine...).

##What other pages can I found on the wiki?
* [Scanning profiles](https://github.com/cldrn/rainmap-lite/wiki/Scanning-profiles "Scanning profiles")
* [Installation instructions](https://github.com/cldrn/rainmap-lite/wiki/INSTALL "Rainmap lite installation instructions")
* [FAQ](https://github.com/cldrn/rainmap-lite/wiki/FAQ "FAQ")