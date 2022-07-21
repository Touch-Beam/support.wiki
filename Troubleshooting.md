# Troubleshooting 👊🔫

If the Touch Beam macOS app is not worked as expected, please read through these steps/instructions to get the most out of Touch Beam.

## General Setup

* Are you running on Apple Silicon (M1) or Intel? Currently we only tested on Apple Silicon.
* on which macOS version are you running? So far we only tested on 12.4 (Monterey)
* Make sure that your mac is connected to your (wifi)network and has access to the internet

## Xcode

* Make sure that Xcode is installed at `/Applications/Xcode` 
* Make sure that the Xcode installation at `/Applications/Xcode`  is set as the default (check on the Terminal with `xcode-select -p`, you can set it with `xcode-select -s </Applications/Xcode` )

## Simulators do not react to touches

* Devices do not respond to interactions or cannot be marked as primary
  * Restart the TouchBeam macOS app
  * Restart the app under test in the simulators

## Some things go wild 🐎

* Clean `~/Library/Application Support/Touch Beam` 
  * open Finder
  * on your keyboard hit command + shift + G
  * copy the path and hit enter
  * Delete the whole folder 
  * Restart the TouchBeam app

* Check the logs
  * Open "Console.app" (`/Applications/Utilities/Console.app`)
  * Choose your mac in the list of devices on the left
  * Click on "Start" in the toolbar
  * In the search bar enter "TouchBeam" to filter the output

* Check simulator crash reports in `~/Library/Logs/DiagnosticReports` 

## Codesigning

* No codesigning identity found
  * Check if there are any valid codesigning identities installed. Open Terminal and run `security find-identity -v -p codesigning` 
  * Option 1: Install or create a development certificate (incl. private key)
    * TODO: link to description from apple
  * Option 2:
    * Open "KeyChain Access" app,  select "Certificates" in the toolbar
    * Check if any of your certificates is not trusted 
    * Double click on the certificate that you want to trust
    * Click on the "Trust" section header
    * for "Code Signing" choose "Always Trust"
    * Apply the changes (close the details window for the certificate and enter your password)
    * Restart the TouchBeam macOS app