Slow queries must be processed asynchronously.

These things may not even be queries -- they may be updates, but may take a lot of time (in excess of 10 seconds). Such operations too will be processed through a slow query framework, which is a part of Alya.

## The basic apparatus

The basic apparatus in Alya for supporting slow queries will be a set of asynchronous threads in each Alya instance, which will listen on a work queue, receive jobs in the form of messages, and will execute them. Therefore, a cluster of containers running Alya will have a shared message bus to link them.

The steps will be as follows:
1.  When a client application invokes a WSC which is implemented as a slow query, this WSC will do the following:
    1.  Insert a new record in the `batches` table with a unique ID. This is called a "request ID".
    1.  Push a message into the work queue with all the parameters from the request, plus any additional context parameters like the identity of the user who invoked the WSC
    1.  Respond to the caller with a response which includes the request ID, and asks the caller to "try later".
1.  The client application then keeps polling the WSC every several seconds, supplying the request ID instead of the original parameters
1.  In the meanwhile the message in the work queue is picked up by one of the asynchronous processing threads in one of the Alya instances in the cluster, and this thread then looks at the message "type" and calls the handler function for that "type" of jobs.
1.  The asynchronous thread at some point finishes processing the request, and the handler function updates the record in the `batches` table with the appropriate results. Optionally, it also creates a blob, stores it in the object store, and notes the ID of this blob in the `batches` record
1.  The next time the client calls the WSC with this request ID, the WSC looks up the record in `batches`, finds that the task is complete, and pulls out the results and sends them to the client.
