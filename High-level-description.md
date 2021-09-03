This is the application - which is a GRPC interface for the MyServiveBus application.


The Basic Flow:

We use the GRPC interface MyServiceBusQueuePersistenceGrpcService.

Methods:
  - GetSnapshot - uses when MyServiceBus application is started;
  - SaveSnapshot - uses every moment - MyServiceBus application wants to synchronize the snapshot of Queues;

