***

# Overview
Discord messages are messages sent to discord if DiscordSRV is installed. Removing a `discord` section will not send anything to discord. An example of the format can be seen [here](#format-example).

## Config
All options below are always possible in any "discord" section.

| Option | Description |
|-|-|
| `channel` | The channel this message will be sent to. The channel must be registered in DiscordSRV's config [here](https://docs.discordsrv.com/master/config/#Channels). If the channel does not exist, the message will be sent to DiscordSRV's "global" channel. |
| `message` | The literal text in the message. |
| `embed` | Options to build an embed to send. Child options can be found [here](#embed-section). Removing this section removes the embed. |
| `webhook` | The webhook used to send this message. Removing this section ensures the message will be sent as the bot. Child options can be found [here](#webhook-section). |

### Embed Section
| Option | Description |
|-|-|
| `color` | The color of the embed, as a hex code. Formatted as "#FFFFFF" |
| `author` | The author section for the embed. |
| `author.text` | A child key to `author`. The name of the author displayed. |
| `author.url` | A child key to `author`. The URL that clicking on the `author.text` will link to. |
| `author.image-url` | The URL of the image shown as the author. |
| `thumbnail-url` | The URL of the thumbnail image for the embed. |
| `title` | The title section the embed. |
| `title.text` | A child key to `title`. The text shown as the title. |
| `title.url` | A child key to `title`. The URL that clicking on the `title.text` will link to. |
| `description` | The description in the embed. |
| `fields` | The field section for the embed. |
| `fields.[key]` | A child key to `fields`. The [key] can be anything, but must not be the same as other [key]s. These are the different fields for the embed. |
| `fields.[key].name` | A child key to `fields.[key]`. The name of the field. |
| `fields.[key].text` | A child key to `fields.[key]`. The text in the field. |
| `fields.[key].inline` | A child key to `fields.[key]`. Whether or not the field is inlined. Only accepts "true" or "false". Not including this option will imply false. |
| `footer` | The footer section for the embed. |
| `footer.text` | A child key to `footer`. The text shown in the footer. |
| `footer.image-url` | A child key to `footer`. The image shown in the footer. |

### Webhook Section
| Option | Description |
|-|-|
| `name` | The sender name of the webhook. If the webhook section is found and not the `name`, the name will default to the name of the bot. |
| `avatar-url` | The avatar image of the webhook. If the webhook section is found and not the `avatar-url`, the avatar will default to the NeoExtras image. |

***

## Format Example
```yaml
    discord:
      channel: "neoextras"
      message: "This is a cool NeoExtras message!"
      embed:
        color: "#FFFFFF"
        author:
          text: "Neovitalism"
          url: "https://github.com/Neovitalism"
          image-url: "https://avatars.githubusercontent.com/u/70066544?s=400&u=95129eee6ed08e3da1d7bd285ecd04a0eee5f56e&v=4"
        thumbnail-url: "https://raw.githubusercontent.com/Neovitalism/NeoExtras-Wiki/main/NeoExtras.png"
        title:
          text: "**A discord message from NeoExtras!**"
          url: "https://github.com/Neovitalism"
        description: "This is just an example discord message from NeoExtras, being sure to use every option available."
        fields:
          example-field:
            name: "NeoExtras is cool!"
            text: "The proof is all over!"
            inline: true
        footer:
          text: "Courtesy of NeoExtras <3"
          image-url: "https://raw.githubusercontent.com/Neovitalism/NeoExtras-Wiki/main/NeoExtras.png"
      webhook:
        name: "NeoExtras"
        avatar-url: "https://raw.githubusercontent.com/Neovitalism/NeoExtras-Wiki/main/NeoExtras.png"
```
***
**This wiki is in progress, it may not have everything you're looking for.**