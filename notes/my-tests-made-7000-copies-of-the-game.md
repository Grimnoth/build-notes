# My tests made 7,000 copies of the game

At 9:44 on New Year’s morning, my laptop had 241 GB free. By 11:30 it had 46. I’d already spent enough time chasing disk space that I had a page called *Where the space goes*. Apparently I needed another row.

The culprit was a test helper. Each test file made a fresh copy of the game, about 44 MB. There were about 30 test files, so one pass left behind roughly 1.3 GB. The agents were running the tests in a loop. At one point they were making about 50 copies a minute. By the time we found them, there were nearly 7,000.

I’ve been through enough versions of this that the first few guesses all sounded reasonable.

- **Swap.** On one Mac, the macOS process that watches for file changes ballooned, and the system spilled about 65 GB of memory onto the disk. We recovered 69 GB of free space after restarting that one process between builds.
- **Search indexing.** The Mac mini’s Spotlight index had tens of millions of little files. The index alone accounted for roughly 250 GB. We found the space. We still couldn’t prove what set off the growth.
- **Video frames.** I give my agents visual feedback on the game, so they record it at different screen sizes. One session left about 110,000 PNG frames behind. I needed the clips and a few stills. The raw frames were still there after I had them.
- **Extra copies of the code and art.** I like giving agents separate checkouts so they don’t step on each other. Seven checkouts had their own copies of the same game art. Sharing those copies again got back about 50 GB without deleting anybody’s work.

This time Claude chased two plausible suspects before it counted the temporary folders. The disk monitor had already written five warnings into a log file. I still found out by watching the free-space number go down.

The test helper now cleans up its copies, even when a test fails. We also added a way to count fast-growing temp folders and get a warning to my phone. I still want to see the warning catch the *next* thing, because it’s apparently always something.

It’s been one fricking journey. I’m sure I’ll get another row out of it.
