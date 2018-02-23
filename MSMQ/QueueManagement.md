# Queue Management

To check if a queue exists and crete it if not

    if(MessageQueue.Exists(@".\private$\MyServiceQueue") == false)
    {
        MessageQueue.Create(@".\private$\MyServiceQueue",true);
    }