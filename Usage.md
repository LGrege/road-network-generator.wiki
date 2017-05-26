## How does it work?

During the first phase of the network creation, the network will start to grow highways from predefined start positions (shown in green on the resulting images). In each step a highway segment will be generated, growing further towards the target points.

![Highways](https://www.dropbox.com/s/hwuaiaan90d21vo/highwayOnly.svg?raw=1)

Roads start to grow after all highways are finished (to avoid early intersections with highways). Roads grow towards random directions

![Road Network](https://www.dropbox.com/s/cnmb6wk2qtvjlgi/out.svg?raw=1)


## Configuration

The configuration of the network is done using three separate files. 

### Properties File

Within the _application.properties_ file found in the resource folder, different configuration parameters can be found. These parameters influence the network creation, as well as the output produced.

### Input File

For input a sample JSON File is used (_input.json_ found in the resource folder). 

### Height Map

The _heightmap.png_ file is used to further manipulate the road network. At each step the network tries to grow towards the direction with the least height (lower brightness on the map).