# Feature
there are some functions in my library that need to be explained how they work

## Break after commands

after user send command message, you handle two event: onCommand and onNewMessage.

if you don't want to check onNewMessage after command, you need add flag in bot:
```java
public class main extends LongPoll {

    Bot bot;

    public static void main(String[] args) {
        new main("token", id);
    }

    public main(String token, int group_id) {
        super(token,group_id);
        bot = new Bot(group_id, token, PREFIX);
        // set a boolean flag about the need to check onMessageNew event after the command message
        bot.setBreakAfterCommand(true);
        // reg new command and print all arguments after command message
        regCommand("test command");
    }

    // this event doesn't work because the false flag was set
    @Override
    protected void onMessageNew(Message message) {
        System.out.println("NEW MESSAGE="+message);
    }
     
    @Override
    protected void onCommand(Message message,String command, String[] args) {
        Message m = new Message();
        m.setText("ARGS="+String.join(" ",args));
        // reply with a message to a message
        m.setReply(message);
        bot.sendMessage(m);
    }


}
```
## Group action
the bot can handle some group actions such as: onGroupChatKickUser, onGroupChatInviteUser, onGroupChatTitleUpdate, onGroupChatPhotoUpdate, onGroupChatPhotoRemove.
```java
public class main extends LongPoll {

    Bot bot;

    public static void main(String[] args) {
        new main("token", id);
    }

    public main(String token, int group_id) {
        super(token,group_id);
        bot = new Bot(group_id, token, PREFIX);
    }
    
    @Override
    protected void onGroupChatKickUser(int memberId, Message message) {
        System.out.println("KICKED USER ID="+memberId);
    }

    @Override
    protected void onGroupChatInviteUser(int memberId, Message message) {
        System.out.println("INVITE NEW USER WITH ID="+memberId);
    }

    @Override
    protected void onGroupChatTitleUpdate(String newChatName, Message message) {
        System.out.println("NEW TITLE="+newChatName);
    }
}
```
## Handle command
bot can handle command
```java
public class main extends LongPoll {

    Bot bot;

    public static void main(String[] args) {
        new main("token", id);
    }

    public main(String token, int group_id) {
        super(token,group_id);
        bot = new Bot(group_id, token, "!");
        //  bot will be triggered if a message from the user starts switch !command test
        onCommand("command test");
        //  bot will be triggered if a message from the user starts switch !command
        onCommand("command")
    }

    @Override
    protected void onCommand(Message message,String command, String[] args) {
        Message m = new Message();
        m.setText("ARGS="+String.join(" ",args));
        // reply with a message to a message
        m.setReply(message);
        bot.sendMessage(m);
    }
}
```
