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

# Database tables

## The `batches` table

This table will contain
* `id`: mandatory, a unique ID of the request or batch. Typically, this will be a UUID which the WSC will generate and insert
* `app`: mandatory, enum, identifying the application which this request belongs to
* `op`: mandatory, string, which names one of the different processing functions which are registered with this framework. (A processing function may be registered with the framework by a call to `Alya.SlowQ.RegisterProcessor()` by the application code.) If the application has three types of slow queries, then this field will have one of their three names. `op` means `operation`, and identifies which operation this request is asking to be performed. These operation names will be single-word, all-lower-case, corresponding to the syntax rules of identifiers in modern PL.
* `status`: mandatory, enum, may have one of the values `queued`, `inprog`, `success`, or `failed`. Initially, a new record will have the value `queued`. When a processing function picks up one of the rows in `batchrows` corresponding to this batch, the status will change to `inprog`. The value will be changed to `success` after all the rows have been completed and there are zero errors, and will be set to `failed` after all the rows have been completed and even one row has `status == failed`.
* `reqat`: mandatory, timestamp specifying the time at which the WSC enqueues this request and inserts this record in this table
* `doneat`: initially `NULL`, contains the timestamp at which all rows of this operation are completed by the asynchronous processing function

## The `batchrows` table

This table will contain
* `rowid`: mandatory, integer, internally generated unique auto-incrementing
* `batch`: mandatory, string, the ID from the `batches` table
* `line`: mandatory, integer, giving the line number of this row from an input batchfile, in case a batchfile was used to fire the batch. In the case of single slow queries, this value will be `0`.
* `input`: mandatory, a JSON block containing the input parameters passed by the client to the WSC. May be an empty JSON block.
* `context`: mandatory, a JSON block containing the user identity information and other context information if any. May be empty block.
* `status`: mandatory, enum, may have one of the values `queued`, `inprog`, `success`, or `failed`. Initially, a new record will have the value `queued`. When a processing function picks up the request, the status will change to `inprog`. And so on.
* `reqat`: mandatory, timestamp specifying the time at which the WSC enqueues this request and inserts this record in this table
* `doneat`: initially `NULL`, later contains the timestamp at which this operation is completed by the asynchronous processing function
* `res`: initially `NULL`, the JSON block holding the results of the operation. Any result too big to fit into a "reasonable sized" WSC response will go into objects in an object store. If `err` is not `NULL`, then this field will be `NULL`.
* `err`: initially `NULL`. At the end of the operation, this may be a JSON block with an array of errors generated by the request due to which the operation failed. If `res` is not `NULL`, then this field will be `NULL`.
* `blobs`: initially `NULL`, an array of words. Each word is the ID of an object in the system object store. These objects form part of the operation output. There may be no `blobs` associated with this operation, so this field may remain `NULL`.
* `doneby`: initially `NULL`, a string in some format which indicates the server or container or Alya instance which processed this row.

# Message format for work queue

The messages queued in the work queue will contain the following fields
* `app`: as in `batches`: a one-word string
* `op`: as in `batches`: a one-word string
* `batch`: a batch ID: string
* an array of rows, where each row contains
  * `line`: a line number
  * `input`: a binary block of data carrying data which only makes sense to the processing function
  * `context`: another binary block of data, ditto


# Client API

This API defines the functions exported by the Go library which will be used by the WSC to submit a slow query to Alya, query Alya about the status of a request, submit a batch (lots of rows), query Alya about the status of the batch. It also contains the signature of the processing function which Alya will call *via* its asynchronous processing threads to actually get the processing done.

## `Alya.SlowQuery.Submit()`

``` golang
func S SlowQuery Submit(app string, op string, inputJSON string, inputraw any, contextJSON string, contextraw any)
        (reqID string, err error)
```

**Request**

All the parameters are mandatory.
* `app`: gives the one-word name of the application whose processing function is to be invoked
* `op`: gives the name or label of the operation. Alya will invoke the processing function associated with this name or label.
* `inputJSON`: gives the JSON version of the data to be sent to the processing function. This JSON block will be stored in the `batchrows` table, and will never reach the processing function.
* `inputraw`: gives the raw Go `struct` to be sent to the processing function. This raw data will not be used by `SlowQuery.Submit()` -- it will be passed untouched *via* the message bus to the processing function as its input.
* `contextJSON`, `contextraw`: used in ways analogous to `inputJSON` and `inputraw`.
* return value `reqID`: if all goes well, the function will return a unique string ID of the queued request
* return value `err`: error if any, as per the Go convention

**Processing**

This function will generate a unique batch ID, write a record in `batches`, a record in `batchrows`, and queue a message in the message bus work queue. This message will carry `app`, `op`, the batch ID, and one element in its data array with `line` set to `0`, `inputraw` and `contextraw` from the input parameters.

**Response**

It will respond with the batch ID or request ID.

## `Alya.SlowQuery.Done()`

``` golang
func S SlowQuery Done(reqID string)
            (trylater bool, isok bool, resultJSON string, blobs []string, messages []AlyaMessage_t, err error)
```

**Request**

The input parameter is self-evident

**Processing**

The function will check the record in `batches` to see if `status` is `success` or `failed`. If it is one of the two, it will return the data from the corresponding `batchrows` table in the format specified and set `trylater` to `false`. Else, it will return `trylater` as `true`.

**Response**

The output parameters will be defined depending on whether `trylater` is `true` or `false`. If it is `true, then none of the other parameters will carry useful data. If it is `false`, then
* `isok` will carry `true` if the call succeeded with zero errors, `false` otherwise
* `resultJSON` will carry a JSON data structure which will be unmarshalled by the caller to extract the result of the processing
* `blobs` will be an array of zero or more one-word strings, each of which will specify a blob in the system's object store, all of which form part of the result of the query
* `messages` will be an array of error messages in the format supported by Alya. This array will be empty if there is no error.
* `err` will carry an error status as per Go convention

## `Alya.SlowQuery.Abort()`


## `Alya.Batch.Submit()`



## `Alya.Batch.Done()`



## `Alya.Batch.Abort()`



## `Alya.Batch.Processor()`
