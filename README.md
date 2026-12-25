# Chinese Character Tracing

Trace a Chinese character stroke by stroke, watch how it is written, and hear how it sounds.

### [▶ Try it in your browser](https://yingyingzux.github.io/Chinese-Character-Tracing/)

![The tracing app showing a character to trace, with Pronounce and Next buttons](screenshot.png)

- **Trace** a character with your finger or mouse, in the right stroke order
- **Animate** it to see how each stroke is written
- **Pronounce** it out loud, using your device's voice
- **Look it up** on Baidu Baike with one tap
- **Next** starts with common characters, then brings in random ones, some of them rare

## The story

I'm a designer, and I had never made a React app before this one. I built it in 2024 in about ten hours, with Claude for the first version and Cursor for the rest. Read how it went: [English](https://blog.yingyingz.com/p/leveraging-genai-to-build-a-chinese).

Two years later, tracing came back as one of ten games in [Kindle kids games](https://github.com/yingyingzux/kindle-kids-games).

## Run it yourself

```sh
npm install
npm start
```

## Thanks

This would not exist without [Hanzi Writer](https://hanziwriter.org), the open-source library that draws the characters. Its stroke data comes from [Make Me a Hanzi](https://github.com/skishore/makemeahanzi).
