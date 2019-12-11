# NOTE

This Alexa Voice Service (AVS) Device SDK documentation has moved to the [Amazon developer portal](https://developer.amazon.com/docs/alexa/avs-device-sdk/overview.html). 

## How to build libcurl with nghttp2 for macOS

To recompile cURL, follow these instructions:

1. Install [Homebrew](http://brew.sh/), if you haven't done so already.
2. Install cURL with HTTP2 support:
`brew install curl --with-nghttp2`
3. Force cURL to explicitly link to the updated binary:
`brew link curl --force`
4. Close and reopen terminal.
5. Confirm version and source with this command:
`brew info curl`
