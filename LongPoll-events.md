# LongPoll events
**this page explains all the LongPoll events created in the library**

**You can find out more about all the objects on the next page**


## OnMessageNew
occurs on every new message. Passes the Message object
```java
    @Override
    protected void onMessageNew(Message message) {
        System.out.println(message.getText());
    }
```
## onMessageTypingState 
> **don't work in group chat**

occurs every time the input state changes from users to the bot. Passes the MessageTypingState object
```java
    @Override
    protected void onMessageTypingState(MessageTypingState type) {
        System.out.println(type.getState());
    }
```
## onMessageEdit
> **don't work in group chat**

occurs every message edit. Passes the Message object
```java
    @Override
    protected void onMessageEdit(Message message) {
        System.out.println(message.getText());
    }
```
## onMessageEvent
occurs every callback button pressed . Passes the MessageEvent object
```java
    @Override
    protected void onMessageEvent(MessageEvent messageEvent) {
        System.out.println(messageEvent.getPeerId());
    }
```
## onMessageAllow
occurs every time the user allows sending messages. Passes the MessageAllow object
```java
    @Override
    protected void onMessageAllow(MessageAllow messageAllow) {
        System.out.println(messageAllow.getUserId());
    }
```
## OnMessageDeny
occurs every time the user deny sending messages. Passes the MessageDeny object
```java
    @Override
    protected void onMessageDeny(MessageDeny messageDeny) {
        System.out.println(messageDeny.getUserId());
    }
```

## onSomeEvent
this event is made for an event that has not yet been processed in the bot's libraries and transmits the event type and the JSONObject of this message
```java
    @Override
    protected void onSomeEvent(String type, JSONObject object) {
        System.out.println("EVENT="+type);
    }
```