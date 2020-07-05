Welcome to the stock_event_handler wiki!
##  Design:
   ### Worker Threads: 
     * FileReaderWorker: this thread reads each line and process it to configured FSHM workers.
     * FsmWorker: These workers(no of configured subscriptions) read all incoming events(Blocking Queue) for configured subscribed stocks. 
     * WebSocketWorker: This worker reads all notification events from Queue and sends it to client using sockets.
  ### File reader FWK:
     * A generic pre-loaded config file reader(factory pattern) [fwk](https://github.com/suryakantade/stock_event_handler/blob/master/src/main/java/com/surya/crudproject/common/fileutil/util/MappingFileUtil.java) 
  ### Socket Listener Utility:
     * Added a socket listener Utility as part of debugging and validation 
##  Data Structure : 
     ### Queue: * to pass event streams among worker threads
     ### Map: to maintain Queues for separate FsmWorker queues in FileReaderWorker, have a list to maintain multi subscription config for same 
          stock symbol
     ### List, Set : for many other purposes 
##  Setup instruction: 
     *     checkout code 
     *     change subscription config inside **config/mapping/stored_data/subscription_config.txt**
     *     build and run using gradle command
     *     check log(**/logs**)
     *     listen to localhost:6666 for socket messages

## Assumption:
    *      start time of any subscribed trade is considered when the first event for that trade symbol comes 


 

         
