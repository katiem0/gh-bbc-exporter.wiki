# Contributing

Thank you for your interest in contributing to the `gh-bbc-exporter` project! This document
provides guidelines and instructions for contributing.


## Building from Source

1. Clone the repository:

   ```sh
   git clone https://github.com/katiem0/gh-bbc-exporter.git
   cd gh-bbc-exporter
   ```

2. Build the extension:

   ```sh
   go build -o gh-bbc-exporter
   ```

3. Install locally for testing:

   ```sh
   gh extension install .
   ```

## Running Tests

```sh
go test ./...
```