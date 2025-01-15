Vision Requirements

= Vision/Data
====================
* Capture 2d target from 15 feet
* send telementry via networktables at a rate >= 70fps
* send data in the decided upon format
   - camera resolution ( x,y )
   - last capture time stamp
   - has target (boolean)
   - confidence
   - how to handle > 1 target? 
* Send frames to dashboard
* See both feed station and reef tag
* see reef tag even with bumper touching

= Reliability
====================
* Mount SDCard read only
* allow configuring camera properties from the robot code (ideally during init so we can do it more than once/different in auto/tele)
    * capture resolution
    * regions of internest
    * streaming resolution and frame rate
* Self-test of some kind
* Remote restart?
