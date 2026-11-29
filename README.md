# Cirujano push proof

A benchmark for avoiding duplicate CI after merging a verified pull request.

[![Push-proof CI](https://github.com/juan294/cirujano-push-proof/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/juan294/cirujano-push-proof/actions/workflows/ci.yml)

This fixture gives [Cirujano](https://github.com/juan294/cirujano) a fixed dependency workload and a small test suite. It compares ordinary CI with the case where a push lands the same tree already checked on a pull request. The repository also records a direct-push control.

<a href="https://chapa.thecreativetoken.com/u/juan294"><img src="https://chapa.thecreativetoken.com/u/juan294/badge.svg" alt="Juan González’s Chapa impact badge" width="100%" /></a>

## Get started

Review the [benchmark method and recorded samples](docs/benchmark-method.md), then inspect the [GitHub Actions runs](https://github.com/juan294/cirujano-push-proof/actions/workflows/ci.yml) or [pull requests](https://github.com/juan294/cirujano-push-proof/pulls).
