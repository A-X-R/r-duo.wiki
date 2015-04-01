Wireless instructions here:
https://www.youtube.com/watch?v=UGuJrHVd8s8

Performance was fine with my network, but could be problematic in a noisy environment.

Summary:

`wpa_cli`  
`scan`  
`scan_results`  
`add_network`  
`set_network 0 ssid "YOUR_SSID"`  
`set_network 0 psk "NETWORK_PSK"`  
`enable_network 0`  
`save_config`  
`quit`  

Will persist across reboots
