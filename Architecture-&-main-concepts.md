## Architecture

![Architecture](https://github.com/anguaive/plm-ssp/blob/master/docs/architecture.png)

There are 2 channels of communication between Detectors and the backend:
 - `DetectorController` WebSocket channel: used for detector registration and authentication flows, and for sending commands to Detectors
 - Backend UDP server: receives datagrams containing camera frames from the Detectors

There are 2 channels of communication between the backend and the frontend clients:
 - API: HTTP endpoint for querying or uploading data, and initiating commands
 - SignalR: remote procedure call implementation. Currently used for broadcasting data such as camera frames and template states to clients in an async way (without the clients' explicit request)

Detectors are used to capture video of the Location they're assigned to. The video stream can be forwarded to clients which are subscribed to the particular Location ("Streaming"). The video output can also be used to determine the state of physical objects visible in the viewport. This process is parameterized by a Task. Tasks which are logically connected are grouped into Jobs.

There are 2 main types of Tasks:

 - Kit task: given a set of templates, determine and report the state of the physical object associated with each template
 - QA task: determine the state of a single physical object

### Streaming

Streaming involves forwarding the video streams captured by Detectors to clients. This is done through the backend instead of using a direct Detector <-> client connection. This allows for the Detector logic to remain simple. We rely on the SignalR library to broadcast data to clients which are subscribed to a particular set of data. Camera frames can be accompanied by additional information, which the client can overlay on the video output.
 
### Monitoring 

Monitoring ~ performing a `Task`

Monitoring involves running a computer vision algorithm on camera frames captured by a Detector. This algorithm is run by the `Processor`, which is a separate, long-running Python process. This process is started up alongside the main backend application. Inter-process communication between the backend and the `Processor` is implemented using Unix sockets. The `Processor` performs no business logic, to avoid business logic fragmentation between the backend and other processes.

### Monitoring pipeline:

1. Backend receives a `StartMonitoring(location_id, task_id)` request 
2. Backend makes sure that all preconditions are met (e.g. Location exists with a working Detector attached to it, Task exists, etc.)
3. Backend sends a `ParamsPacket` packet to the Processor process, which contains all the necessary information for the Processor to determine which algorithm to run, and all inputs, except the actual camera frame, to run the algorithm
4. Backend sends a `StartStreaming` command to the Detector attached to the specified Location, after which, the Detector will continuously suppl y the backend with camera frames
5. Backend forwards the camera frames to the Processor in `FramePacket` packets
6. Backend receives results from the Processor in `ResultPacket` packets
7. Backend performs business logic on the received results
8. Based on the previous step, the backend may:
   - stop the monitoring, if the Task has been ran to completion (monitoring can also by stopped any time, externally)
   - send an updated `ParamsPacket` to the `Processor`