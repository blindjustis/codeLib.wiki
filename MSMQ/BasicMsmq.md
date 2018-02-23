# Basic send and recv
Note that msmq needs to be installed and the queue needs to be created in the msmq node in computer management.

    private void SendMessage(string title, string message)
    {
        var msmqMsg = new Message { Label = title, Body = message, UseDeadLetterQueue = true };

        var q = new MessageQueue(".\\private$\\TestQueue");
        q.Send(msmqMsg);
    }

    private string GetMessage()
    {
        var q = new MessageQueue(".\\private$\\TestQueue");
        try
        {
            var msmqMsg = q.Receive(new TimeSpan(0, 0, 10));

            if (null == msmqMsg)
                return "No Message";

            msmqMsg.Formatter = new XmlMessageFormatter(new String[] { "System.String,mscorlib" });
            return msmqMsg.Body.ToString();
        }
        catch(MessageQueueException)
        {
            return "No messages in Queue";
        }
    }