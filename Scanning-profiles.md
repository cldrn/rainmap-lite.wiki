#Rainmap Lite Scanning Profiles
This page lists all the available scanning profiles shipped with Rainmap Lite. 

##Contributions
Do you have an awesome scanning command I missed? Please contribute to the project by sending your scanning profile and I'll add it to the database.

##Available Scanning Profiles
###DNS Enumeration Scan
```
-sn --script dns-brute
```
###Fast scan
```
-F -n -T4 --max-retries 1
```
###Full Service Scan
```
-sV --version-all -p- -sT
```
###Full UDP scan with default scripts
```
-sU -sC -p-
```
###IIS Short Name Scan
```
-p- -sV --script http-iis-short-name-brute
```
###Intense All Ports (Zenmap)
```
-p 1-65535 -T4 -A -v
```
###Intense scan (Zenmap)
```
-T4 -A -v
```
###Intense scan plus UDP (Zenmap)
```
-sS -sU -T4 -A -v
```
###Intense scan No ping (Zenmap)
```
-T4 -A -v -Pn
```
###PHP SELF XSS scan
```
-p- -sV --script http-phpself-xss
```
###Ping scan (Zenmap)
```
-sn
```
###Quick scan Plus (Zenmap)
```
-T4 -F
```
###Quick trace route (Zenmap)
```
-sn --traceroute
```
###Slow Comprehensive Scan (Zenmap)
```
-sS -sU -T4 -A -v -PE -PS80,443 -PA3389 -PP -PU40125 -PY --source-port 53 --script "default or (discovery and safe)"
```
###SSL Scan
```
 -p- -sV --script ssl*
```
###SMB Scan
```
--script "smb* and not(dos or brute)" -p139,445 -sU -sT
```
###SMB Signing Scan
```
--script smb-security-mode -p139,445 -sU -sT
```
###OS Detection
```
-O --osscan-guess
```
###Vuln Scan
```
-p- -sV --script vuln 
```
###Web Enumeration Scan
```
-p- -sV --script http-enum 
```
###Web Scan
```
-p- -sV --script http-enum 
```

