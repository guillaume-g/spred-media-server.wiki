# Authentication

This page will cover the process of authentication to the Spred Media Service.

### Step 1

Install one of those libraries \:
- [Socket.io](https://github.com/socketio/socket.io-client) for Javascript
- [Socket.io](https://github.com/socketio/socket.io-client-java) for Java

### Step 2

You need to connect to the Spred Media Service. Let's assume that the server is running on **http://localhost:8443**.

On connection you will receive an event called **auth_request**. This is the event that the server send to ask an authentification.

To complete it, you need to answer on the event **auth_answer** with the following payload \:

```
{
   token: the token that you get from Spred REST API,
   sdpOffer: The SDP Offer you get from Kurento
}
```

The Spred Media Service will ping the answer on your socket event named **auth_answer**.

### Step 3

You will get the following answer \:

```
{
   status: This is the status of the auth request -> accepted or rejected,
   sdpAnswer (when accepted): This is the SDP Answer needed by Kurento,
   user (when accepted): This is your user pseudo,
   message (when rejected): Error message
}
```

Just connect the SDP Answer to an Kurento WebRTC Peer and you're good to go.

