# Sample collection check in React Native

Here is a React Native project in TypeScript that handles this case. Matches the donor to the lab order when a sample is taken.

Capture at the collection desk, match against the order photo, then print the label.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Gotchas

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
