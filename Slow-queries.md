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
* `context`: mandatory, a JSON block containing the user identity information and other context information if any. May be empty block.
* `batchfile`: optional, string. May be any string, Alya does not process this data. It is useful to store the name of a physical file or any other string to identify a physical file, email, or data block submitted to the application from some external source to trigger this batch.
* `status`: mandatory, enum, may have one of the values `queued`, `inprog`, `success`, `failed` or `aborted`. Initially, a new record will have the value `queued`. When a processing function picks up one of the rows in `batchrows` corresponding to this batch, the status will change to `inprog`. The value will be changed to `success` after all the rows have been completed and there are zero errors, and will be set to `failed` after all the rows have been completed and even one row has `status == failed`.
* `reqat`: mandatory, timestamp specifying the time at which the WSC enqueues this request and inserts this record in this table
* `doneat`: initially `NULL`, contains the timestamp at which all rows of this operation are completed by the asynchronous processing function

## The `batchrows` table

This table will contain
* `rowid`: mandatory, integer, internally generated unique auto-incrementing
* `batch`: mandatory, string, the ID from the `batches` table
* `line`: mandatory, integer, giving the line number of this row from an input batchfile, in case a batchfile was used to fire the batch. In the case of single slow queries, this value will be `0`.
* `input`: mandatory, a JSON block containing the input parameters passed by the client to the WSC. May be an empty JSON block.
* `status`: mandatory, enum, may have one of the values `queued`, `inprog`, `success`, or `failed`. Initially, a new record will have the value `queued`. When a processing function picks up the request, the status will change to `inprog`. And so on.
* `reqat`: mandatory, timestamp specifying the time at which the WSC enqueues this request and inserts this record in this table
* `doneat`: initially `NULL`, later contains the timestamp at which this operation is completed by the asynchronous processing function
* `res`: initially `NULL`, the JSON block holding the results of the operation. Any result too big to fit into a "reasonable sized" WSC response will go into objects in an object store. If `messages` is not `NULL`, then this field will be `NULL`.
* `blobrows`: initially `NULL`, this will be a JSON array with logical blobname (or filename, if we want to use older-generation terms) and row to be appended to that blob from this record. There may be no `blobrows` associated with this operation, so this field may remain `NULL`.
* `messages`: initially `NULL`. At the end of the operation, this may be a JSON block with an array of errors generated by the request due to which the operation failed. If `res` is not `NULL`, then this field will be `NULL`.
* `doneby`: initially `NULL`, a string in some format which indicates the server or container or Alya instance which processed this row.

The idea of `blobrows` is to allow each row's processing to specify some ASCII text which must be appended to a text file. (Text files are stored as blobs in the system's object store.) The processing function can thus contribute a line or two to an aggregate batch output file which will be constructed from all the `blobrow` entries once the entire batch is processed. The `blobrows` JSON block will have a structure of this format:
``` json
{
    "outputfile": "line %d: 25000,8953,\"Axis Mutual Fund\",\"2024-02-03T10:53:05Z\""
    "errfile": ""
}
```
Basically, it will an object with a collection of field names and values. All values will be text strings. The example above indicates that this row from the batch wishes to append the string
```
"line 3234: 25000,8953,\"Axis Mutual Fund\",\"2024-02-03T10:53:05Z\""
```
 to the blob or file referred to by the logical name `"outputfile"`, and an empty string to `"errfile"`. There is no specific limit to the number of logical blobs to which lines may thus be appended. Each blob named in `blobrows`, *e.g.* `outputfile` and `errfile` here, will finally become a text file and will be stored in the object store as a blob. The value `3234` in the `outputfile` line appears because Alya will replace any occurrence of `%d` in the output with the line number as specified for the row in the `batchrows` record. There is no restriction to the text which may be included as the value of a member in `blobrows`, and therefore if a linefeed character is embedded in a string, then it will result in two lines being added to the blob finally. If the value is a zero-length string, then a blank line will be added for this row to the output blob. If a record intends to not add any line to a specific blob, the `blobrows` for that record must not contain any field for that blob. Therefore, it implies that not all `blobrows` for a given batch will contain the same set of members.

The `line` column will have the value `0` and the `blobrows` column will be `NULL` for a slow query record. These columns only become useful for batches.

# Message format for work queue

The messages queued in the work queue will contain the following fields
* `app`: as in `batches`: a one-word string
* `op`: as in `batches`: a one-word string
* `batch`: a batch ID: string
* `context`: a binary block of data carrying context information about the request (*e.g.* the ID of the calling user, *etc*)
* an array where each element contains
  * `line`: a line number, an integer
  * `input`: a binary block of data carrying information which only makes sense to the processing function

# Client API

This API defines the functions exported by the Go library which will be used by the WSC to submit a slow query to Alya, query Alya about the status of a request, submit a batch (lots of rows), query Alya about the status of the batch. It also contains the signature of the processing function which Alya will call *via* its asynchronous processing threads to actually get the processing done.

## `Alya.SlowQuery.Submit()`

This function used by the application code to submit a slow query to the batch processing framework.

``` golang
func S SlowQuery Submit(app string, op string, contextJSON string, contextraw any, inputJSON string, inputraw any)
        (reqID string, err error)
```

**Request**

All the parameters are mandatory.
* `app`: gives the one-word name of the application whose processing function is to be invoked
* `op`: gives the name or label of the operation. Alya will invoke the processing function associated with this name or label.
* `contextJSON`: gives the JSON version of the context data to be used for processing the query. This JSON block will be stored in the `batchrows` table, and will never reach the processing function.
* `contextraw`: gives the raw Go `struct` to be sent to the processing function. This raw data will not be used by `SlowQuery.Submit()` -- it will be passed untouched *via* the message bus to the processing function to give context information, *e.g.* the calling user, her authorisation credentials, the IP address she's invoking this WSC from, and any other information needed.
* `inputJSON`, `inputraw`: used in ways analogous to `contextJSON` and `contextraw`. This is the set of fields received by the WSC in its request, which will directly be useful for processing the request.
* return value `reqID`: if all goes well, the function will return a unique string ID of the queued request
* return value `err`: error if any, as per the Go convention

**Processing**

This function will generate a unique batch ID, write a record in `batches`, a record in `batchrows`, and queue a message in the message bus work queue. This message will carry `app`, `op`, the batch ID and `contextraw`, and one element in its data array with `line` set to `0`, `inputraw` from the input parameters.

**Response**

It will respond with the request ID (which in this case is what we store in `batches` and `batchrows` as batch ID).

## `Alya.SlowQuery.Done()`

This function is used by the application code to check if a slow query is complete or not. This is a polling request, and ideally must be called only at intervals of several seconds.

``` golang
func S SlowQuery Done(reqID string)
            (trylater bool, resultJSON string, messages []AlyaMessage_t, err error)
```

**Request**

The input parameter is self-evident

**Processing**

The function will check REDIS to see if there is any entry with the key 
```
ALYA_BATCHSTATUS_e7a6f2b0-ba91-11ee-a1e9-1ff5fe17fe87
```
If such a key exists, then the value will be any of the five values used in the `status` column of `batches`. If such a key exists, the code will decide its action based on this value. Else it will look up the record in `batches` to see if `status` is `success`, `failed` or `aborted`. If it is `success` or `failure`, it will return the data from the corresponding `batchrows` table in the format specified and set `trylater` to `false`. In the case of an aborted batch, there will be no record in `batchrows`, therefore no data will be retrieved from that table and returned. Else if the value is not any of these three, the function will return `trylater` as `true`, and will insert a record into REDIS with the key in the format given, the value as the status as extracted from the database, and an expiry time of duration configurable *via* the global config parameter `ALYA_BATCHSTATUS_CACHEDUR_SEC`. This figure will be an integer number of seconds, typically of the order of 15-60.

In the key format given above, the substring after `BATCHSTATUS` is the request ID of the slow query.

**Response**

The output parameters will be defined depending on whether `trylater` is `true` or `false`. If it is `true`, then none of the other parameters will carry useful data. If it is `false`, then
* `resultJSON` will carry a JSON data structure which will be unmarshalled by the caller to extract the result of the processing. It's possible that some of the fields in `resultJSON` may be object IDs in the object store, in case the processing function generated big data objects like reports as output.
* `messages` will be an array of error messages in the format supported by Alya. This array will be empty if there is no error.
* `err` will carry an error status as per Go convention. If the `status` field of the `batches` record has `success`, then this parameter will indicate the error-free status. Otherwise, it will indicate the failure status.

## `Alya.SlowQuery.Abort()`


## `Alya.Batch.Submit()`

This function is used by the application code to submit a batch to the batch processing framework.

``` golang
type BatchInput_t struct {
    lineno int
    inputJSON string
    inputraw any
}
func B Batch Submit(app string, op string, contextJSON string, contextraw any, batchinput []BatchInput_t)
        (batchID string, err error)
```
where
* `app`, `op`, `contextJSON` and `contextraw` are the same as for `SlowQuery.Submit()`
* `batchinput` contains all the data for all the rows of the batch. This array must have at least one entry, and at most the number specified in the global config `ALYA_BATCHROWMAX`. (Typically, this value will exceed 100,000.)

**Processing**

This function will generate a unique batch ID, write a record in `batches`, many records in `batchrows`, and queue one or more messages in the message bus work queue to cover all the elements of `batchinput`. The rows in `batchrows` will carry `line` and `inputJSON` from the corresponding elements of `batchinput`. The messages queued into the work queue will each carry `app`, `op`, the batch ID, `contextraw`, and (typically) many elements in their data arrays. Each element in the array of each message will have `line` and `inputraw` set to the values from the corresponding elements in the `batchinput` array.

The number of messages generated from one batch depends on the size of data in each element of `batchinput` and various global configuration parameters. Each message is called a block or chunk. A batch, when submitted, gives rise to many chunks, and each chunk may be processed by a different processing function running in a different asynchronous thread on a different instance of Alya. Thus is the load distributed and thus is Alya able to deliver horizontal scalability.

## `Alya.Batch.Done()`

This function will be used by the application code to poll the batch processing framework and check if a specific batch is complete or not.

``` golang
func B Batch Done(reqID string)
            (trylater bool, resultJSON string, blobs []string, messages []AlyaMessage_t, err error)
```
**Request**

The input parameter is self evident.

**Processing**

The function will first check REDIS for an entry with the key
```
ALYA_BATCHSTATUS_e7a6f2b0-ba91-11ee-a1e9-1ff5fe17fe87
```
where the substring after `BATCHSTATUS` is the batch ID. If the key returns 

## `Alya.Batch.Abort()`



## `Alya.Batch.Processor()`
