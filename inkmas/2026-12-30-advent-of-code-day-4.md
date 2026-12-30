# Advent of Code, day 4

This is a lazy post, and I’m just going to solve [day 4](https://adventofcode.com/2026/day/4) as we did [day 3 yesterday](2026-12-29-advent-of-code.md). It’s 11:30, and I need to finish and publish by midnight.

When I was choosing the topic for this post, I wanted to check that day 4 would be quick enough that I’d be able to post by midnight:

![Claude’s answer to “How long did it take other people here to solve day 4?”: all five people took under 5 minutes from part 1 to part 2, but nobody’s actual solving time is visible](day-4-times.webp)

## Part 1

Okay, so I’m reading through the text, and I have a bunch of lines. Every line is a barcode, and barcodes are ordered lists of 6 colors: ROYGBV. They removed indigo. That’s great. Wait, didn’t I already solve this one? It seems familiar. Oh yeah, I had the same colors on day 2. Nice that they removed indigo, it’s never really been a color.

Some lines have missing things, which are labeled as question marks. And there seems to be some compression involved: I probably need to make instructions to create these lines. If you send some instructions, which are sequences of colors, they get repeated indefinitely. So if a string repeats itself many times, you can just use the substring once. And it doesn’t even need to be an exact thing.

Okay, so I’ll make a function to return the minimum. The question marks can be any color at all. Okay, that is interesting. Let’s look at how long the lines are. We have lots of lines, but each line is very short, which is great. We just need to solve each line and figure out how long the minimum solution is.

I can definitely write a solution if there’s only one character and question marks: the length will be 1. And then the `part1` function is just going to return the sum of the lengths for all the lines.

But now I’m thinking, maybe I’ll turn the solve function into a cost function that estimates the cost left, given a line and a proposed start prefix, and maybe the position that I’m at now. I don’t know how much I want to just give Claude the idea and then have it do all the work for me. I think the tricky part is going to be this. And maybe I can pass in an alphabet as well, which is the list of characters in the line.

<details>
<summary>Code</summary>

```python
def cost(line: str, prefix: str, index: int, alphabet: str) -> int:
    return 0


def part1(lines: list[str]) -> int:
    return sum(cost(line, "", 0, "".join(set(line))) for line in lines)
```

</details>

The reason I’m setting it up this way is that maybe I can do something where I estimate the cost of what’s left: make a choice, and minimize the cost based on all the choices I have left. Some kind of dynamic programming thing. Does that make sense?

So I’m building the instruction one character at a time and then seeing if it’s fine. If it is, I return the cost with the prefix that I have, and otherwise I keep adding things to the prefix. I think that’s fine as a solution that I can finish quickly. I don’t care about anything else besides finishing this problem quickly.

<details>
<summary>Code: as of now</summary>

```python
def cost(line: str, prefix: str, index: int, alphabet: str) -> int:
    if line[index] != "?" and ...:
        prefix += ""
    # TODO
    return len(prefix)


def part1(lines: list[str]) -> int:
    return sum(cost(line, "", 0, "".join(set(line))) for line in lines)
```

</details>

Okay, I just typed a function to match a line to an instruction, and see if the instruction fulfills the line. I asked Claude if it’s correct, and it is.

<details>
<summary>Code: does an instruction match a line?</summary>

```python
def matches(instructions, line) -> bool:
    for i, c in enumerate(line):
        if c != "?" and instructions[i % len(instructions)] != c:
            return False
    return True
```

</details>

<details>
<summary>Code: what I have now</summary>

```python
def cost(line: str, prefix: str, index: int, alphabet: str) -> int:
    if len(alphabet) <= 1:
        assert matches(alphabet or "x", line)
        return 1

    if prefix and matches(prefix, line):
        return len(prefix)

    if line[index] != "?" and ...:
        prefix += ""
    # TODO
    return len(prefix)


def part1(lines: list[str]) -> int:
    return sum(cost(line, "", 0, "".join(set(line) - {"?"})) for line in lines)
```

</details>

Claude simplified the `assert` for me, and it seems way better. This is a great example of places where I think Claude can help without solving the thing for me.
