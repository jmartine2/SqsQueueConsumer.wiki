SqsQueueConsumer is a very simple and easy-to-use Java library that monitors an [Amazon SQS (Simple Queue Service)](https://aws.amazon.com/sqs/) message queue for new messages that come in. As each message is received, it is processed via a method that you provide (by implementing a single-method Java interface) to handle it.

How to use:

1. Log into your Amazon AWS Console and go to the [SQS Management Console](https://console.aws.amazon.com/sqs/).
2. Create a new queue or navigate to an existing one that you want to consume.
3. (Optional but recommended) - Enable [long polling](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-long-polling.html) by setting the "Receive Message Wait Time". I recommend using the maximum value of 20 seconds. Doing this will cause SQS to wait up to 20 seconds on each poll request for any new messages to come in before returning an empty response. This will reduce network traffic.

![Enabling Long Polling](https://user-images.githubusercontent.com/19214902/35001636-fe295990-fa9b-11e7-9965-b9fb480f66a2.PNG)

4. Make note of 

