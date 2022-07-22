# Touch Beam macOS App User Guide

Please read the [Setup Guide](Setup.md) first before continue using the app. If you face any issues, please read our [Troubleshooting Guide](Troubleshooting.md) and report an [issue](https://github.com/Touch-Beam/support/issues) to support us in making Touch Beam better.

# General Concepts

### Primary and Secondary Simulators

Touch Beam puts iOS simulators ("sims") into two different modes: 1) primary sim and 2) secondary sim. The primary sim is used to control the secondary sims. Interactions in the primary sim will be captured and forwarded to the secondary sims. Modes can be switched in the Touch Beam macOS app (explained below). The primary sim is marked by a coloured frame around its window.

### Testing on different screen sizes

It is recommended that you mark the sim with the smallest screen size as the primary.

If you mark the sim with the biggest screen size as the primary, it is possible that you interact with UI elements that are not visible on the the other sims with smaller screen sizes. In this case the action that you performed on the primary sim cannot be executed on the secondary sims.

### Simulators & Real Devices

Touch Beam is currently designed to work with the iOS Simulator only.

## Starting a simulator with Touch Beam

1. Open the Simulator app (located at `/Applications/Xcode.app/Contentents/Developer/Applications/Simulator.app`)
2. Open the Touch Beam macOS app.
3. Select a simulator that you want to start from the left pane
4. Click on "Boot" (wait until booted)
5. Set language & locale
   1. Click on the "System" tab
   2. Select the language & locale, click on "Set Language/Locale" (wait until rebooted)
6. Install your app
   1. Click on the "App" tab
   2. Click on the "+ Pick .app to install" button and choose the app (simulator build!) that you want to install
   3. Make sure that "Inject Touch Beam" is checked
   4. Click the "Install" button
   5. Your app should now be installed and launched in the selected simulator

Repeat the above steps for every simulator that you want to test with. Once you have installed your app into all simulators that you want to test with, you need to set one (the one with the smallest screen size) into primary mode:

#### Setting/Switching Primary Mode

You can mark any sim as primary via the Touch Beam macOS app. 

1. Select any booted sim in the left pane and then click on the "Touch Beam" tab. 
2. Click on the button "Toggle primary mode" right next to the sim that you want to put into primary mode. 

The window of the new primary sim should have a coloured frame now and the coloured frame should have been disappeared from the previous primary sim.