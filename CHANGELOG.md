## [Unreleased]

- Require Ruby 3.4 or newer. CI runs on Ruby 3.4 and 4.0.
- Read a multipart file part by what it does (`read` and `rewind`), so it works with Faraday 2 and the faraday-multipart gem.

## [0.0.2] - 2021-02-20

- Support multipart/form-data in RequestValidator (#2)
## [0.0.1] - 2021-02-20

- Initial release
