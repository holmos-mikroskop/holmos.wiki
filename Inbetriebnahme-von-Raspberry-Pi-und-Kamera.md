```python
import picamera
import time
 
cam = picamera.PiCamera()
cam.start_preview()
time.sleep(6)              # Wait 6 seconds
cam.stop_preview()
```