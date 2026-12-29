# hassō

hassō is a free AI agent for your computer, for Windows and Mac, with Linux in beta. You tell it in plain words what you need, and it does it with you:

- works out why the computer is slow or full;
- tidies files;
- reads PDFs and Word documents;
- writes letters and fills in forms;
- works through a whole file exactly, with a small program it writes and runs in a closed box;
- when you ask, uses the mouse and keyboard in a program on your computer.

By default it asks before it changes anything, and almost every change can be undone.

<a href="https://hasso.studio/?v=gh1"><img src="https://hasso.studio/images/hasso/hasso-paints-a-bird-in-paint-on-windows.webp" alt="hassō beside Microsoft Paint on Windows, with the bird it has just painted: a blue wing, a red and yellow belly, on a branch"></a>

*hassō painted this bird in Paint, with the mouse and keyboard.*

<a href="https://hasso.studio/?v=gh1"><img src="https://hasso.studio/images/hasso/hasso-builds-a-house-in-sketchup-from-photos.webp" alt="hassō beside SketchUp on Windows, with the 3D model of a brick and timber house it built from three photos"></a>

*Three photos of a house became this 3D model in SketchUp.*

It's free to use, with no account, no API key and no card; daily limits apply to the free online models. Where your computer can run an AI model well, hassō runs it there through llama.cpp, privately, and it works without internet. Otherwise it uses free online models. When you pick a model or service yourself, it shows who runs it and in which country. Stronger models, pictures, video and voiceovers are paid add-ons. They are offered only when you ask for something that needs them, with the price first.

**Download:** [hasso.studio/download](https://hasso.studio/download?v=gh1)

## What's in this repository

The app's own code isn't public. This repository is where to:

- **See what changed.** [Releases](../../releases) has every version with its notes, from 0.12.64. The same notes are on [hasso.studio/whats-new](https://hasso.studio/whats-new). The app updates itself.
- **See how models score.** [benchmarks/](benchmarks) has every model the app offers, scored on six subjects, with the source of each result. It also has the tests we ran ourselves on the exact files the app downloads, and how we ran them. The same figures are on [hasso.studio/ai-models](https://hasso.studio/ai-models) and [hasso.studio/bench](https://hasso.studio/bench).
- **Report a problem or ask for something.** [Open an issue](../../issues). The app can also send a report itself: Settings › Tell the team.

The browser extension is open source: [hassocrew/hasso-browser-extension](https://github.com/hassocrew/hasso-browser-extension).

## Who makes it

Hasso Studio Ltd, an independent AI research studio. We test AI models on the files people actually download and publish the results. We make hassō for people who find computers hard.

## Licence

The text and data in this repository are [CC BY 4.0](LICENSE). Results by others belong to their sources, which are linked on each row. The app is free to use under its [terms](https://hasso.studio/terms), and is not open source.

[hasso.studio](https://hasso.studio) · [Privacy](https://hasso.studio/privacy) · hi@hasso.studio
