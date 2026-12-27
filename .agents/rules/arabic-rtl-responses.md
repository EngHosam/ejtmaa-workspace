---
trigger: always_on
description: "Output gate. Arabic chat must open with the direction wrapper. No Arabic letter before the first tag."
---

# Arabic reply gate

Every user-visible string follows this, including progress updates. "Lead with the answer" still applies, inside the wrapper. An Arabic letter before the first tag makes the reply invalid.

English-only user message, or the user asked for English: normal markdown, no wrapper.

## Arabic, and no code, path, command, JSON, or Latin table

```html
<div dir="rtl" lang="ar" style="direction: rtl; text-align: right; unicode-bidi: isolate;">
```

Arabic sentences, lists, and Arabic markdown tables go inside. Close with `</div>`.

## Arabic, plus code, a path, a command, JSON, or a Latin table

Chat markdown renderers can leak `dir` onto later blocks after `</div>`. Technical blocks go in Zone LTR first. Arabic paragraphs stay in Zone RTL only.

```html
<div dir="ltr" lang="en" style="direction: ltr; unicode-bidi: isolate;">
```

Citations, fences, paths, commands, JSON, Latin tables. Close with `</div>`. Then:

```html
<div dir="rtl" lang="ar" style="direction: rtl; text-align: right; unicode-bidi: isolate;">
```

Arabic only. No backticks, fences, paths, or env lines inside this div. Point at the block above. Close with `</div>`.
