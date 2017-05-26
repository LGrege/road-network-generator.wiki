## How does it work?

During the first phase of the network creation, the network will start to grow highways from predefined start positions. In each step a highway segment will be generated, growing further towards the target points.

![Highways](https://www.dropbox.com/s/hwuaiaan90d21vo/highwayOnly.svg?raw=1)

Roads start to grow after all highways are finished (to avoid early intersections with highways). Roads grow towards random directions

![Road Network](https://www.dropbox.com/s/cnmb6wk2qtvjlgi/out.svg?raw=1)


## Configuration

The configuration of the network is done using two seperate files. 

### Properties File

Within the application.properties file found in the resource folder, different configuration parameters can be found. These parameters influence the network creation, as well as the output produced.

### Input File

For input a sample JSON File is used (input.json found in the resource folder). 