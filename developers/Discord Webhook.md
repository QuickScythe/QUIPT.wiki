# Discord Webhooks
QUIPT provides an easy way to send messages to Discord webhooks. This can be useful for sending notifications to Discord channels from your server.

## Creating a Webhook
To create a webhook it's recommended to use the [`WebhookManager`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/utils/network/discord/WebhookManager.html) class to both create the webhook, and save it to a file for use later. Below is an example of how to create a webhook.

```java
public void createWebhook() {
    // When you copy the Webhook URL from Discord, it will look something like this:
    // https://discord.com/api/webhooks/123456789012345678/abcdefghijkl-mnopqrstuvwxyz1234567890
    // The first part is the ID (123456789012345678) 
    // The second part is the token (abcdefghijkl-mnopqrstuvwxyz1234567890)
    Webhook webhook = WebhookManager.add("webhook-key", "id", "token");
}
```

## Sending a Message
To send a message to a webhook, you can use a [`WebhookManager#send`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/utils/network/discord/WebhookManager.html) method. Below is an example of how to send a message to a webhook.

```java
public void sendMessage() {
    //You can send either a simple message with a String or a more complex message with an Embed
    WebhookManager.send("webhook-key", "Hello, World!");
    
    Embed embed = new Embed();
    embed.title("Hello, World!");
    embed.description("This is a test message.");
    embed.color(Color.RED);
    embed.addField("Field 1", "Value 1", true);
    WebhookManager.send("webhook-key", embed);
            
}
```