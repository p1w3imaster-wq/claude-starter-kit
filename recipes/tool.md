# Recipe: a small tool or script

Use this when the goal is something that does a job: turns one file into another, renames photos,
tracks expenses, reminds, calculates, fetches.

**Shape:** the smallest thing that works, in one language the computer already has (often Python).
One main file, a short README.md that says how to run it in two or three lines, and a `samples/` folder
with a small made-up input. No accounts, no servers, no paid services unless the goal needs them.

**How to check:** run it on the sample input and look at the output; add a few small automatic tests for
the parts that are easy to get wrong, and run them. Try one bad input (an empty file, a typo) and make sure
the message it gives is clear.

**Good "Done means" items:** "running `<command>` on the sample gives `<result>`"; "the tests pass";
"the README says how to run it, and a person who never saw it can follow it".

**First TODO items:** a made-up sample input; the simplest version that handles it; a test; the README.

**Privacy:** keep the owner's real data out of the project. Use made-up samples; the owner runs the tool
on their real files themselves.
