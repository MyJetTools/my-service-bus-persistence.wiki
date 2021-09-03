This is the application - which is a GRPC interface for the MyServiveBus application.


# The Basic Flow:

GRPC - is the main interface for the MyServiceBus to operate with topics, queues and messages;

HTTP/1.1 interface is the interface - to make Rest API operations;

### GRPC interface MyServiceBusQueuePersistenceGrpcService: 
  - GetSnapshot - uses when MyServiceBus application is started;
  - SaveSnapshot - uses every moment - MyServiceBus application wants to synchronize the snapshot of Queues;

### GRPC interface MyServiceBusMessagesPersistenceGrpcService: 
  - 
