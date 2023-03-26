# MessageStatus
`MessageStatus` corresponds to the possible states a message can be in.

 ##  MessageStatus.pending
When a new message is created, its status defaults to `MessageStatus.pending`. A message in this status denotes that the message has not been sent yet.
This state persists when the network is flaky or somehow your backend implementation to send messages tackles some error.
 ##  MessageStatus.undelivered
This state must be set right after `MessageStatus.pending`, It denotes that the message has been successfully sent to another user.
 ##  MessageStatus.delivered
This state must be set right after `MessageStatus.undelivered`, It denotes that the message has been successfully sent and received by another user and you have got that message's delivery receipts/confirmation.
 ##  MessageStatus.read
This state must be set right after `MessageStatus.delivered`, It denotes that the message has been successfully sent, received, and read by another user and you have got that message's read receipts/confirmation.