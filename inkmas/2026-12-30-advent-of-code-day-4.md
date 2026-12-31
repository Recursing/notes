# Advent of Code, day 4

This is a lazy post, and I’m just going to solve [day 4](https://adventofcode.com/2026/day/4) as we did [day 3 yesterday](2026-12-29-advent-of-code.md). It’s 11:30, and I need to finish and publish by midnight, so maybe read another post instead.

When choosing the topic for this post, I wanted to check that day 4 would be quick enough that I’d be able to post by midnigh, thankfully I can ask the Claude Chrome extension to figure out how long it took friends of mine to solve it.

![Claude’s answer to “How long did it take other people here to solve day 4?”: all five people took under 5 minutes from part 1 to part 2, but nobody’s actual solving time is visible](day-4-times.webp)

Spoiler: turns out I was wrong!

## Part 1

Okay, so I’m reading through the text, and I have a bunch of lines. Every line is a barcode, and barcodes are ordered lists of 6 colors: ROYGBV. They removed indigo. That’s great, it’s never really been a color.

Some lines have missing things, which are labeled as question marks, and can be any color at all. And there seems to be some compression involved: if you send some instructions, which are sequences of colors, they get repeated indefinitely. We just need to figure out how long the shortest instruction is for each line.

So I’m building the instruction one character at a time and then seeing if it’s fine, and otherwise I keep adding things to it. I don’t know how much I want to just give Claude the idea and then have it do all the work for me.

And we got an error. I think there’s something completely wrong here. For example, take `RRG`. The first R fits, and the second R fits as well, so you get an instruction of length 1. But then this code will build `RG`, which obviously does not work.

Okay, I think this is kind of failing. I’m finding it harder to solve it with Claude than I would to solve it without Claude, I think. I think I was used to just doing trial and error. And this whole solution is not going in a great direction, but whatever, we can fix it.

When the color matches, I think we need to check two cases. First, we try adding it again, even though we wouldn’t need to. Or we don’t. Going forward, one of the two cases should complain and stop, and the other case should be happy.

<details>
<summary>Code: part 1</summary>

```python
def matches(instructions, line) -> bool:
    for i, c in enumerate(line):
        if c != "?" and instructions[i % len(instructions)] != c:
            return False
    return True


def dead_end(instructions, line, index) -> bool:
    return (
        len(instructions) < index
        and line[index] != instructions[index % len(instructions)]
    )


def cost(line: str, prefix: str, index: int, alphabet: str) -> int:
    if len(alphabet) <= 1:
        assert matches(alphabet or "x", line)
        return 1
    elif not prefix:
        assert index == 0
        options = alphabet if line[0] == "?" else line[0]
        return min(cost(line, c, 1, alphabet) for c in options)
    elif matches(prefix, line):
        return len(prefix)
    elif dead_end(prefix, line, index) or not matches(prefix, line[:index]):
        return len(line)

    # Invariant: the prefix matches all the characters of the line before index
    elif line[index] != "?" and prefix[index % len(prefix)] != line[index]:
        return cost(line, prefix + line[index], index + 1, alphabet)

    elif line[index] != "?" and prefix[index % len(prefix)] == line[index]:
        return min(
            cost(line, prefix + c, index + 1, alphabet) for c in ("", line[index])
        )

    elif line[index] == "?":
        return min(cost(line, prefix + c, index + 1, alphabet) for c in ["", *alphabet])

    else:
        assert False, "All the cases should be covered above"


def part1(lines: Sequence[str]) -> int:
    return sum(cost(line, "", 0, "".join(set(line) - {"?"})) for line in lines)
```

</details>

And part 1 was correct!

## Part 2

For part 2, we need to join all the lines, as if they were a single line. So we need to optimize: my code didn’t finish the example in 25 seconds. Maybe we can go depth first instead of breadth first, or something like that. No, that doesn’t make any sense. Oh, maybe it does.

So I asked Claude to visualize the problem for me, to help me figure out the structure without giving me any hints at all:

![An interactive tool drawn by Claude: a barcode with known and unknown colors, the instruction “rro” repeated underneath it, and a red cross wherever the two clash. 16 of 23 known colors clash](barcode-visualization.webp)

This is actually super helpful. For each potential length, each character of the instruction will need to match a bunch of things in the line. So I just need to check that they’re all the same.

<details>
<summary>Code: part 2</summary>

```python
def colors_at(line: str, i: int, pattern_length: int) -> set[str]:
    return set(line[i::pattern_length]) - {"?"}


def part2(line: str) -> int:
    if len(set(line) - {"?"}) == 1:
        return 1

    # forced symbols
    instr = line[: line.index("?")]
    potential_lengths = []
    for pattern_length in range(len(instr), len(line)):
        # The forced symbols must match the line every time the pattern repeats
        if any(colors_at(line, i, pattern_length) != {c} for i, c in enumerate(instr)):
            continue
        # All the letters in the line that land on position i of the pattern
        # must be the same
        if any(
            len(colors_at(line, i, pattern_length)) > 1 for i in range(pattern_length)
        ):
            continue
        potential_lengths.append(pattern_length)
    return min(potential_lengths)
```

</details>

This is what it looks like on the demo data:

![Animation drawn by Claude: the 70 colors of the example are cut into rows of 3, then 4, then 5, and so on. Columns with more than one color are marked in red, until at length 16 every column agrees and the rows squash into the instruction](day-4-demo.webp)

And on the real input, with 20,000 colors:

![Animation drawn by Claude: as the pattern length grows from 1 to 1,590, the number of columns that clash climbs to about 1,500, while the colors look like noise. At 1,591 it drops to zero, and the colors line up into stripes, like a barcode](day-4-real-input.webp)

And that was it. I think what I learned from this is that there is a ton of value in having Claude build visualizations for things. Once I had the visualization, the solution was obvious.
