# Neurosense

**Neurosense: A Mobile App Exploring Efficient Coding Principles for Sensory Neuroscience in Images and Audio**

Neurosense is an Android mobile app that makes a central principle of computational neuroscience directly observable. The early visual and auditory systems appear to process neural information differently, but both can be understood through a shared efficient coding strategy: the same algorithm, with only the input changed.

## Screenshots

### Image workflow

![Neurosense image workflow: choose a picture, process it, and view the resulting ICA receptive field filters](image-workflow.png)

### Audio workflow

![Neurosense audio workflow: record or select audio, process it, and view the resulting auditory receptive fields](audio-workflow.png)

## Requirements

- Android 7.0 (API level 24) or higher
- Camera and microphone access if you want to capture your own images and sounds

## Installing the app

Download the APK from the [Releases](../../releases) page of this repository, copy it to your Android device, and open it to install. You may need to allow installation from your browser or file manager in Android settings.

## Building from source

1. Clone this repository.
2. Open the project in Android Studio.
3. Let Gradle sync. The app uses the Chaquopy plugin to run embedded Python 3.8 code, with NumPy, scikit-learn, Pillow, and Matplotlib installed through the Gradle configuration in `app/build.gradle`.
4. Build and run on a device or emulator with API level 24 or higher, or build a release APK with **Build > Build App Bundle(s) / APK(s) > Build APK(s)** in Android Studio.

The efficient coding implementation is in `app/src/main/python/`:

- `multimodal_efficient_coding_integration.py` — entry points for image and audio processing
- `ica_helper_methods.py` — patch collection, FastICA fitting, and filter visualization

## Authors

- Rhea Pookulangara — University of Missouri; University of North Texas
- Saba Yousefian Jazi — University of North Texas (corresponding author, sabayousefianjazi@my.unt.edu)
- Ryan Moye — University of North Texas
- Anne Zhao — Loyola University Chicago
- Mark V. Albert — University of North Texas

All authors contributed equally to this work.

## Citation

If you use Neurosense in teaching or research, please cite the Neurosense paper (details will be added here on publication) and this repository. See `CITATION.cff` for machine-readable citation metadata.

## Funding

This work was supported by startup funds from Mark V. Albert to build the Biomedical Artificial Intelligence Lab at the University of North Texas.

## License

This project is released under the MIT License. See [LICENSE](LICENSE) for details.
