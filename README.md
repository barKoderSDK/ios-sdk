# barKoder iOS Barcode Scanner SDK

Add high-performance barcode, QR Code and document scanning to native **iOS applications** with the barKoder Barcode Scanner SDK. The native SDK supports Swift and Objective-C integrations and is built for both everyday barcode capture and difficult enterprise scenarios such as DPM Data Matrix, damaged codes, Batch MultiScan, VIN scanning and MRZ/OCR workflows.

This repository contains the native iOS frameworks together with a Swift sample application. Developers who prefer dependency management through Xcode can also install barKoder using the official Swift Package Manager repository.

## Quick links

- **iOS SDK:** [https://barkoder.com/barcode-scanner-sdk/platforms/ios](https://barkoder.com/barcode-scanner-sdk/platforms/ios)
- **Installation guide:** [https://barkoder.com/docs/v1/ios/ios-sdk-installation](https://barkoder.com/docs/v1/ios/ios-sdk-installation)
- **iOS examples:** [https://barkoder.com/docs/v1/ios/ios-examples](https://barkoder.com/docs/v1/ios/ios-examples)
- **API reference:** [https://barkoder.com/docs/v1/ios/ios-sdk-api-reference](https://barkoder.com/docs/v1/ios/ios-sdk-api-reference)
- **Swift Package Manager:** [https://barkoder.com/docs/v1/ios/ios-examples/install-via-swift-package-manager-spm](https://barkoder.com/docs/v1/ios/ios-examples/install-via-swift-package-manager-spm)
- **Free trial:** [https://barkoder.com/trial](https://barkoder.com/trial)

## Key capabilities

barKoder is designed for production barcode capture workflows where speed and decode reliability matter. Depending on the license and configuration, the SDK supports capabilities such as:

- 40+ 1D and 2D barcode symbologies, including QR Code, Data Matrix, PDF417, Code 128, Code 39, EAN/UPC, Aztec, DotCode and GS1 formats
- [Direct Part Marking (DPM) scanning](https://barkoder.com/barcode-scanner-sdk/dpm) for difficult Data Matrix codes on metal, plastic and other industrial surfaces
- [Batch MultiScan](https://barkoder.com/barcode-scanner-sdk/batch-multiscan) for decoding multiple barcodes in a single camera view
- [VIN barcode scanning](https://barkoder.com/barcode-scanner-sdk/vin-scanning) for automotive workflows
- [MRZ scanning](https://barkoder.com/barcode-scanner-sdk/mrz) for passports, ID cards and travel documents
- Continuous scanning, image/gallery scanning and configurable regions of interest
- Advanced decoding for damaged, deformed, low-quality and blurry barcodes
- On-device scanning for normal mobile scanning workflows

For the complete feature set and platform-specific configuration options, use the official documentation linked below.


## Requirements

Current iOS requirements are maintained on the [iOS Barcode Scanner SDK page](https://barkoder.com/barcode-scanner-sdk/platforms/ios). The SDK supports native Swift and Objective-C applications.

## Installation

### Option 1: Swift Package Manager

In Xcode:

1. Open **File > Add Packages...**
2. Enter the package URL:

```text
https://github.com/barKoderSDK/barkoder-sdk-ios-spm
```

3. Select the desired version rule; **Up to Next Major Version** is the recommended default.
4. Add the package to your application target.
5. Import `BarkoderSDK` where needed.

See the full [SPM installation guide](https://barkoder.com/docs/v1/ios/ios-examples/install-via-swift-package-manager-spm).

### Option 2: Manual framework integration

The native repository includes the barKoder frameworks under [`framework`](./framework). Add the required XCFrameworks to your Xcode project according to the [iOS installation guide](https://barkoder.com/docs/v1/ios/ios-sdk-installation).

Make sure your app contains a camera usage description in `Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>This app uses the camera to scan barcodes.</string>
```

## Basic configuration

Import the SDK:

```swift
import BarkoderSDK
```

Create a configuration with your license key and assign it to the scanning view:

```swift
barkoderView.config = BarkoderConfig(licenseKey: "LICENSE_KEY") { licenseResult in
    print("barKoder license: \(licenseResult)")
}
```

Configure the required barcode types and scanning options, then start scanning with your result delegate. See [`BKDSampleSwift`](./BKDSampleSwift) and the [iOS examples](https://barkoder.com/docs/v1/ios/ios-examples) for complete code.

## Demo app

- [barKoder Barcode Scanner for iOS](https://apps.apple.com/us/app/barkoder-scanner/id6443715409)
- [barKoder Barcode Scanner for Android](https://play.google.com/store/apps/details?id=com.barkoder.demoscanner)

## Trial license

You can evaluate barKoder in your own application with a free trial license:

**[Get a free barKoder SDK trial](https://barkoder.com/trial)**

The SDK can be initialized without a valid license for integration testing, but decoded results may be partially masked or marked as unlicensed. Use a valid trial or production license for complete results and licensed functionality.

Do not publish a trial license in a production application or public source repository.


## Support

Need help with integration or testing?

- Documentation: [https://barkoder.com/docs/v1/home](https://barkoder.com/docs/v1/home)
- Technical support: [support@barkoder.com](mailto:support@barkoder.com)
- Sales and licensing: [sales@barkoder.com](mailto:sales@barkoder.com)

## License

This package, including the barKoder scanning engine, is proprietary software of barKoder OOD, licensed under the [barKoder End User License Agreement](https://barkoder.com/eula) (see `LICENSE.txt`). A valid license key is required; get a free trial key at [barkoder.com/trial](https://barkoder.com/trial).
