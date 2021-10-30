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
#### Object Control
#### Focus
gsdssf  
![f1]  
sfdsfsfsdfs  
![f2]  
fsdsdfsfs  
[f1]: https://chart.apis.google.com/chart?cht=tx&chl=m=\frac{m_0}{\sqrt{1-{\frac{v^2}{c^2}}}}  
[f2]: https://chart.apis.google.com/chart?cht=tx&chl=E_k=mc^2-m_0c^2  
1. Manual focus
2. Autofocus

