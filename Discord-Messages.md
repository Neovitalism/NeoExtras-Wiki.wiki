***

# Overview
Discord messages are messages sent to discord if DiscordSRV is installed. Removing a `discord` section will not send anything to discord.

## Format
```yaml
    discord:
      channel: "extras-broadcasts" # The channel this message will be sent to. The channel must be registered in DiscordSRV's config here: https://docs.discordsrv.com/master/config/#Channels
      message: "" # The literal text in this message.
      embed: # The embed with this message. Removing this section removes the embed.
        color: "#91F4FF" # The colour of the embed.
        author: # The author of the embed.
          text: "" # The name of the Author.
          url: "" # The URL that clicking on the Author text will link to.
          image-url: "" # The URL of the image shown as the Author.
        thumbnail-url: "" # The URL of the thumbnail image for the embed.
        title: # The title of the embed.
          text: "**A Legendary pokémon spawned!**"
          # url: ""
        description: "A Legendary {palette}{form}{pokemon} spawned <t:{unix}:R> on {player} at {x}, {y}, {z} in a{n} {biome} biome in {world}!"
        fields: # The fields section. Supports infinite fields.
          example-field: # This name does not matter.
            name: "Example Field Name" # The name of the field.
            text: "Example Field Text" # The text in the field.
            inline: true # Whether or not the field is inlined.
        footer:
          text: "Courtesy of NeoExtras <3"
          # image-url: ""
      webhook:
        name: "NeoExtras Broadcasts"
        # avatar-url: ""


```
***

**This wiki is in progress, it may not have everything you're looking for.**