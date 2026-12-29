_Disclaimer: this is a lazypost, please skip this and read another random one instead_

# The last Advent of Code

I’m going to solve a bunch of [Advent of Code](https://adventofcode.com/2026) problems. When starting this I thought these would be the last Advent of Code problems I’ll probably ever get to solve, or that it will ever make sense to solve, as I don’t think solving coding problems will be seen as a decent way to train my thinking next year, if there’ll be a next year.

I remember when I wrote my first meaningful program, solving a Sudoku, in 2011 or so. It felt so powerful. It didn’t feel so much like a bicycle for the mind, as they say, as like a forklift. It could solve Sudokus in milliseconds, and it would take so much effort and be so error-prone to do it by hand. I remember spending 1 hour because I used a single equal instead of a double equal in a line. It took me so long to debug, and I was so proud when it got done.

The progress in AI has been absurd in the past 2 years. I think people downplay with hindsight how absurd it’s been since Opus 4.5 came out. That’s the clear moment when it started being better than me at solving coding problems. And coding problems are somewhat general: there’s a lot of thinking involved, and it’s not just pre-training things.

But that was 2025. Now it doesn’t just solve problems from the IMO, an insanely hard mathematics competition which requires extreme intelligence, but it solves research mathematics, and then claims to have solved some of the Millennium Problems. Even among the most bullish people, who have extremely short timelines, none of them expected more than one Millennium Problem to be solved. They were all like, oh, maybe one. Maybe it’s going to be Navier–Stokes or Riemann. But nobody guessed both, and the third one. And massive progress on like half of the most important open problems in mathematics.

And it’s weird, because coding used to be something that I liked. I got to solve very hard problems and think hard, and I miss that. I’ve been missing that since at least January. And it’s never coming back. It’s never going to be economically useful.

But I still get to do it, at least for now. There’s still some enjoyment in getting some exercise, and getting to think about how to solve these problems.

So let’s solve day 3 of Advent of Code 2026.

## Solving day 3

So I have a grid of characters that can be either a hashtag or a dot, and I need to find how many squares can be made with the hashtags.

Basically, 4 hashtags form a square if… how do I define it formally? They’re going to have some x and y coordinates, and all 4 coordinate pairs need to have just 2 x’s and just 2 y’s. I think that’s sufficient and necessary. I don’t know if 4 aligned would count as a square. But yeah, let’s start writing code. I’ll just bring up some Python, paste the thing, and see how big the puzzle input is.

Okay, so the puzzle input is big, so I cannot just get all the possible groups of four. But I can easily check, for every hashtag, whether it’s the top left corner of a square, and then I’ll just count the number of top left corners.

```python
grid = {
    (row, col): char
    for row, rows in enumerate(s.splitlines())
    for col, char in enumerate(rows)
}
maxx, maxy = max(grid)
```

I don’t even remember where the equal is on this keyboard.

I’m thinking about whether it’s efficient enough, because for every character it’s going to check all the ones on the same line, and then go down and check all the things vertically. Feels like it should be borderline. I mean, there are a million more efficient ways to do it, but for now let’s do it the slow way.

No, I don’t need to go down indefinitely. I’m checking for perfect squares, so that’s easy, I just need to check the sides. I thought I was looking for rectangles or something.

```python
def is_top_left_of_square(row, col):
    if grid[(row, col)] != "#":
        return False
    return
```

Oh, but one can be the top left of many squares, so this shouldn’t be a boolean. I need to return a number, not whether it’s true or false. So I only add to the row, I only add to the column, or I add to both, and check if they’re all busy. And yeah, then a line wouldn’t make sense. The question about that didn’t make sense at all.

```python
def top_left_of_squares(row, col):
    if grid[(row, col)] != "#":
        return 0
    squares = 0
    for s in range(1, min(maxx + 1 - row, maxy + 1 - col)):
        if (
            grid[(row + s, col + s)]
            == grid[(row, col + s)]
            == grid[(row, col + s)]
            == "#"
        ):
            squares += 1
    return squares
```

Can you find the bug?

## Part 2

Okay, now they allow rotated squares. I think it still makes sense to start with the top left thing, but then we don’t clearly have a top left one, because think of a diamond. So I guess we start with the topmost one. Is there always going to be a top one? In the only case where there are two topmost ones (there cannot be three, of course), we do the normal square thing.

So we check every other hashtag that’s to the bottom or to the right, we rotate it 90 degrees and check if there’s one there, and then we rotate 90 degrees again, and then we are happy.

Rotating 90 degrees is annoying, so we’ll just find the delta coordinates, the ones we called `s` previously. First we just added `s` and 0, and combinations of that. Now it’s going to be delta x and delta y. Then we swap them, and then we add both the swapped version and the normal version.

If one of x and y is 0, I’m just going horizontally or vertically. So I can just consider it as a normal thing, and only reject when both are 0, because then it becomes a point and it’s not interesting. And yeah, this is what’s going through my mind right now.

```python
for dx in range(0, maxx + 1 - col):
    for dy in range(0, maxy + 1 - row):
        if dx == dy == 0:
            continue
```

Let’s see, if from the first square I go right of 2 and down of 1, then for the other side I would want to go left of 1 and down of 2. So the dx becomes the new dy, and the new dx is negative dy. So I have 2 points, and now I need to add both to get the diagonal thing. And if all of those are equal to the hashtag, then we have a square.

```python
if (
    grid[(row + dy, col + dx)]
    == grid.get((row + dx, col - dy))
    == grid.get((row + dx + dy, col - dy + dx))
    == "#"
):
    squares += 1
```

And then I can just ask you if it’s correct.

Yeah, and then it found a non-trivial bug, and that’s interesting. It would have taken me a bunch of time to find it. And I’m like, is this fun? Is finding that non-trivial bug what I would have enjoyed? Or is it not?

```python
for dx in range(1, maxx + 1 - col):  # not 0, or upright squares count twice
    for dy in range(maxy + 1 - row):
```

I was thinking maybe I can use Claude in an enjoyable way. Like, I can ask it to lint and format and fix the input and whatnot, and only focus on finding the idea, and then it will twiddle with things to make the idea work. All the annoying “there should be a plus, there should be a minus”, or the off-by-one errors, or a missed character or whatever. All that faff. Maybe I can just think of the idea.

But now I realize that maybe hunting for the bug was a useful exercise, to have more rigorous thinking, think of corner cases, and find a better structure for things. I don’t know if I want to defer checking if things are correct.

I think this was a somewhat useful, interesting exercise. I think I got some value out of it. I still think it’s sad, extremely sad, and I’m going to miss the time when machines weren’t able to do this and I could enjoy the effort of finding the solution. Now it’s trivialized by the fact that I can tell my computer to solve this, and it’s going to solve it in a way that’s way better than anything I could have come up with.

But maybe I can keep the fun and the exercise, the puzzle and the problem solving, and just remove the annoyance. And maybe with AI I can figure out a way to make it even more interesting.

And I guess even if I can’t, it’s worth it to at least try.
