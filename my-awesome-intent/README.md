# my-awesome-intent

An Intent package built with Intent CLI.

## Project Structure

my-awesome-intent/
├── itpkg.json          # Package manifest
├── intents/            # Intent definitions
│   └── hello.itml     # Example intent
├── policies/           # Security and privacy policies
│   └── security.itml  # Network and filesystem policies
├── project.app.itml   # Application entrypoint


## Getting Started

### Run an Intent

intent run intents/hello.itml --inputs name=World

### Package

intent package . --out dist/

### Publish

intent publish . --tag beta

## Documentation

- [ITML Format](https://docs.intentregistry.com/itml)
- [Package Format](https://docs.intentregistry.com/itpkg)
