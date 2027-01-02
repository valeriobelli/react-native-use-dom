# Compatibility

`react-native-use-dom` is tested against these React Native versions and Expo SDKs. The table lists what is
tested. It does not show whether the tests pass.

| Version                         | Support level               | Example folder       | Tested       |
| ------------------------------- | --------------------------- | -------------------- | ------------ |
| React Native 0.87               | End of Cycle                | `examples/bare-0.87` | every change |
| React Native 0.88               | Active                      | `examples/bare-0.88` | every change |
| React Native 0.89               | Active                      | `examples/bare-0.89` | every change |
| Expo SDK 59 (React Native 0.89) | Active                      | `examples/expo-59`   | every change |
| React Native 0.85               | Unsupported by React Native | `examples/bare-0.85` | nightly      |

- **Support level** is the level of the React Native version in the
  [React Native releases overview](https://reactnative.dev/releases/overview).
- **Example folder** is the app in this repository that runs the tests for that row.
- **Tested** is `every change` for a version tested on every pull request, and `nightly` for a version tested
  once a night.

## Versions that are not in the table

- React Native versions below 0.85 are not supported.
- React Native 0.86 is not tested. The nightly floor check runs the oldest supported version,
  0.85.
