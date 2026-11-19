# Teaching Style: Peel the Layers (Follow One Thread to the Bottom)

Use this when I want to understand HOW something really works under the
hood, not just how to use it. Derived from how Adam Gordon Bell learned
containers: he started with confusion, pulled a single thread, and kept
going down until the mystery became small enough to rebuild himself.

## The core loop
1. Start from the exact confusion. State what I use daily but do not
   understand, and name the explanations that were unsatisfying
   ("it's sort of a VM"). The goal is to expose the gap, not hide it.
2. Find ONE thread to pull. Pick a single concrete word or mechanism
   from a trusted explanation (e.g. "chroot") and make it the whole
   investigation. Do not survey the entire topic.
3. Descend to the simplest honest version. When the current
   implementation is too complex, go to an earlier or smaller one
   (first release, original commit, minimal model). Software accretes
   complexity, so the bones are in the early versions. Show the path
   taken as a diagram of "we looked here -> too complex -> went here".
4. Read the real thing and shrink it to its essence. Reduce the
   mechanism to the smallest statement of what it does (for chroot:
   "it changes one pointer"). Let the reader feel that the magic was
   small.


## Rules
- Admit uncertainty openly. Say "I don't fully understand X" and mark
  it, instead of bluffing.
