## Processor

![Processor](https://github.com/anguaive/plm-ssp/blob/master/docs/processor.png)

Monitoring involves running a computer vision algorithm on camera frames captured by a Detector. This algorithm is run by the `Processor`, which is a separate, long-running Python process. This process is started up alongside the main backend application. Inter-process communication between the backend and the `Processor` is implemented using Unix sockets. The `Processor` performs no business logic, to avoid business logic fragmentation between the backend and other processes.

### Protocol

Communication between the backend and the `Processor` is implemented using an Unix socket, which provides a byte stream (if using SOCK_STREAM) between the two processes. Unix sockets are supported on major platforms, including newer versions of Windows 10. Because message boundaries are not preserved, packets must be laid out in a way that the receiver can read the packet in small increments, and know exactly how many bytes to read each time. For example: 
 - the format of each packet is well defined, and the ordering of fields in packets is fixed
 - integers are 4 bytes wide
 - for enums, the integer representations of values are used
 - for data with size not determinable at compile time (e.g. strings, lists, JPEG frames), the data should be preceded by an integer, denoting the width of data that follows it

Currently the following packet types are defined (*SUBJECT TO CHANGE*):
 - `ParamsPacket`: contains the information necessary for the Processor to choose which algorithm to run, and all inputs aside from the actual camera frame to the algorithm. Structure:
    - detector id (integer)
    - job type (enum)
    - templates (list, optional):
      - id (integer)
      - x (integer)
      - y (integer)
      - width (integer)
      - height (integer)
      - order num (integer, optional)
 - `FramePacket`: contains a camera frame. Structure:
    - detector id (integer)
    - frame (byte array)
 - `KitResultPacket`: contains the result produced by the Processor for Kit tasks. Structure:
    - detector id (integer)
    - job type (enum)
    - template states (list):
      - id (integer)
      - state (enum)
 - `QAResultPacket`: contains the result produced by the Processor for QA tasks. Structure:
    - detector id (integer)
    - job type (enum)
    - result (enum)

### Internals

Internally, the Processor keeps track of a `<detector_id`, `frame_queue>` dictionary. When a ParamsPacket arrives with a `detector_id` not present in a dictionary, an empty queue is inserted for that `detector_id`. Incoming FramePackets are inserted into their respective queues based on their `detector_id` field. Each frame queue is accompanied by a Runner object, which is responsible for grabbing frames out of the queue, running an algorithm on the frame, and sending the result of the algorithm through the socket, packed inside a ResultPacket. Each Runner is launched in a separate thread to assure that all queues get equal processing time.

The frame queues are technically more like ring buffers with support for random access. If there is no free space in the buffer, the producer (i.e. the socket from which the FramePackets arrive) will overwrite the oldest entry in the buffer. The consumer (i.e. the Runner) will always attempt to read the newest entry in the buffer.

Given that the producer is almost guaranteed to be much faster than the consumer, it's inevitable that some frames will be overwritten (thrown away) before the consumer gets to process it. Because of this, using a single frame queue for all incoming frames would be insufficient - we wouldn't be able to make sure that computing time between frames from different sources is shared equally.