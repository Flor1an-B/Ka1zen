# Contributing to Ka1zen

Thanks for your interest in Ka1zen! The app's source code is not published (see the FAQ in the [README](README.md)), so contributing here works differently from a typical open-source project. Here is what helps most.

## Bug reports

[Open an issue](../../issues/new/choose) with the bug template. The most useful details are your Ka1zen version, your Mac (macOS, chip, memory), the engine and model involved, and the **Runtime Health** list (Settings → System Models → Prerequisites → Update), which shows at a glance whether a package version has drifted.

## Feature requests

Open an issue with the feature template. Describe the problem you are trying to solve first; the solution can come after.

## Questions, setups and ideas

Use [Discussions](../../discussions). Reports of which model and quantization run well on which Mac (and how fast) are valuable to everyone.

## Documentation

Typos and unclear passages in the README, [USER_GUIDE](USER_GUIDE.md) and [MODEL_GUIDE](MODEL_GUIDE.md) are welcome as pull requests.

## `install.sh`

The pinned package versions are validated together with each release of the app. If you think a pin is wrong, please open an issue with your `pip3 list` output rather than a pull request.

## Security

Please don't open a public issue for a vulnerability. See [SECURITY.md](SECURITY.md).

## License

Ka1zen is released under the [PolyForm Noncommercial License 1.0.0](LICENSE.md).
