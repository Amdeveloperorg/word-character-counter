# Word & Character Counter

A free, open-source, browser-based text analysis tool developed by **Am Developer**.

**Website:** [Open Word & Character Counter](https://amdeveloper.site/projects/word-counter.html)

## Features

- Live word, character, sentence, paragraph and line counts.
- Character counts with and without whitespace.
- Estimated reading time at 200 words per minute and speaking time at 130 words per minute.
- Unicode-aware word and sentence segmentation using Intl.Segmenter, with a basic fallback.
- Upload UTF-8 plain-text files up to 1 MiB, copy text, download TXT, load an example and clear the editor.
- Responsive layout, Am Developer branding and SEO metadata.
- No backend, registration or external JavaScript dependencies.

## Usage

Open `word-counter.html` in a modern browser, then type or paste text or upload a TXT file. Statistics update automatically. Use Copy Text or Download TXT to export your content.

## Counting conventions

Characters are Unicode code points, not grapheme clusters; CRLF and CR line breaks are normalized to LF. Whitespace is defined by JavaScript's whitespace character class. Words and sentences are estimated using browser segmentation, with punctuation-only segments excluded. Older browsers use whitespace and punctuation heuristics. Paragraphs are non-empty blocks separated by blank lines; lines are counted using explicit line breaks, including a trailing empty line. Empty input has zero lines. Times are rounded up to whole seconds. Results can differ from other editors, especially across languages.

The editor limits pasted input to 1,048,576 UTF-16 code units and file uploads to 1 MiB. The logo is loaded from the Am Developer website, but this tool does not transmit the entered text to a server.

## Technology

HTML5, CSS3 and vanilla JavaScript. No installation or build step.

## Testing

Run with Node.js 18 or newer:

```bash
node --test tests/word.test.cjs
```

The tests extract the core text analysis functions from the standalone HTML page.

## Deployment

Upload `word-counter.html` to `public_html/projects/`. No shared index page is required.

## License

MIT — see [LICENSE](LICENSE). Am Developer branding is not granted under the code license.
