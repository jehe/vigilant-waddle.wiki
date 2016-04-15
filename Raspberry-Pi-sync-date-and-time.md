The Raspberry Pi does not have a RTC (Real Time Clock) module and it is not able to keep the date and time without a power source. If your Raspberry Pi is not connected to the Internet, you are out of luck and the only option is to buy and install an RTC module. However, if it has Internet, you can make it sync the date and time from a time-server. - See more at: https://victorhurdugaci.com/raspberry-pi-sync-date-and-time#sthash.dhFjTvwQ.dpuf   


`server 3.be.pool.ntp.org`   
`server 0.europe.pool.ntp.org`   
`server 2.europe.pool.ntp.org`   
