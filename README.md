# DiffDen

An offline text compare tool, in the same style as cURL Craft. The HTML file is all that you need.

Paste two versions of some text, or open two files, and DiffDen shows exactly what changed. Nothing is uploaded: your text never leaves the page, and the page makes no network requests.

What it does:
- Side-by-side view (old on the left, new on the right) or a single-column unified view, with line numbers.
- Red marks text that was removed and green marks text that was added. On a changed line, darker patches show exactly which words differ.
- Long stretches of identical lines are folded into a bar you can click to open. You choose how many unchanged lines to keep around each change (3, 5, 10 or all).
- Next change and Previous change buttons jump from one difference to the next.
- Open file... buttons, or drop a file onto either box. Files are read on your computer, not sent anywhere.
- Copy as unified diff, or save it as a `.diff` file. This is the standard format used by `git diff` and `diff -u`, so tools like `patch` and `git apply` can read it.
- Swap sides, clear a side, and a "Try an example" button.

Options that change what counts as a difference (the text shown is always your real text):
- Ignore spaces at line ends, at line starts and ends, differences in the amount of spacing, or all spaces.
- Ignore upper/lower case.
- Ignore blank lines.
- Ignore a missing final newline (on by default).

Notes:
- It compares line by line and finds the smallest set of changes. I checked it against GNU `diff --minimal` on 800 random test cases, and every saved patch applied correctly with `patch`.
- For very large texts that are almost completely different, an exact comparison would be slow, so the page shows a rougher result and says so. Files with tens of thousands of lines and a few changes are quick.
- It is made for text, code, configuration files and notes. Binary files are not supported.

Just open `DiffDen.html` in any browser. It works with no internet connection.

<img width="979" height="687" alt="dd" src="https://github.com/user-attachments/assets/81145e49-157a-4daf-8c5c-b45d85e038f9" />
