Welcome to the **InMemQueue** wiki!

InMemQueue is an Array based In memory queue to store String messages

Features 
- One Producer and N Consumers for Read and Write to Queue
- Queue is size bound and completely in-memory. (Size is configurable)
- Handle concurrent writes and reads consistently between producer and consumers
- Provide retry mechanism to handle failures in message processing.
- Allow subscription of Consumers to messages that match a particular expression

# Code Samples
* Initialiser
```Java    
    int size = 100;
    MemoryQueue queue = new InMemoryQueue(size);
```
* MQ Writer
    final MQWriteProcessor producer = queue.getMqWriter();
    for(int j = 0; j < 800; j++)
                   producer.WriteMessage(String.format("Adding Index "+index + " Value : "+ j));

