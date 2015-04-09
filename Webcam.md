# Notes on the Webcam

The Webcam itself does have a microphone

I have gotten streaming to work with mjpg-streamer and also motion.

This web site has some more info on getting audio:
https://www.the-hawkes.de/a-raspberry-pi-powered-baby-monitor-12.html

### Performance
Pi 2  
Resolution: 320x240  
FPS (configured): 20  
FPS (observed, est): 20  
Network: wireless  
Latency (est): .5 sec  
CPU: 21%  
Software: mjpg-streamer  
Client: Windows 7 / firefox  
Notes: no stuttering  

Note - CPU usage of flite (text-to-speech) was minimal whilst running with mjpg-streamer.  

Original Pi
Resolution: 320x240  
FPS (configured): 20  
FPS (observed, est): 20  
Network: wireless  
Latency (est): .5 sec  
CPU: 73%  
Software: mjpg-streamer  
Client: Windows 7 / firefox  
Notes: occasional hiccups in framerate  

Resolution: 320x240  
FPS (configured): 10  
FPS (observed, est): 10  
Network: wireless  
Latency (est): .5 sec  
CPU: 48%  
Software: mjpg-streamer  
Client: Windows 7 / firefox  

Resolution: 320x240  
FPS (configured): 10  
FPS (observed, est): 10  
Network: wired  
Latency (est): .5 sec  
CPU: 37%  
Software: mjpg-streamer  
Client: Windows 7 / firefox  


ToDo:
Profile
Try to get audio working
Put detailed instructions here for mjpg-streamer and motion.