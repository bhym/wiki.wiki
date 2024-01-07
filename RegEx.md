# On `?` as non-greedy qualifier

The pattern `"(.*?)"` is used in regular expressions, and it's designed to match text that is enclosed in double quotes. Let's break down what each part of the pattern means:

- `"`: This matches the double quote character. It's the starting point of the text you want to capture.

- `(` and `)`: These are capturing group parentheses. They don't match text themselves; instead, they group part of the regex so that you can access what was matched inside them as a captured group.

- `.*?`: This is the main part of the pattern.
  - `.`: This matches any character except for a newline.
  - `*`: This means "zero or more times". So, `.*` together means "match any character zero or more times".
  - `?`: This makes the `*` "non-greedy" or "lazy". Normally, `*` is "greedy" and matches as much as it can. Adding `?` means it matches as little as possible.

- `"`: This matches another double quote character, the ending point of the text you want to capture.

So, `"(.*?)"` will match the shortest string that starts and ends with a double quote. For example, in the string `He said, "Hello," then left.`, it would match `"Hello,"`.

This pattern is often used when you want to extract or manipulate text within quotes from a larger string. The non-greedy qualifier `?` is crucial here because without it (`".*"`), the pattern would match everything from the first quote to the last quote in a line, which might be more than intended.