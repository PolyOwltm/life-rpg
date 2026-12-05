# Life RPG: your to-do list, but it's an RPG

I wanted my tasks to feel like quests. So I made a glass bar that sits right above the Windows
taskbar, and every task, stand-up and treadmill walk I finish gives me XP, levels and Credits.

(I'll put the website here once it's done.)

## See it in action

[image: the bar over the desktop, glass showing the windows behind it]

[image: a level-up, with the notif stack]

The glass is real. It blurs and bends whatever's behind the bar (closest approximation, trying to find a better way), even your other apps, with
actual rounded corners.

## What it does

- You type tasks like you'd say them: "gym every tuesday at 12:30 pm", "pay rent by friday",
  "read 30 min every third day". No AI. It just reads the words from an extensive word list.
- Every task gives you XP and Credits and levels up one of five life skills: Vitality, Craft,
  Intellect, Hearth and Spirit.
- Stand-up reminders at the times you pick, not some random interval. If you walk away from your desk, it counts.
- Treadmill walks from Apple Health count toward your walk goal for the day, might change this.
- Done tasks go into a Quest Journal, kind of like your own quest log, with your streak.
- It gets out of the way when you're not using it. Push your cursor to the bottom of the screen
  and it slides right back but you'll be able to change this in settings.

### Where it's going

I want this to grow over time. 

Next up: classes you unlock at guilds in different towns, a world
map you travel in real time, towns you rebuild, fights that play out on their own while you work,
and a Reward Shop where you spend Credits on real-life treats you actually earned.

## Themes

Six glass themes. Each one has sliders for blur, darkness, colour and how much the edges bend,
plus whatever accent colour you want.

[I'll put some images here]

## Inspirations

Stuff I love that shaped this:

- **Sword Art Online:** the in-world menus. That floating, tactile buttons but closer to Mac.
- **macOS Tahoe:** the liquid glass. I wanted that on Windows, but i'm still trying to figure it out.
- **Final Fantasy XIV: A Realm Reborn:** you don't start with a class. You earn it by going to
  that class's guild and doing its quest. They exist in separate towns and i might be adding expansions.
- **Bravely Default:** rebuilding towns (norende), and each town opening up new stuff the more you put in.
- **Delicious in Dungeon:** cooking what you find out there into meals that help you with included buffs.
- **Lumabar:** a glass bar on Windows done right, and updates that just happen from Settings. I love this app.

Life RPG isn't affiliated with any of these. They're just what i grew up with.

## Your data

Everything's saved as plain markdown files in `Documents\Life RPG`. Open them in whatever app
you want, back them up, sync them, or move the folder from Settings. I have a tendency to move my data across apps like obsidian, so i wanted to give people the same freedom.

## Privacy

- No account, no server, no analytics, no AI.
- The only time it goes online is to check this page for updates. Turn off Automatic updates in
  Settings and it never does.

## Requirements

- Windows 10 or 11, 64-bit
- No admin rights needed

## Get it

Grab `Life RPG_x.y.z_x64-setup.exe` from [Releases](../../releases/latest) and run it.

The first time, Windows might say "Windows protected your PC". Click **More info**, then
**Run anyway**. After that it updates itself from Settings > Updates.

## This repo

This repo is just for releases. Each one has the installer and a `latest.json` file that the
app checks to update itself. Every installer is signed, and the app won't install an update
if the signature doesn't match. The source code isn't public.

## Contact

Questions, I'll be updating this readme with my email and socials.
