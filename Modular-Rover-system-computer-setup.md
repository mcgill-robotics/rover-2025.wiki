Flash the SD card for Raspberry Pi.
`
https://www.raspberrypi.com/software/
` 

Configure the static IP using 
`
sudo nano /etc/network/interfaces
`
Paste the configuration below, change the IP as necessary.
```
auto eth0
iface eth0 inet static
  address 192.168.69.100     # Static IP
  netmask 255.255.255.0     # Subnet mask
  gateway 192.168.69.1       # Default gateway
```
Run
```
sudo ip route del default via 192.168.69.1 dev eth0
sudo ip route add default via 192.168.69.1 dev eth0 metric 1000
```
Restart networking services to apply the new configuration
`
sudo systemctl restart networking
`

Do the same thing for the Linux host.
Try `ping 192.168.69.100` to see if the modular computer is found.