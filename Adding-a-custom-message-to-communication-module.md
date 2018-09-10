# Custom messages (communication module)

The communication module can transport messages of all kind. If a known message is received it does something. What it does is totally up to the users implementation.
Often a user wants to send some sort of trigger to the UAV or ground station. Back in the days it was common to use one of the RC channels to trigger all sorts of actions. This is not very efficient since the RC sends all channels about 100 times/second even if you do not need that high update rates for your action. A simple camera ON/OFF switch would be an example.

So let's say you want to change some setting of a camera connected to your AirPi. To do that you need to execute a command like `mycam -- shuterspeed 500` on the AirPi.
What you do to implement this into DroneBridge is the following:

1. **Define a custom message that follows the specification of the communication protocol.** Just like [the new adjustrc message](https://github.com/seeul8er/DroneBridge/wiki/DroneBridge-communication-protocol#calibrate-rcjoystick). You can put as many parameters in there as you need.
Your message could look like this:
```javascript
{ "destination": 5,
  "type": "mycamshutter",
  "speed": 500,
  "id": 4321
}
```
The parameters destination, type and id are mandatory.

2. **Make the communication module aware of the new message & write the code that should be executed**. [Add an if-clause that runs if your defined message-type is received](https://github.com/seeul8er/DroneBridge/blob/master/communication/DroneBridge_Protocol.py#L365)
3. **Generate a return message** to let the user know your message was received. Eg. it is as simple as calling [rtrn_message = new_ack_message()](https://github.com/seeul8er/DroneBridge/blob/master/communication/DroneBridge_Protocol.py#L367)

That's it! Now just send your newly defined message via UDP to the communication module and let it do the rest.
[Here is an example on how to generate the entire communication message including the CRC32 at the end from a json](https://github.com/seeul8er/DroneBridge/blob/master/communication/db_comm_messages.py#L84). This will return the pure bytes of the message that now can be sent to the communication module (UDP: Port 1605) of the ground station.

With just a few lines of code, a user can implement any custom functionality with ease. No need to waste or flood the carrier with RC channels. No need to generate huge amounts of traffic.