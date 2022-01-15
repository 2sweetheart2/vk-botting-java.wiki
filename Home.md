# vk-botting-java
vk-botting-java is a basic package to build async VK chatbots

> Note: If you have any suggestions/questions/feedback for this wiki 
> please contact [SweeTHearT#3200](https://discordapp.com/users/719280002079654069) via Discord

before using my library, check [official VK API documentation](https://dev.vk.com/method)
## Quiq start:
First of all, in your vk group (bot) in the settings, you need to create a token and set the longpoll API.

You can find these in Manage -> API usage -> Access tokens AND Long Poll API.

In the Long POll API section, you need to enable it and select which events you need in the event type.
***
## Download

download the library from [here](https://github.com/2sweetheart2/vk-botting-java/releases/latest), add this file into your project.

For download intellij IDEA: put jar library into some place in your project -> right click on jar library -> select "Add as library..."

***

## Start up bot:
```java
public class main {
    
    Bot bot;
    public static void main(String[] args) {
        new main("your group token", your group id);
    }

    public main(String token, int group_id) {
        bot = new Bot(group_id, token, PREFIX);
    }
    
}
```
## Send message:
to send a message from a bot, you need to create a message object with the text and the chat peer id
```java
public class main {

    Bot bot;
    public static void main(String[] args) {
        new main("token", id);
    }

    public main(String token, int group_id) {
        bot = new Bot(group_id, token, PREFIX);
        Message message = new Message();
        message.setText("simple text");
        message.setPeerId(2000000001);
        bot.sendMessage(message);
    }

}
```
## Send another method
the second parameter of the method is a string with all parameters you need
```java
public class main {

    Bot bot;
    public static void main(String[] args) {
        new main("token", id);
    }

    public main(String token, int group_id) {
        bot = new Bot(group_id, token, PREFIX);
        bot.sendMethd("user.get","user_id=user_id...",(response, code) -> {
            System.out.println("RESPONSE="+response+"\nCODE="+code);
        });
    }

}
```
## Handle Events
There are two ways you can handle LongPoll events

### First way:
you create another class and extends LongPoll:

Main.class
```java
public class main {

    Bot bot;

    public static void main(String[] args) {
        new main("token", id);
    }

    public main(String token, int group_id) {
        bot = new Bot(group_id, token, PREFIX);
        new LongPollHandler(token, group_id);
    }

}
```
LongPollHandler.class

Be careful, in order for LongPoll to work, you need to create a constructor with super(token, groupId)
```java
public class LongPollHandler extends LongPoll {
    public LongPollHandler(String token, int group_id) {
        super(token, group_id);
    }

    @Override
    protected void onMessageNew(Message message) {
        System.out.println(message.getText());
    }

    @Override
    protected void onReady() {
        System.out.println("Bot is ready to work");
    }
}
```
### Second way:

You do the same thing, but only in the main class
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
    protected void onMessageNew(Message message) {
        System.out.println(message.getText());
    }

    @Override
    protected void onReady() {
        System.out.println("Bot is ready to work");
    }
}
```