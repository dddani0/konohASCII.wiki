![DEL](https://user-images.githubusercontent.com/49081673/215279223-05db4580-03fb-4f04-b5c2-3f14d5f6a049.png)

Greetings! January may have ended, but the year has just begun. I'll address essential topics in this issue.

***

As of the 28th, I made thirty commits to the main branch! You can access these files and commits on the GitHub repository!

![image](https://user-images.githubusercontent.com/49081673/215279491-316dbdef-e1e5-467b-ae05-c3c7fd67ec58.png)

***

# Advanced movement: afterthoughts!
You can read more about the movement system, [here](https://github.com/marloss/konohASCII/issues/21)!

[After the publication of the previous developer notes](https://github.com/marloss/konohASCII/wiki/November-and-December-Update#advanced-movement), I finished up the wall movement. It's a bit buggy, but I'm looking forward to fixing things in the future.

# Menu system
You can read more about the menu system, [here](https://github.com/marloss/konohASCII/issues/35)!
I think a good pause menu is placed somewhere between the 'stylish' and 'functional' end of a gradient.

![image](https://user-images.githubusercontent.com/49081673/215279851-0afa01de-e862-439c-999a-44f63f6bf31f.png)

I made it so it showcases useful information (like timer, current weapons, loadout, etc), but also be stylish with the transitions and such. While not finished, I made it so it can be expanded with hover tooltips and more submenus.

# Target dash: WHOOSH!
You can read more about the Target Dash system, [here](https://github.com/marloss/konohASCII/issues/37)!

I wanted to make an attack similar to the Specter Knight move. Can you see the resemblance?

![ezgif com-gif-maker (8)](https://user-images.githubusercontent.com/49081673/215284265-f50b5f04-f478-4253-829c-1827daf408ba.gif)

If you don't know (shame on you!), Specter Knight is from the Shovel Knight, Specter of Torment campaign.

I made it so it's a swift move you can pull off. You may dash from above or below. Both options can be executed only in midair, which staggers the enemy. A window of vulnerability.

# Ninja tools
You can read more about the Secondary Weapon, [here](https://github.com/marloss/konohASCII/issues/23)!

I fleshed out the throwable weapons, so it serves their purpose. I wanted to design a handful of weapons, each with its pros and cons. For the near future, I plan to make it so you can apply effects, such as an explosion on impact, bleeding damage, and poison damage. I also want to have a rigged shuriken. Once the player activates it, the weapon homes to the nearest target.

***

![whatsnext](https://user-images.githubusercontent.com/49081673/215284986-19d67277-545c-4d2f-a6dd-9625e57298dc.png)

When you develop something, you should strive to maintain it. The current codebase is very fragile. I always planned on eventually rewriting, but before it becomes a daunting task, I'll take it upon myself to do it now!

I've recently learned about delegates, events, and unity events which is mindblowing, considering that I've been using unity for half a decade! I also want to reduce dependency.

The current model - if I graph it - looks like this:

![image](https://user-images.githubusercontent.com/49081673/215285905-d977a4db-ec25-4c78-89c7-f04c48846f28.png)

It should be like this:

![image](https://user-images.githubusercontent.com/49081673/215285976-9749478e-e66a-4319-b00c-9b7138d1a080.png)

That's a bit simplified, but to take away, dependency is unavoidable but could be reduced, with the proper use of tools, which C# operates with! 
So in the following weeks, I'll rework the scripts!

I also wish to precisely set the scope, to be able to finish the game. To motivate myself, I'll try to post more frequently.

***

![DEL](https://user-images.githubusercontent.com/49081673/215286561-2d1f2966-0552-4e28-b001-953ec29a13a8.png)

I do have not much to share, but I'll wish to participate in the [upcoming, local game jam, on February 6th](https://globalgamejam.org/2023/jam-sites/nemesys-games-budapest-jam-site-2023). I had the chance to work with other talented individuals [back in September](https://hungame.blog/2022/08/22/gamejam-hunjam-2022-szept-16-18/). I'm looking forward to this one!

***

You can catch me on social media, or reach out [here](https://linktr.ee/devley0)! Thanks for reading, stay tuned for more development updates!

# _**You can read [More Monthly updates here!](https://github.com/marloss/konohASCII/wiki/Monthly-Updates-(disambiguation))**_