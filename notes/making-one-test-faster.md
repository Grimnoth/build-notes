# I wanted tests to be 10× faster. I started with one.

I’ve been doing a lot more building lately, and one thing I keep running into is the wait between making a change and knowing whether it works. I wanted to see if I could make that feedback loop 10× faster. My first thought was to put more Macs on it.

I took a test run that had lasted about 51 minutes and used its timings to model how it might run across three idle Macs. Even with optimistic assumptions, it came out to about nine minutes. That would be a big improvement. It was also enough to change what I wanted to work on first. There was time inside the tests themselves that I could go after before building a more complicated way to run them.

One test took about 67 seconds. It checked that when we shut down a job, a child process started during shutdown gets cleaned up too. I wanted to keep that behavior under test. The change was to have the test signal when it was ready for shutdown, so the test could trigger it right then. We still started a real child process and checked that it was gone at the end. Across five runs, the median was about nine seconds.

That’s 58 seconds off one test. How much sooner I get feedback depends on whether that test was holding up the rest of the run. I still want to measure that.

I tend to start with the product question: what would make this feel better to use? In this case that was getting an answer sooner. What I’m learning as I do more of the building is to get more specific before I reach for a bigger solution. Where am I actually waiting? What do I still need to prove? Those two questions gave me a small change I could ship and a clearer idea of where to look next.
