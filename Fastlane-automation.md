We want to make you work less on the hard stuff behind the automation of publishing Rust mobile apps so we prepared some best practices on how you can automate the boring stuff with our [creator Fastlane plugin](https://github.com/creator-rs/fastlane-plugin). You can read more about `Fastlane` [here](https://fastlane.tools/).

## Setup:

First of all, we would suggest you pass through our `creator` basic tutorials for [Android](https://github.com/creator-rs/creator/wiki/Android-setup-on-Windows) or/and [iOS](https://github.com/creator-rs/creator/wiki/iOS-setup-on-MacOS).

After you got familiar with `creator` you can get to the following steps to run `Fastlane` locally:

1. Make sure you have [creator](https://github.com/creator-rs/creator/wiki/Command-line-tool) installed.
2. Install [Fastlane](https://docs.fastlane.tools/#getting-started).
3. Setup [XCode](https://github.com/creator-rs/creator/wiki/iOS-setup-on-MacOS) or [Android Studio](https://github.com/creator-rs/creator/wiki/Android-setup-on-Windows) depending on which platform you want to run your workflow.
4. Install our `fastlane` plugin with the next command `fastlane add_plugin creator`.
5. Create a test project (you can use [our template](https://github.com/creator-rs/creator-templates/tree/fastlane-example)) or add Fastlane to your project.
6. Setup [Play Market](https://docs.fastlane.tools/actions/upload_to_play_store/#setup) or [Apple TestFlight](https://docs.fastlane.tools/actions/upload_to_testflight/#usage)/[App Store](https://docs.fastlane.tools/actions/upload_to_app_store/) upload settings and configure remaining variables in `Fastfile`.
7. Run `fastlane android` or `fastlane ios`.

Feel free to add some other lanes to fill your needs, here's the [full list](http://docs.fastlane.tools/actions/) of them.

If you found a bug or issue - you can find or create an issue in [this](https://github.com/creator-rs/creator) repository.
