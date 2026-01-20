# Active Recon

### Activity 2.1 - Host Discovery

This one liner will ping ip's in the range of 10.0.5.2 - 10.0.5.50 and output a list of "up ip addresses" into a file called sweep.txt.
```
for ip in $(seq 2 50); do ping -c 1 -W 1 10.0.5.$ip | grep "64 bytes" | cut -d " " -f 4 | cut -d ":" -f 1 > sweep.txt; done
```


This one liner utilizes the `fping` command to quickly run through and ping the ip's in range .2 - .50 and then append the "up" ip addresses into sweep2.txt.
```
sudo fping -a -g 10.0.5.2 10.0.5.50 2>/dev/null > sweep2.txt
```


This one liner uses nmap to scan the ip's 10.0.5.2-50 and output them into sweep3.txt file.
```
sudo nmap -n -sn 10.0.5.2-50 | grep "Nmap scan report" | awk '{print $5}' > sweep3.txt
```

### Reflections
These were basic commands to get our foot in the door with scanning. We will be touching back on these in later assignments. Nmap is a huge tool that should be used more often, along with Wireshark which we will most likely be using throughout the semester.