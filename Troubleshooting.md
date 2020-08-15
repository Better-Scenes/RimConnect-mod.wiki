# Help I've got a problem?!?!?!?!

## Polls appear to be created and end immediately, what's going on?

We currently have an issue where the UI decides the end time of the poll. If your computer does not sync its time properly and is out by even a couple of minutes, it will result in polls either finishing immediately or lasting longer than it should. This can easily be fixed by setting your time to be automatically synced. Something like [this](https://answers.microsoft.com/en-us/windows/forum/windows_10-other_settings-winpc/how-to-force-windows-10-time-to-synch-with-a-time/20f3b546-af38-42fb-a2d0-d4df13cc8f43)

## When I try to connect to RimConnect from RimWorld settings, nothing happens

This could be a range of issues. The easiest one to check is to make sure that your secret is correct. If it is, open the RimWorld debug log (You'll need to have developer mode enabled) and see if there is any useful information in there. If you can't decipher it drop by our Discord.

An obscure issue we found is that if you have a proxy setup it'll fail to create connection to our server all together. Follow step 2 in [this](https://thegeekpage.com/disable-proxy-settings-in-windows-10-through-registry/) article, and if your screen looks like the below image, disable the proxy checkbox and set the "Automatically detect settings" checkbox.

![Proxy settings](https://raw.githubusercontent.com/Better-Scenes/RimConnect-mod/master/images/wiki/ProxySettings.png)

## People aren't accumulating silver

There is a known bug where if you load a game before putting your secret in, people can't accumulate points. This is easily fixed my saving your game, and reloading the map. We'll fix this soon, it's one of the tasks we have to stabilise the current release of RimConnect

## I can't see the overlay in my stream

This could be because you have either a) not installed the extension or b) not set it in your overlay slot. If you've double checked this, something might be broken and you should let us know.

## Your problem not covered here?

Well, that's all we have for the moment. When we have helped some people that are having other troubles we will update this section. In the mean time feel free to come and ask the devs over in our Discord channel: https://discord.gg/HmNA7Sb