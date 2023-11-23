### [Make Slash Commands](https://discordjs.guide/creating-your-bot/slash-commands.html)
Discord allows developers to register slash commands, which provide users a first-class way of interacting directly with your application.

Slash commands provide a huge number of benefits over manual message parsing, including:

Integration with the Discord client interface.
- Automatic command detection and parsing of the associated options/arguments.
- Typed argument inputs for command options, e.g. "String", "User", or "Role".
- Validated or dynamic choices for command options.
- In-channel private responses (ephemeral messages).
- Pop-up form-style inputs for capturing additional information.
...and many more!

![](https://i.stack.imgur.com/572AU.png)
### [Make Embeds Messages](https://discordjs.guide/popular-topics/embeds.html#embed-preview)
![](https://i.imgur.com/89M8Pva.png)

### [Manage Reactions](https://discordjs.guide/popular-topics/reactions.html#reacting-to-messages)

### Interactive Message Components
**Action Rows**
Action rows are a fairly simple form of layout component. A message may contain up to five rows, each of which has a "width" of five units. This can be thought of as a flexible 5x5 grid. A **button **will consume one unit of width in a row, while a **select menu** will consume the whole five units of width. At this time, these are the only types of components that can be sent in a message.

[Buttons](https://discordjs.guide/message-components/buttons.html#building-buttons)
<br />
Buttons are available in a variety of styles and can be used to provide permanent interfaces, temporary confirmation workflows, and other forms of additional interaction with your bot.
![](https://i.imgur.com/XQGYAF8.png)

[Select Menus](https://discordjs.guide/message-components/select-menus.html#building-string-select-menus)
<br />
Select menus are one of the MessageComponent classes, which can be sent via messages or interaction responses.
![](https://i.imgur.com/1yKQBjq.png)

### [Modals](https://discordjs.guide/interactions/modals.html)
With modals you can create pop-up forms that allow users to provide you with formatted inputs through submissions. Unlike message components, modals aren't strictly components themselves. They're a callback structure used to respond to interactions.
<br />
![](https://i.imgur.com/Zdgr1z2.png)

### [Context Menus](https://discordjs.guide/interactions/context-menus.html)
With modals you can create pop-up forms that allow users to provide you with formatted inputs through submissions. Unlike message components, modals aren't strictly components themselves. They're a callback structure used to respond to interactions.
<br />
![](https://discordx.js.org/assets/images/user-context-1f212792cc743b6de5d322599e62228d.jpg)