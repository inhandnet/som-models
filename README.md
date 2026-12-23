# som-models

English | [简体中文](README.zh-CN.md)

This repository is for AI model references, compatibility notes and reproducible benchmarks for the InHand system-on-module (SoM) family.

## Status

No model catalog, downloadable models, compilation scripts or benchmark results are available here yet. This repository has no record of a model and runtime combination tested on Core62L.

## Related repositories

- [Core62L](https://github.com/inhandnet/Core62L) provides the board support package and system image build instructions.
- [som-docs](https://github.com/inhandnet/som-docs) contains the [Core62L application development guides](https://github.com/inhandnet/som-docs/tree/master/docs/core62l/application-development).
- [som-tools](https://github.com/inhandnet/som-tools) is for reusable development tools.
- [som-examples](https://github.com/inhandnet/som-examples) is for runnable applications and sample projects.

## Contributing

Open a pull request against `master`. For a model or benchmark contribution, include the details another developer needs to reproduce your result.

- Identify the model by its source URL, version, license and SHA-256 checksum. Link to the original weights and check redistribution rights before sharing any files.
- Specify the module, OS image, runtime and any conversion or compilation tools, including their versions.
- Describe the input data, preprocessing, commands and expected output. For latency measurements, include the warm-up count, number of timed runs, units and raw results.

State which combinations you tested on hardware and which remain untested.

## Security

Remove credentials and private data from logs before sharing them. Report vulnerabilities privately to the maintainers.

## License

This repository is licensed under the [Apache License 2.0](LICENSE). Third-party models, weights and datasets retain their own licenses.
