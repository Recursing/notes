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

Okay, so back to the thing. If the line at the index is not a question mark, and it’s different from the prefix at the index modulo the length of the prefix, then the prefix just needs to have the line at the index added there. I’m going to assume that all the previous characters match. That’s an invariant we want to keep for this function, and we can add it as a comment.

So if the instruction at the index, taking into account the cycleness of the prefix, doesn’t match the line at the index, we just extend the instruction to match. That makes sense to me, at least. Then we return the cost of the same line with the new prefix, with the index going forward and the same alphabet. And if the prefix matches the whole line, we return the length of the prefix.

So we covered one case. Of course, we didn’t cover the question mark yet, and we didn’t cover the case where the index matches the character. But, you know, we’re making progress. One case at a time. Only 2 cases left, and then we should be done.

<details>
<summary>Code: one case down</summary>

```python
def cost(line: str, prefix: str, index: int, alphabet: str) -> int:
    if len(alphabet) <= 1:
        assert matches(alphabet or "x", line)
        return 1
    if prefix and matches(prefix, line):
        return len(prefix)

    # Invariant: the prefix matches all the characters of the line before index
    if line[index] != "?" and (
        not prefix or prefix[index % len(prefix)] != line[index]
    ):
        return cost(line, prefix + line[index], index + 1, alphabet)

    # TODO: line[index] is "?"
    # TODO: the prefix already matches line[index]
    return len(prefix)
```

</details>

Let’s add the second case. If the line at the index is not a question mark, and we do have a prefix, and it does match, then we can just return the cost of the line with the same prefix. It doesn’t need anything added to it. We can increase the index and keep the same alphabet.

<details>
<summary>Code: two cases down</summary>

```python
def cost(line: str, prefix: str, index: int, alphabet: str) -> int:
    if len(alphabet) <= 1:
        assert matches(alphabet or "x", line)
        return 1
    if prefix and matches(prefix, line):
        return len(prefix)

    # Invariant: the prefix matches all the characters of the line before index
    if line[index] != "?" and (
        not prefix or prefix[index % len(prefix)] != line[index]
    ):
        return cost(line, prefix + line[index], index + 1, alphabet)

    if line[index] != "?" and prefix and prefix[index % len(prefix)] == line[index]:
        return cost(line, prefix, index + 1, alphabet)

    # TODO: line[index] is "?"
    return len(prefix)
```

</details>

Okay, let’s do the final case now, and I’ll check the logic again after we test it on the demo data. What do we do when the character at the index is a `?`? I think the cases we have are small enough that we can just return the minimum cost of all the options that we can fill in for the `?`. I’m not sure though, because if something has a lot of question marks, then it should be really easy. But let’s try, and if it’s too slow, we will optimize it.

So let’s first try the stupid thing, which is to return the minimum of the cost with the prefix plus `c`, where `c` is any character in the alphabet or the empty string. So we try all the possible things for the question mark.

<details>
<summary>Code: all three cases</summary>

```python
def cost(line: str, prefix: str, index: int, alphabet: str) -> int:
    if len(alphabet) <= 1:
        assert matches(alphabet or "x", line)
        return 1
    if prefix and matches(prefix, line):
        return len(prefix)

    # Invariant: the prefix matches all the characters of the line before index
    if line[index] != "?" and (
        not prefix or prefix[index % len(prefix)] != line[index]
    ):
        return cost(line, prefix + line[index], index + 1, alphabet)

    if line[index] != "?" and prefix and prefix[index % len(prefix)] == line[index]:
        return cost(line, prefix, index + 1, alphabet)

    if line[index] == "?":
        return min(cost(line, prefix + c, index + 1, alphabet) for c in ["", *alphabet])
```

</details>

But now I think there might be an issue, if the prefix is empty and the line starts with a question mark. It feels weird that we do the empty string. So maybe we only consider the empty string if the prefix is not empty, and otherwise we do the minimum for all characters. I think that makes the most sense for now. Also, we probably want to turn the `if`s into `elif`s, and add an `else` at the end that raises an error.

<details>
<summary>Code: no more empty prefixes</summary>

```python
def cost(line: str, prefix: str, index: int, alphabet: str) -> int:
    if len(alphabet) <= 1:
        assert matches(alphabet or "x", line)
        return 1
    elif prefix and matches(prefix, line):
        return len(prefix)

    # Invariant: the prefix matches all the characters of the line before index
    elif line[index] != "?" and (
        not prefix or prefix[index % len(prefix)] != line[index]
    ):
        return cost(line, prefix + line[index], index + 1, alphabet)

    elif line[index] != "?" and prefix and prefix[index % len(prefix)] == line[index]:
        return cost(line, prefix, index + 1, alphabet)

    elif line[index] == "?":
        options = ["", *alphabet] if prefix else alphabet
        return min(cost(line, prefix + c, index + 1, alphabet) for c in options)

    else:
        assert False, "All the cases should be covered above"
```

</details>

It’s not clear to me if we should try all the alphabet for the question mark, or just the letters left. That might cut the search space a lot. But for now, let’s ignore everything and run it on the demo data. We’re probably going to get an error, but it’s fine.

And we did get an error. I think there’s something completely wrong here. For example, take `RRG`. The first R fits, and the second R fits as well, so you get a prefix of length 1. But then this code will build a prefix of `RG`, which obviously does not work.

Okay, I think this is kind of failing. I’m finding it harder to solve it with Claude than I would to solve it without Claude, I think. I think I was used to just doing trial and error. And I think this whole solution is not going in a great direction, but whatever, we can fix it. Let’s try doing it anyway.

When the prefix matches, I think we need to check two cases. First, we try adding the character again, even if it already matches. So for `RRG`, in the second step, we still add an R, even though we wouldn’t need to. Or we try the other case. Going forward, one of the two cases should complain and stop, and the other case should be happy. So you would have a case where you end up with a prefix of `R`, and the next thing is a G, and then you will be like, okay, this is impossible, let’s return some invalid value, like plus infinity or whatever. And then you would have the other case, where you have the prefix `RR`.

So I added the dead end check, but I wasn’t fully convinced. Claude found that I was off by one, and that I was still growing the prefix after it had already started repeating. That’s a good point. So if the invariant doesn’t hold, meaning the prefix doesn’t match the line before the index, then we treat it as a dead end too.

And for the empty prefix, we can have a special branch at the top, so we don’t need to check for it all the time. If the prefix is empty, we assert that the index is 0. If the first character of the line is a question mark, we return the minimum over all the characters in the alphabet, and otherwise we just use the first character. Then we’re allowed to simplify a bunch of stuff.

<details>
<summary>Code: working on the demo data</summary>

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


def part1(lines: list[str]) -> int:
    return sum(cost(line, "", 0, "".join(set(line) - {"?"})) for line in lines)
```

</details>

And part 1 was correct!

## Part 2

For part 2, we need to ignore the new lines and join all the lines, as if they were a single line. So we need to optimize. Maybe we can go depth first instead of breadth first, or something like that. No, that doesn’t make any sense. Oh, maybe it does. But I’m curious if our code is fast enough for the example, which should return 16.

It’s not: I stopped it after 25 seconds.

So I asked Claude to visualize the problem for me, to help me figure out the structure without giving me any hints at all. You can type an instruction, and see where it clashes with the barcode:

![An interactive tool drawn by Claude: a barcode with known and unknown colors, the instruction “rro” repeated underneath it, and a red cross wherever the two clash. 16 of 23 known colors clash](barcode-visualization.webp)

This visualization is actually super helpful. It really makes these problems much easier to solve.
