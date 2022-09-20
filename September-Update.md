![sept](https://user-images.githubusercontent.com/49081673/191360891-48834d73-5ced-40f3-8eab-acc1a5a3a665.png)
September is coming to a close and I'd like to reflect on the past few weeks.

This is the first page of the annual consultation or update on the KONOHASCII game. In this way, even if the pacing is slow, at least I can tell you what's happening. It's also an excellent opportunity to motivate myself and to be productive. I'll also try to keep it short and exciting.


![Névtelen-1](https://user-images.githubusercontent.com/49081673/191366180-b6a6ee93-c16a-4f10-b876-c66934ce75a7.png)

The end of a month is the last ten days, which I'll address as late-month from now on. We'll take a look back at the previous and current months.

As of the 20th, I committed three pushes to the main branch. You can access these files and commits on the GitHub repository!
![image](https://user-images.githubusercontent.com/49081673/191364131-c170e172-341e-479f-a96b-d565853fe2c3.png)

# Progress on the basic enemy
You can read more about the behavior, [here](https://github.com/marloss/konohASCII/issues/4)!

The current task was to make a dynamic basic enemy, which will be flexible enough to react to anything. To make an enemy, so complex is a hard task, to say the least. My method is to look at most scenarios and generalize a solution, but give it a few breaks, so it can realign itself when in a pickle. 
The basic enemy must have a pathfinding system suitable for the game environment. As I looked at my options I came to a conclusion, that either I'll have to use a framework, or design my own pathfinding. I'm still hesitating about the decision, but development can't halt completely, so I'll push it aside as of now. When I'll have more time. (more on that later.)

# Rethinking the player agility
You can read more about the currently implemented movement, [here](https://github.com/marloss/konohASCII/issues/6)!

As you may have experienced, Naruto has some useful abilities. They can walk, jump, grapple the wall, and jump from the wall. Seems vague for a 2D action platformer, and you're right! I came to the realization when participating in a [local game jam](https://www.facebook.com/events/336379091958149/?acontext=%7B%22event_action_history%22%3A[%7B%22extra_data%22%3A%22%22%2C%22mechanism%22%3A%22left_rail%22%2C%22surface%22%3A%22bookmark%22%7D%2C%7B%22extra_data%22%3A%22%22%2C%22mechanism%22%3A%22left_rail%22%2C%22surface%22%3A%22bookmark%22%7D%2C%7B%22extra_data%22%3A%22%22%2C%22mechanism%22%3A%22calendar_past_events_unit%22%2C%22surface%22%3A%22bookmark_calendar%22%7D]%2C%22ref_notif_type%22%3Anull%7D). We designed a fluid-movement system based on the [GMTK](https://gmtk.itch.io/platformer-toolkit) guide. Compared to theirs, mine feels like a robotic mess. Works, but it's not good. So I decided to rework the movement, and expand it with new elements. Such as wall-running at 90, 180, and 270 degrees, pushing against the wall, walk animation, and stop-sliding. The priorities have shifted, as the movement system is more-easily to implement. A lot depends on the movement, if it's great, the game feels amazing!

# Sprite work
You can read more about the issue, [here](https://github.com/marloss/konohASCII/issues/20)!

Sprites are the most unique aesthetic of KONOHASCII. The idea is built on top of it. It's a fine line, which segregates it from any other 2D action platformer. Producing the artwork for the game is the most exhausting. I mainly consider myself a Game designer and programmer at heart, my art is passable at best. It's a torture-producing art with this method. It's basically dragging and dropping layers on top of the art. The biggest con is the time consumption. A bigger sprite sheet might take 5 or 6 hours to make. However, it's the no-brainer part of the production, which can be assigned at the late scope. I realized to make the player stand out from the background, the background must be colored in. It's a revelation, I know! So this issue consists of making backgrounds for already existing sprites and making new sprite sheets.


![Névtelen-1](https://user-images.githubusercontent.com/49081673/191370609-d54f6faf-b373-4e76-9a17-0a3fa40cf708.png)

As we speak, you can check the issue and the project page to see the latest changes in the scope. We're still in early development, and the scope is roughly calculated. However, I make mistakes during productions. I'm not a professional, and it's unfortunately still a hobby. I'm still learning even after 5 years of studying, and I hope I'll be in the long run. You can always just ask me about the project or reach me basically on any social media. Feel free to do so!


![news](https://user-images.githubusercontent.com/49081673/191371083-b7ec8020-335d-4131-b699-c3259628fce7.png)

In September I made an Instagram, where I addressed the news.
As you may know, I'm studying at the University of Pécs Faculty of Sciences, which is a huge deal for me! It's like I'm smart or something haha. Because of this, I'll have less time to work on the game. I don't expect tears of sadness, because nobody really cares about the project (to my knowledge), which is okay. It's not the most creative project, but coming up with your own game idea is harder than anybody thinks. Executing a huge project as an indie developer is exhausting and tireless work. You have to do a 30+ man job as a solo developer. Looking further than the martyr competition, it's also one of the greatest forms of art expression, since almost every branch of humanity can merge into one entity. I know what I want, and what I'll do, so if you're following me, thank you so much, if you don't you're also cool! The project is going forward at a slow, but constant pace. I can say that you should expect updates about the project from me!

You can catch me on social media, or reach out [here](https://linktr.ee/devley0)! Thanks for reading, stay tuned for more development updates!