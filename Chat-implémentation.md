# Using the chat

The chat module included in Spred Media Service is quite simple to implement. If you wish to do it, here are the multiple endpoints you need to add to your socket.io client (you should have already some if you passed the authentification part).

All endpoints are ***ping-pong***. Meaning that you have to send data on them and you can also receive data on them.

### MESSAGES

#### Send -> 
```
{
   text: TEXT_MESSAGE // The message you want to send
}
```

#### <- Receive
```
{
   text: TEXT_MESSAGE // The message content,
   id: MESSAGE_ID // The id of the message,
   sender: SENDER_PSEUDO // The sender of this message (his pseudo)
}
```


### QUESTIONS

#### Send -> 
```
{
   text: TEXT_MESSAGE // The question you want to ask
}
```

#### <- Receive
```
{
   text: QUESTION_MESSAGE // The question content,
   id: QUESTION_ID // The id of the question,
   sender: SENDER_PSEUDO // The sender of this question (his pseudo),
   nbVote: NBVOTE // The current number of vote for this question (his pseudo)
}
```

### DOWN_QUESTION

#### Send -> 
```
{
   id: QUESTION_ID // The id of the question you wish to downvote
}
```

#### <- Receive
```
{
   text: QUESTION_MESSAGE // The message content,
   id: QUESTION_ID // The id of the question,
   sender: SENDER_PSEUDO // The sender of this question (his pseudo),
   nbVote: NBVOTE // The current number of vote for this question (his pseudo)
}
```

### UP_QUESTION

#### Send -> 
```
{
   id: QUESTION_ID // The id of the question you wish to upvote
}
```

#### <- Receive
```
{
   text: QUESTION_MESSAGE // The message content,
   id: QUESTION_ID // The id of the question,
   sender: SENDER_PSEUDO // The sender of this question (his pseudo),
   nbVote: NBVOTE // The current number of vote for this question (his pseudo)
}
```

***All events are here written in UPPERCASE, but they should be done in your code in lowercase.***

When you receive a down_question or up_question, you have to update by yourself the nbVote value. ***It will be done by the server in further release.***