# Fonts from one sentence

Six free fonts. An AI agent drew each one as code, starting from one sentence.

**[Try them in your browser](https://ajvikram.github.io/one-sentence-fonts/)**, or [watch one of them fall asleep](https://ajvikram.github.io/one-sentence-fonts/past-bedtime/).

[![Six sample words, each in a different font](preview.png)](https://ajvikram.github.io/one-sentence-fonts/)

| Font | The sentence | Download |
|---|---|---|
| **Past Bedtime** | A font that gets sleepier the longer the word is. | [past-bedtime.otf](fonts/past-bedtime.otf) |
| **Jam Roly** | A heavy, soft, friendly serif, like the lettering on a 1970s cookie tin. | [jam-roly.otf](fonts/jam-roly.otf) |
| **Objection** | Comic-book handwriting that went to law school. | [objection.otf](fonts/objection.otf) |
| **Velvet Matinee** | Tall, elegant poster letters for a 1920s theatre on opening night. | [velvet-matinee.otf](fonts/velvet-matinee.otf) |
| **Kettle Mono** | A coding font that is warm like an old kitchen appliance, where 0 and O, or 1, l and I, can never be mixed up. | [kettle-mono.otf](fonts/kettle-mono.otf) |
| **Lunar Line** | Clean signs for a metro on the Moon: a geometric sans, calm, a little futuristic, easy to read from far away. | [lunar-line.otf](fonts/lunar-line.otf) |

## Which font should be next?

[Describe it in one sentence](https://github.com/ajvikram/one-sentence-fonts/issues/new?title=Font%20request).

## How they were made

The agent gets the sentence and a drawing brief written by another AI. It writes a program that draws every letter from lines and curves, builds the font and renders a picture. It looks at the picture, finds what is ugly, and changes the code. Each font took six to twelve rounds.

The agents were told not to open or trace any existing font. The styles are familiar ones, so you may see relatives of fonts you know.

## How Past Bedtime falls asleep

Every letter is drawn nine times, from wide awake to flat on its back. The font counts how far each letter is from the start of its word and swaps in the matching drawing (the OpenType `calt` feature). There is no script on the page doing it, so it also works in other apps that support that feature.

## Limits

- Basic English letters, figures and punctuation. No accents yet.
- One weight each.
- Kettle Mono covers all 94 printable ASCII characters. The others leave out `+ = < > [ ] { } @ #` and similar symbols.
- Each font's weak letters are listed on the page.

## License

[SIL Open Font License 1.1](OFL.txt). Free to use, also in commercial work.
