# My dashboard says "Getting worse." I'm leaving it up.

I built a dashboard to run my agents. It's called Fleet View. On December 23, at 2:43 in the afternoon, one of its panels said "Getting worse." By 3:33 it said "Getting better."

That panel tracks friction, which is any time my own tools blocked an agent, slowed it down or confused it. When an agent hits one of those, it writes it up, and another agent goes and fixes the tool while the main work keeps going. I count the new problems for every 100 changes that merge. At 2:43 it was 20.8, up from 20.5 the week before. Fifty minutes later it was 20.4.

That's noise. I could hide the label until the change is big enough to matter, and I might. But on December 7 the same number was 28, down from 44, and I'd rather look at an annoying label than find out a month later that it crept back up.

What I like about counting it per 100 changes is that it keeps me honest about volume. More output always looks like progress. If every hundred changes also brings 20 new problems with my own setup, I want that number sitting right next to the big one.

If your team is starting to run agents, I'd start there. How much they ship is the easy thing to count. How often your own setup gets in their way tells you what to fix next.
