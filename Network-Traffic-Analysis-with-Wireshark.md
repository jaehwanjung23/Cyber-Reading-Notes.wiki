OSI stands for Open Systems Interconnection. 

The 7 layers of OSI model are:
1. Physical Layer:
   * Bit synchronization: The physical layer provides the synchronization of the bits by providing a clock. This clock controls both sender and receiver thus providing synchronization at the bit level.

   * Bit rate control: The Physical layer also defines the transmission rate i.e. the number of bits sent per second.

   * Physical topologies: Physical layer specifies how the different, devices/nodes are arranged in a network i.e. bus, star, or mesh topology.

   * Transmission mode: Physical layer also defines how the data flows between the two connected devices. The various transmission modes possible are Simplex, half-duplex and full-duplex.

2. Data Link Layer:
   * Framing: Framing is a function of the data link layer. It provides a way for a sender to transmit a set of bits that are meaningful to the receiver. This can be accomplished by attaching special bit patterns to the beginning and end of the frame.

   * Physical addressing: After creating frames, the Data link layer adds physical addresses (MAC addresses) of the sender and/or receiver in the header of each frame.

   * Error control: The data link layer provides the mechanism of error control in which it detects and retransmits damaged or lost frames.

   * Flow Control: The data rate must be constant on both sides else the data may get corrupted thus, flow control coordinates the amount of data that can be sent before receiving an acknowledgment.

   * Access control: When a single communication channel is shared by multiple devices, the MAC sub-layer of the data link layer helps to determine which device has control over the channel at a given time.

3. Network Layer:
   * Routing: The network layer protocols determine which route is suitable from source to destination. This function of the network layer is known as routing.

   * Logical Addressing: To identify each device on Internetwork uniquely, the network layer defines an addressing scheme. The sender & receiver’s IP addresses are placed in the header by the network layer. Such an address distinguishes each device uniquely and universally.

4. Transport Layer:
   * Segmentation and Reassembly: This layer accepts the message from the (session) layer, and breaks the message into smaller units. Each of the segments produced has a header associated with it. The transport layer at the destination station reassembles the message.

   *Service Point Addressing: To deliver the message to the correct process, the transport layer header includes a type of address called service point address or port address. Thus by specifying this address, the transport layer makes sure that the message is delivered to the correct process.

5. Session Layer:
   * Session establishment, maintenance, and termination: The layer allows the two processes to establish, use and terminate a connection.

   * Synchronization: This layer allows a process to add checkpoints that are considered synchronization points in the data. These synchronization points help to identify the error so that the data is re-synchronized properly, and ends of the messages are not cut prematurely and data loss is avoided.

   * Dialog Controller: The session layer allows two systems to start communication with each other in half-duplex or full-duplex.
6. Presentation Layer:
   * Translation: For example, ASCII to EBCDIC.

   * Encryption/ Decryption: Data encryption translates the data into another form or code. The encrypted data is known as the ciphertext and the decrypted data is known as plain text. A key value is used for encrypting as well as decrypting data.

   * Compression: Reduces the number of bits that need to be transmitted on the network.
7. Application Layer.
   * Network Virtual Terminal

   * FTAM- File transfer access and management

   * Mail Services

   * Directory Services

Network Layer, Data Link Layer, and Physical Layer are considered hardware layers.
Session Layer, Presentation Layer, and Application Layer are considered software layers.

Source: https://www.geeksforgeeks.org/layers-of-osi-model/#

You can use the OSI model for troubleshooting by checking each layer and checking its functionalities.