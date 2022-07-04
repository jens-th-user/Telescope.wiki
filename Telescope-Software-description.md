## Software function description
The description is divided in a Server or Remote Control part implemented by Node-RED and in a Main Control application part implemented in C++. Both parts are deployed on a Raspberry PI 3B+ Controller board as shown in Readme.
### Remote Control application
Node-RED is a programming tool for wiring together hardware devices, APIs and online services in new and interesting ways.
It provides a browser-based editor that makes it easy to wire together flows using the wide range of nodes in the palette that can be deployed to its runtime in a single-click.
#### Node-RED flow overview
The following overview shows all nodes and their connections for the Remote Control application  

[[https://github.com/jens-th-user/Telescope/blob/main/Images/NodeRedOverview.jpg|alt=Node Red Overview]] 

#### Major flow nodes
Followed the nodes using a code block  

##### Connected check
As soon as a connection between Server application and Main Control application has been established the camera stream starts and all nodes containing a value will initialized.
```java
if (msg.status.text=="common.status.connected")
{
    msg.payload = "Connected";
    msg.url = "http://localhost:52717";
}
else
{
    msg.payload = "Disconnected";
    msg.stop = true;
}
return msg;
```
##### Init nodes
The Init nodes initialize connected nodes with a certain value or string shown on "Init resolution" node as an example:  
```java
if (msg.payload=="Connected")
{
    msg.payload = "640x480";
}
else
{
    msg.payload = "";
}
return msg;
```
##### Display stream
```html
<img width="1280" height="960" src="data:image/jpg;base64,{{msg.payload}}"></img>
```
##### Payload Merger
```java
msg.payload = msg.topic + "=" + msg.payload + ";";
return msg;
```
### Main Control application
#### Slewing commands
The following commands allow you to slew (move) the telescope at variable rates.
For variable rates, multiply the desired rate by 4 and then separate it into a high and low byte. For example if the
desired tracking rate is 150 arcseconds/second, then:  
* trackRateHigh = (150 * 4) \ 256 = 2, and  
* trackRateLow = (150 * 4) mod 256 = 88 

| Function | Command | Response | 
| --- | --- | --- | 
| Variable rate Azm (or RA) slew in positive direction | 'P', 3, 16, 6, trackRateHigh, trackRateLow, 0, 0 | '#' |
| Variable rate Azm (or RA) slew in negative direction | 'P', 3, 16, 7, trackRateHigh, trackRateLow, 0, 0 | '#' |
| Variable rate Alt (or Dec) slew in positive direction | 'P', 3, 17, 6, trackRateHigh, trackRateLow, 0, 0 | '#' | 
| Variable rate Alt (or Dec) slew in negative direction | 'P', 3, 17, 7, trackRateHigh, trackRateLow, 0, 0 | '#' |
#### Tracking
OpenCV offers different Tracker implementations. Here KCF (Kernelized Correlation Filters) Tracker will be used. 
The Tracker needs to be initialized once with the ROI (Region Of Interest) and then has to be called cyclicly as long as ROI is within the camera window.
```C++
if( initTracker == true )
{
    cout << "Initialize Tracker" << endl;
    tracker->init( imagetrack, roi );
    runTracker = true;
    initTracker = false;
    roipt.x = ((int)roi.width >> 1) + roi.x;
    roipt.y = ((int)roi.width >> 1) + roi.y; 
}
if( runTracker == true )
{
    if( ((roi.x > 20) && ((roi.x + roi.width) < (camProps.widthVideo - 20))) &&
        ((roi.y > 20) && ((roi.y + roi.height) < (camProps.heightVideo - 20))) )
    {
        tracker->update( imagetrack, roi );
        roipt.x = ((int)roi.width >> 1) + roi.x;
        roipt.y = ((int)roi.width >> 1) + roi.y;
    }
}
```
#### Object Control
To centralize the object in mid of camera the Telescope will be slewed by a PID controller. The implementation will be shown below:
```C++
Point2d uDiff = inPosArc - ctrlPos;

Point2d uKp = Kp * uDiff;
   
double dtSum = dt;
for( int i=0; i<7; i++ )
{
    dtPos[7-i] = dtPos[6-i];
    dtSum += dtPos[6-i];
}
dtPos[0] = dt;
Td = ((double)1.0) / dtSum;

for( int i=0; i<7; i++ )
{
    deltaInPos[7-i] = deltaInPos[6-i];
}
deltaInPos[0] = inPosArc;
Point2d uKd = Td * (deltaInPos[0]-deltaInPos[7]); 
    
Point2d uPID = uKp + uKd;
```
First the difference between camera mid and the object position will be calculated. After that a P-value and an I-value will be calculated. The D-value is a kind of object speed calculation to adapt the PID controller in a way that center will happen very smooth.

#### Focus
The Focus function is implemented by using Laplace Operator to detect edges (second derivation) in Image. Followed by calculation of standard deviation to get the variance of edges in Image. A black Image e.g. has no edges and thus no or low variance of values after Laplacian processing. So the higher the variance the sharper the object in Image. The code is shown below: 
```C++
Mat dst;
cvtColor(imageout(roi), imagefocus, CV_RGB2GRAY);
    
Laplacian(imagefocus, dst, CV_64F);

Scalar mu, sigma;
meanStdDev(dst, mu, sigma);

double meanFocusLoc = sigma.val[0] * sigma.val[0];
    
meanFocus = meanFocus + (0.3 * (meanFocusLoc - meanFocus)); 
```
The last line of code implements a PT1-Filter to block higher frequencies so that Autofocus function can detect maximum squared sigma

1. Manual focus  
With the Node-RED buttons of Focus tab the focus can be adjusted manually.
2. Autofocus  
The Autofocus function finds the maximum squared sigma value automatically. Here the algorithm scans the Camera stream by rotating Focus motor in one direction until maximum squared sigma value has been exceeded and the rotates back to maximum value.  

#### Camera Stream
To send Webcam stream captured by OpenCV to handheld devices like smartphones over TCP following implementation will be used:  

```C++
void Camera::initStreamMjpeg()
{
   writeMjpegHeader = string("HTTP/1.0 200 OK\r\n")
               + "Server: robot\r\n"
               + "Connection: close\r\n" 
               + "Max-Age: 0\r\n" 
               + "Expires: 0\r\n"
               + "Cache-Control: no-cache, private\r\n" 
               + "Pragma: no-cache\r\n" 
               + "Content-Type: multipart/x-mixed-replace; " 
               + "boundary=--BoundaryString\r\n\r\n";
       
   stream->sendData(&writeMjpegHeader); 
}

void Camera::processStreamMjpeg( Mat image )
{
    vector<uchar> buf;
    imencode(".jpg", image, buf, vector<int>());
    string imagebuffer(buf.begin(), buf.end());

    writeMjpegContent = string("--BoundaryString\r\n") 
                      + "Content-type: image/jpg\r\n" 
                      + "Content-Length: " 
                      + to_string(imagebuffer.length())
                      + "\r\n\r\n"
                      + imagebuffer
                      + "\r\n\r\n";
    stream->sendData(&writeMjpegContent); 
}
```
First function initializes the streaming service and the process function takes the image captured by OpenCV, converts it and sends it over TCP (stream variable).  
