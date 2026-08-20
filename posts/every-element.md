---
title: Every element a theme has to style
date: 2026-08-18
excerpt: A reference post containing each piece of Markdown, so you can check a theme against real output.
tags: [reference, testing]
---

Keep this post while you build the theme. It contains every element the renderer can
produce, so nothing goes unstyled by accident. Delete it before launch.

## Heading level two

Body text with **bold**, *italic*, `inline code` and a [link](https://ranty.dev).

### Heading level three

Another paragraph, long enough to wrap onto a second line so line-height and measure can
be judged rather than guessed.

> A blockquote. Worth styling deliberately — it is the one place the reader is meant to
> slow down.

## Lists

- first item
- second item, long enough to wrap so the hanging indent is visible
- third item

1. ordered item
2. another
3. a third

## Code

```elixir
defmodule Example do
  def hello(name), do: "hello, #{name}"
end
```

## Table

| Field | Type | Notes |
|---|---|---|
| `title` | string | required |
| `tags` | list | optional |

---

Text after a horizontal rule, which closes the reference.
