# How to setup your mac to run Touch Beam

## Requirements - macOS

Touch Beam was tested on macOS 12.4 (Monterey) on Apple Silicon. No other configuration has been tested so far, sorry 🙂!

## Requirements - iOS Simulator

The minimum required iOS version is 13.0.

## Install Rosetta

Some of Touch Beam's components have not been ported to Apple Silicon yet (arm64) and we need to run x86_64 binaries. Please install [Apple's Rosetta](https://support.apple.com/en-us/HT211861) to enable running x86_64 binaries. Install it quickly via the Terminal with `softwareupdate --install-rosetta`.

### Code Signing

If you have a codesigning identity that you want to use when testing with Touch Beam, you need to select it in the app's settings. Follow these steps:

* open the TouchBeam macOS app
* open Settings (`command` + `,`)
* Select the codesigning identity that you are using for the development of the app that you are going to test

If you don't have a codesigning identity on your system, we will use ad-hoc codesigning. This means that you might not be able to test in-app purchases. Please contact us if you are facing codesigning issues when using Touch Beam.