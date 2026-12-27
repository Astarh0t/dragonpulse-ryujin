# Creating a live wallpaper: the guide

**A single image is enough.** DragonPulse fits it to your screen, saves it in its `fonds` folder, adds three live gauges (processor, graphics card, memory) and animates whatever suits it.

## The easiest way: ask an AI for the wallpaper AND its animations

1. In **Settings**, click **Copy the AI kit** (the “Create your own background with AI” banner, bottom left).
2. Paste it into ChatGPT, Claude or Gemini, then give your idea (“rugby”, “an enchanted forest”…) or attach your own picture. The kit also tells the AI your screen size, so the image stays sharp, even on a very wide screen.
3. The AI works in four steps, one per message, and waits for your approval each time: it first looks at your picture and its world, then offers three complete ideas with a frame to match (bark and leaves for nature, ink strokes and energy for manga, metal and circuits for technology); it shows the image alone; it draws the frame and sets the panels; finally it delivers the `.zip`. Just answer “2”, “mix 1 and 3” or “you choose”.
4. In **Settings**, click **Add a background** and choose the `.zip`, or the files together (Ctrl + click).
5. DragonPulse checks everything. If it finds a flaw (overlapping panels, an animation that is too heavy or can't be read, a missing frame…), your wallpaper still shows and an orange banner appears: click **Copy the fix request**, paste it into the same chat with the AI, copy its answer, then click **Paste the answer**. The theme is corrected at once, and the panels you moved stay where you put them. If the AI redraws the frame, simply add the new image with **Add a background**.

## With a single image, in 3 steps

1. **Create the image** with any generator (ChatGPT, Midjourney, Firefly, Leonardo…). A ready-made prompt is given below.
2. In **Settings**, click **Add a background** and choose the image.
3. **Place the gauges**: drag the circles on the preview, use the wheel to resize them. Then click **Save**.

## The settings window

| Area | What you do there |
|---|---|
| Large preview | Your screen in small: the background, its panels and the bar. Drag the circles to place the gauges, wheel to resize |
| Background, Bar | The two buttons at the top. Click the name to adjust, the switch to turn it on or off. Turn on one or both, then **Save**: the choice is kept for the next start |
| Screen 1, Screen 2… | Shown when several screens are plugged in: each one has its own theme, panels and bar |
| Arrange in full screen | Opens the editor on the whole screen |
| Animated taskbar | Shows how the bar is set; **Bar settings** opens its tab |
| See on the desktop | Minimises all windows |
| Your themes | Click to choose; hover, then use the **bin** to delete (it goes to the Windows Recycle Bin) |
| Effects and smoothness | Strength of the animations, frames per second when idle and under load |
| Gauges and values | Shows or hides the circles and their percentages |
| Dashboard | Turns the information panels on; **Choose and place panels** opens the editor |
| Stardock Fences outlines, PecoFence outlines | A glowing line around your icon groups. Two separate options, off by default: turning one on turns the other off, and each is greyed out if its program is missing |
| Pause on battery, Start with Windows | Power saving (shown only on a PC with a battery) and automatic start |
| Save | Applies everything, background and bar |
| Stop everything | Stops the background and the bar; Windows gets its taskbar back |

**Where are my themes?** In DragonPulse's own folder by default. The **Background folder** button lets you choose another one: your themes are copied there and the originals stay as a backup.

**And the language?** DragonPulse follows Windows: English, French or Spanish.

## The dashboard and the full-screen editor

The dashboard adds **information panels** on top of the wallpaper: clock, processor, graphics card, memory, temperatures, network, drives, system, and the wallpaper's own usage.

In the editor:
- the **panel on the right** lists them all, with a switch for each one;
- **Arrange the panels** lines them up on the left, on both sides or on the right. If you use Fences or PecoFence, the panels go **around your fences**, and always beside the bar;
- your fences appear in **white**, and in **red** when a panel covers the title of one of them;
- **drag** a panel to move it, **pull a corner** to resize it;
- **blue lines** appear when an edge or a centre lines up: the panel snaps to it;
- **Save** keeps the layout, **Cancel** (or Esc) goes back.

**The taskbar follows too.** The animated taskbar is part of DragonPulse: it takes the colours and the frame of your themes by itself, including the ones made with the AI kit. In the **Bar** tab, choose **Added** (alongside the Windows taskbar) or **Replaces**, then its side. If it covers info panels, **Clear the windows** moves them beside it. The switches choose what it shows, such as PC stats and the CPU and GPU temperatures. Keep the look on “Same as the background” so it changes along with your wallpaper, or choose one theme. The programs you pinned in Windows are there from the start: drop another one on the bar to add it, right-click to remove it.

**It changes as you watch.** The real bar follows every setting. Nothing is kept until you click **Save**: close the window and it goes back to how it was.

**One bar per screen.** In the **Bar** tab, choose **Screen 2**: **Same as screen 1**, **Off**, or its own settings. Shortcuts stay the same everywhere.

**Just one part.** Next to the preview, choose what the bar shows on that screen: **Everything**, **Programs**, or **Stats and clock**. For example everything on screen 1, and only the stats, small buttons and clock on screen 2.

**With fences on the desktop.** PecoFence fences move beside the bar by themselves. For Stardock Fences, the **Bar** tab tells you which fence is covered: save, then drag it up.

## The ideal image

| Point | Advice |
|---|---|
| Proportions | **16:10** (2560 × 1600) for a recent laptop, **16:9** (2560 × 1440 or 3840 × 2160) for a regular screen |
| Size | At least your screen size; DragonPulse reduces it by itself |
| File | JPEG, PNG or WebP |

DragonPulse only redraws **the parts that move**, so a well-designed image uses less:
- **a dark background**: quiet areas cost nothing;
- **touches of vivid light** (neon, glows, embers) over 10 to 30 % of the image;
- **three calm, dark spots** for the gauges, with some room above each;
- **a simple bottom area**, because the taskbar covers it.

Avoid white or very bright backgrounds, vivid gradients everywhere, and text inside the image.

## Ready-made prompt

```
dark desktop wallpaper, [YOUR SUBJECT], deep black and midnight blue background, lots of calm negative space,
small accents of vivid glowing [COLOR] light, neon glow, embers, three empty dark circular holographic dials
spread left, center and right at mid height with free space above each, simple dark bottom area,
no text, no logo, highly detailed illustration, 16:10
```

## Image rights

Only use images you are allowed to use. If you **sell** or **share** a theme, no licensed characters or brands (manga, films, games): create your own worlds.

## Going further

Each theme is a folder inside `fonds`:

- `fond.jpg`: the image;
- `fond.ini`: the title, the gauges, their colours, the dashboard panels; edit it with Notepad;
- `effets.hlsl`: the animated effects;
- `perso.ini`: your own settings, written by the settings window.
