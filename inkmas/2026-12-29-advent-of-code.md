# The last Advent of Code

I’m going to solve a bunch of [Advent of Code](https://adventofcode.com/2026) problems. For those who don’t know, Advent of Code used to be a cute tradition of solving some wholesome programming puzzles every year. It used to be fun and challenging: I remember spending hours if not days on some tough problems, and being proud of some of [my solutions](https://github.com/Recursing/Advent-of-Code/tree/main) (I still remember [this one](https://github.com/Recursing/Advent-of-Code-2020/blob/HEAD/python/day20.py) 6 years later), or amazed at those of some of my friends, coworkers, or reddit geniuses.

When starting this I thought it would be the last Advent of Code problem I’d do, as I thought by next year solving coding problems would be even further from what I want to train, if there’d even be a next year, but now I’m not so sure.

I remember when I wrote my first vaguely meaningful program, a Sudoku solver. I was 15 or so. It felt so powerful. It didn’t feel so much like a bicycle for the mind, as they say, it was more like getting a forklift. It could solve Sudokus in milliseconds that would take me so much effort and be so error-prone to do, and it would do it error-free. I remember spending hours trying to debug a mistaken `=` instead of a `==` in a backtracking check. I was so proud when it worked, even though there were millions of much better ones available.

AI progress has been absurdly fast in the past 2 years. I think hindsight downplays how absurd it’s been since Opus 4.5 came out in November 2025. That’s the clear moment when it became better than me at solving coding problems. Now I could just ask for a forklift, and the experience of working hard to shape one died forever.

I think most people don’t realize or don’t internalize how crazy it is that a few months later AI could just solve problems from the IMO,[^imo] an insanely hard mathematics competition which requires a ton of creativity and raw intelligence, and a few months later it solved research mathematics at the level of top mathematicians, and now solved 3 (THREE!) of the six unsolved Millennium Problems. Even among the most bullish, extremely-short-timelines people, _nobody_ predicted more than one Millennium Problem to be solved. They were all like, oh, _maybe_ one. _Nobody_ expected between a third and half of the most important open problems in mathematics to be solved.

<details>
<summary>Slopped table of the day: how many important open problems AI has solved in 2026</summary>

| List of problems | Open in Jan 2026 | Solved with AI by late Dec 2026 | % |
| --- | ---: | ---: | ---: |
| [10 most-studied open problems](https://defensesindepth.bio/mathocalypse-tracker/)[^tracker] | 10 | 7 | **70%** |
| [100 most-studied open problems](https://defensesindepth.bio/mathocalypse-tracker/)[^tracker] | 100 | 46 | **46%** |
| [300 most-studied open problems](https://defensesindepth.bio/quantifying-the-mathocalypse/)[^top300] | 300 | ~113 | **~38%** |
| [Hilbert’s problems](https://en.wikipedia.org/wiki/Hilbert%27s_problems) (1900), counted by parts[^hilbert] | 6 | 1–3 | **17–50%** |
| [Landau’s problems](https://en.wikipedia.org/wiki/Landau%27s_problems) on prime numbers (1912) | 4 | 0 | **0%** |
| [Erdős problems](https://www.erdosproblems.com/) with a prize of $500 or more[^erdos] | 31 | 12 | **39%** |
| [Smale’s problems](https://en.wikipedia.org/wiki/Smale%27s_problems) (1998)[^smale] | 15 | 4 | **27%** |
| [Simon’s problems](https://en.wikipedia.org/wiki/Simon_problems) in mathematical physics (2000)[^simon] | 11 | 5 | **45%** |
| [Millennium Prize Problems](https://en.wikipedia.org/wiki/Millennium_Prize_Problems) (2000)[^millennium] | 6 | 3 | **50%** |
| [Ben Green’s 100 open problems](https://people.maths.ox.ac.uk/greenbj/papers/open-problems.pdf) (2018)[^green] | 88 | 14 | **16%** |
| [FrontierMath: Open Problems](https://epoch.ai/frontiermath/open-problems), “breakthrough” and “major advance” tiers[^frontier] | 9 | 3 | **33%** |

</details>

And this whole thing feels so weird. Coding used to be something that I loved. I got to solve really hard problems and think very hard, and I really miss and mourn that. I’ve been missing that since at least January. And it’s never coming back. It’s never going to be economically useful.

![SMBC comic “Reactions”](image-2.webp)

_[smbc-comics.com/comic/reactions](https://www.smbc-comics.com/comic/reactions)_

I’m sure that mathematicians are feeling something similar, if not more intense, right now. Their work was never about economic usefulness, so maybe they’ll keep proving things by hand that a machine can prove better in a second. Maybe it’s similar to Advent of Code or coding a Sudoku solver. Those were never economically useful tasks, but it feels sad and pointless to do them now that a machine can do them so much better and faster than I can.

But maybe I can still find some enjoyment in getting some mental exercise, and that enjoyment can be stronger than the grief, so let’s solve day 3 of Advent of Code 2026 and see how it goes.

## Solving day 3

Here’s [day 3](https://adventofcode.com/2026/day/3):

So I have a grid of characters that can be either a `#` or a `.`, and for part 1 we need to find how many squares can be made with the `#`.

![Example maps from part 1, with the corners of squares highlighted](image-3.webp)

Basically, 4 `#` form a square if… how do I define it formally? They’re going to have some _x_ and _y_ coordinates, and all 4 coordinate pairs need to have just 2 _x_’s and just 2 _y_’s. I think that’s sufficient and necessary. But yeah, let’s start writing code. I’ll just whip up some Python like in the good old days, paste my input grid, and see how big the puzzle input is.

Okay, so the puzzle input is big, so I cannot just get all the possible groups of four. But I can easily check, for every `#`, whether it’s the top left corner of a square, and then I’ll just count the number of top left corners for the number of squares.

Let’s get my grid as a map from coordinates to characters, a trick I remember from the good old days. I might have found it on reddit in 2021. Finding the right data structures used to always be the trick to make everything easy.

<details>
<summary>Code: turning the input into a grid</summary>

```python
grid = {
    (row, col): char
    for row, row_str in enumerate(input_text.splitlines())
    for col, char in enumerate(row_str)
}
maxx, maxy = max(grid) # bottom right corner
```

</details>

I don’t even remember where the `=` or `#` is on this keyboard anymore.

I’m thinking about whether the idea above is efficient enough, because for every character it’s going to check all the ones on the same line, and then go down and check all the things vertically. Feels like it should be borderline. I mean, there are a million more efficient ways to do it, but for now let’s do it the slow way.

No, I now realize, I don’t need to go down indefinitely. I’m checking for squares, so that’s easy, I just need to check possible sides. I thought I was looking for rectangles or something.

<details>
<summary>Code: first attempt, true or false</summary>

```python
def is_top_left_of_square(row, col):
    if grid[(row, col)] != "#":
        return False
    ...
```

</details>

Oh, but one can be the top left of many squares, so this shouldn’t be a boolean.[^boolean] I need to return a number, not whether it’s true or false. So for the coordinates to check I add the side to the row, I add it to the column, or I add it to both, and check if they’re all `#`. And yeah, I was worried that a line of `#` would count, but that wouldn’t make sense. The question about that didn’t make sense at all, I was still thinking about rectangles.

<details>
<summary>Code: part 1, with a bug in it</summary>

```python
def top_left_of_squares(row, col):
    if grid[(row, col)] != "#":
        return 0
    squares = 0
    for side in range(1, min(maxx + 1 - row, maxy + 1 - col)):
        if (
            grid[(row + side, col + side)]
            == grid[(row, col + side)]
            == grid[(row, col + side)]
            == "#"
        ):
            squares += 1
    return squares
```

</details>

I now just changed “s” to “side” when cleaning up this post with Ctrl+D. I remember when a coworker showed me how to do this, and how to change all “words” with Ctrl+Shift+L. I remember learning vim before that. I haven’t done any of this for a year. I don’t think I ever will again. Even above, it would have been faster and better to ask Claude to clean up the variable names.

Btw, can you find the bug above? I asked Claude, and it found it immediately. Finding that bug or learning to write code without it in the first place is not an experience or a skill I particularly care about or miss. Maybe this can actually be fun, I still get to think of how to solve it, and Claude does the boring and annoying debugging for typos. Maybe Claude can be my bicycle for this nice walk instead of my teleporter after all, wouldn’t it be nice?

## Part 2

For part 2 they allow rotated squares.

![Example maps from part 2, with rotated squares](image-4.webp)

I think it still makes sense to start with the top left thing, but then we don’t clearly have a top left one, e.g. think of a diamond. So I guess we start with the topmost one. Is there always going to be a top one? In the only case where there are two topmost ones (there cannot be three, of course), we can do the normal square thing above.

So we check every other `#` that’s to the bottom or to the right, we rotate the distance vector 90 degrees and check if there’s another `#` there, and then we rotate 90 degrees again and check, and if so we are happy and count the square.

Rotating 90 degrees is annoying, so we’ll just find the delta coordinates, the ones we called `side` previously. First we just added `side` and 0, and combinations of that. Now it’s going to be delta x (`dx`) and delta y (`dy`). Then we swap them or something, and then we add both the swapped version and the normal version for the last point.

If one of x or y is 0, I’m just going horizontally or vertically. So I can just consider it as a normal thing, and only reject when both are 0, because then the square becomes a point and it doesn’t count. This is what’s going through my mind right now.

<details>
<summary>Code: trying every dx and dy</summary>

```python
for dx in range(0, maxx + 1 - col):
    for dy in range(0, maxy + 1 - row):
        if dx == dy == 0:
            continue
```

</details>

Let’s see, if from the first square I go right by 2 and down by 1, then for the other side I would want to go left by 1 and down by 2.

![Go right 2 and down 1 to the second corner, then turn that 90 degrees into down 2 and left 1 for the third](rotated-side.webp)

So the dx becomes the new dy, and the new dx is negative dy. So I have 2 points, and now I need to add both to get the diagonal thing (sum of both distances). And if all of those are equal to `#`, then we have a square.

![Follow one side, then the other: right 2, down 1, down 2, left 1. In total that’s right 1 and down 3 to the last corner](sum-of-sides.webp)

<details>
<summary>Code: checking the other three corners</summary>

```python
if (
    grid[(row + dy, col + dx)]
    == grid.get((row + dx, col - dy))
    == grid.get((row + dx + dy, col - dy + dx))
    == "#"
):
    squares += 1
```

</details>

And then I can just ask Claude if it’s correct or if there are bugs.

Yeah, and now it found a non-trivial bug, and that’s interesting. It would have taken me a bunch of time to find it. And I’m like, would that have been fun? Is finding that non-trivial bug what I would have enjoyed, as it would have required some thinking? Or is it not?

<details>
<summary>Code: the fix, as upright squares were counted twice</summary>

```python
for dx in range(1, maxx + 1 - col):  # not 0, or upright squares count twice
    for dy in range(maxy + 1 - row):
```

</details>

I was getting excited that maybe I can use Claude in an enjoyable way after all. Like, I can ask it to lint and format and fix the input parsing and make me visualizations and whatnot, while I only focus on finding the ideas or whatever I like, and then Claude will do the boring twiddling with details that make the idea work. All the annoying “there should be a minus here, not a plus”, or the off-by-one errors, or a missed character, or typing dy instead of dx or whatever. All that faff. Maybe I could just think of the idea, which is fun.

But now I realize that maybe hunting for this bug would have been a useful exercise, to have more rigorous thinking, think of corner cases, and find a better structure for things in the first place. I don’t know if I want to defer this. Has the bicycle become a teleporter? I’d say an e-bike at the very least?

In any case I think this was a somewhat useful, interesting exercise. I think I got some value out of it. I’m still grieving my old job. I loved coding so much. I loved writing Python more than half of my friends. I’m going to miss it.

Maybe I can keep the fun via these games, the problem solving, and just remove the annoyances, using it as a bicycle. And maybe with AI I can figure out a way to make it even more interesting: it can configure the exact difficulty level I most enjoy today and push me to solve things myself.

I guess even if I can’t, it’s worth it to at least try.

Has AI been more of a bicycle or a teleporter for you? You can [leave a comment here](https://github.com/Recursing/notes/issues/6) or let me know on Slack!

[^imo]: The [International Mathematical Olympiad](https://www.imo-official.org/), the hardest and most prestigious maths competition for high school students: six problems over two days. AI systems first reached a [gold-medal score](https://deepmind.google/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/) in July 2025, solving five out of six, and several [reported perfect scores](https://thesun.my/business/ai-aces-top-maths-contest-with-perfect-score/) in July 2026.

[^boolean]: A value that can only be true or false.

[^tracker]: Damon Binder’s tracker, last checked on December 26. It ranks problems by how many papers from 1996 to 2025 mention them. It lists 47 as solved, one of them by a human without AI. In this whole table, “solved” means that there’s a public proof or disproof and I found no credible dispute. Many are checked by computer in Lean, but most haven’t been peer reviewed or digested by human experts yet.

[^top300]: Slopped count: the 95 that Binder counted up to December 2, minus 7 solved by humans without AI, plus 14 that his tracker has added since, plus 11 lower in the ranking that Claude agents found and tried to refute. Several fell together, for example as consequences of the abc conjecture.

[^hilbert]: Out of 23, counting only the ones that were clearly stated and still open (8, 12, and 16), split into their parts. Solved: the Riemann hypothesis, from [problem 8](https://en.wikipedia.org/wiki/Hilbert%27s_eighth_problem). Arguably solved: extending the results on primes to other number systems (also problem 8), as OpenAI has a proof of the Riemann hypothesis for those too, and limit cycles (problem 16), where OpenAI proved there’s a bound but not what it is. Still open: Goldbach and twin primes (problem 8), problem 12, and the curves half of problem 16. No problem is solved in full, so counting whole problems would give 0 out of 3.

[^erdos]: Prizes in US dollars, including the $5,000 one on arithmetic progressions. The [community database](https://github.com/teorth/erdosproblems) still lists some of these as open, because no human has digested the proofs yet.

[^simon]: Barry Simon’s list of 15. Mostly preprints that haven’t been peer reviewed.

[^green]: Another three were solved by humans without AI, or without saying whether they used AI.

[^millennium]: Navier–Stokes, the Riemann hypothesis, and Birch and Swinnerton-Dyer. Officially still zero out of six, as the Clay Institute waits at least two years after publication. The seventh, the Poincaré conjecture, was solved by Perelman in the 2000s.

[^smale]: Out of 18, counting the 15 that weren’t fully resolved before 2026. The four are the Riemann hypothesis, strongly polynomial linear programming, Navier–Stokes, and the Jacobian conjecture (still open in two dimensions).

[^frontier]: Problems were added to this list during 2026, so not all of them were on it in January. Includes problems solved by humans working with AI.
