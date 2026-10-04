# Chosen

Chosen turns long native select boxes into searchable, keyboard-friendly controls. This repository is the maintained continuation of [Harvest Chosen](https://github.com/harvesthq/chosen), with jQuery and Prototype adapters and the original form-control contract intact.

The [Harvest issue review](Harvest-Issue-Review) has no remaining candidates from its 260-issue snapshot; three reports await missing details or a test environment.

![A native select beside its enhanced Chosen control](images/chosen-overview-light.png)

## Start here

| I want to… | Read… |
| --- | --- |
| Install Chosen or upgrade from Harvest Chosen | [Getting started](Getting-Started) |
| Use Chosen without a framework | [Vanilla JavaScript edition](Vanilla-JavaScript-Edition) |
| Use Chosen without jQuery in React | [React edition](React-Edition) |
| Find an option, event, or update method | [Configuration and API](Configuration-and-API) |
| Change colors, dimensions, or search highlighting | [Styling and themes](Styling-and-Themes) |
| Understand focus, labels, and keyboard behavior | [Accessibility and keyboard](Accessibility-and-Keyboard) |
| Diagnose browser, layout, or dynamic-update trouble | [Browser support and troubleshooting](Browser-Support-and-Troubleshooting) |
| Build, test, or contribute to the fork | [Maintaining and contributing](Maintaining-and-Contributing) |
| See how we've handled Harvest's open issues | [Harvest issue review](Harvest-Issue-Review) |

## Try it

- [jQuery demo](https://jjj.github.io/chosen/)
- [Prototype demo](https://jjj.github.io/chosen/index.proto.html)
- [Vanilla JavaScript demo](https://jjj.github.io/chosen/native.html)
- [React demo](https://jjj.github.io/chosen/react.html)
- [Options and API reference](https://jjj.github.io/chosen/options.html)
- [Latest release](https://github.com/JJJ/chosen/releases/latest)

## Install

```sh
npm install chosen-jjj
```

```sh
composer require jjj/chosen
```

The distributed JavaScript, CSS, and SCSS files live in [`dist/`](https://github.com/JJJ/chosen/tree/master/dist). See [Getting started](Getting-Started) for markup, initialization, and upgrade notes.

## Project status

Chosen is maintained here as a real fork. New work preserves the native `<select>` beneath the enhanced interface, keeps existing defaults stable, and checks behavior across the jQuery, Prototype, Vanilla JavaScript, and React editions.

See the [changelog](https://github.com/JJJ/chosen/blob/master/CHANGELOG.md) for release history and developer notes about markup changes.
