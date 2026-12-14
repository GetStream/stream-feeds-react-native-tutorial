# Stream Activity Feeds React Native tutorial

The sample app for the [React Native Activity Feeds tutorial](https://getstream.io/activity-feeds/sdk/react-native/). It is an Expo app built with `@stream-io/feeds-react-native-sdk`.

The history has one commit per tutorial step. The `initial-commit` tag is the starter the tutorial begins from, and `main` is the finished app.

## Run the app

```bash
git clone https://github.com/GetStream/stream-feeds-react-native-tutorial.git
cd stream-feeds-react-native-tutorial

yarn install
```

Replace the placeholder values in `user.ts` with your API key, user id, user name and user token. Step 1 of the tutorial explains how to get them.

Then build and run the app on one platform:

```bash
# ios
yarn run ios
# android
yarn run android
```

These scripts run `expo run:ios` and `expo run:android`, which compile a native development build, so the app doesn't run in Expo Go.
