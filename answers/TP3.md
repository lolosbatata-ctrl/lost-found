# TP3

## Question 1
Versions installed (read from package.json):
- expo-image-picker: ~58.0.10
- expo-location: ~58.0.24
- @react-native-async-storage/async-storage: 2.2.0

## Question 2
On startup items is [] until loading finishes. Without the check, the second useEffect would save that empty array right away and could overwrite the items already stored on the device.

## Question 3
result.canceled is true (and result.assets is null), so no photo is set.

## Question 4
The camera gives the app live access to a sensor, which is sensitive, so the user must allow it. The gallery picker is a screen run by the system: the user chooses one image and only that image is handed to the app.

## Question 5
The first number is the latitude (north/south) and the second is the longitude (east/west).

_To fill in after I run this myself:_ the two numbers shown on my emulator.

## Question 6
An item saved without a location has latitude undefined, and the link is only rendered when item.latitude !== undefined.

_To fill in after I run this myself:_ the apps offered by the share sheet on my emulator.

## Question 7
Instead of crashing, the app shows the alert "Location access was refused." It is handled in useMyLocation in add.tsx by: if (status !== 'granted') { Alert.alert('Location access was refused.'); return; }

## Final questions
1. npm install takes the version you ask for or the latest one. npx expo install picks the version that is compatible with the project's Expo SDK.
2. They give access to private data (what is around you, where you are), so the OS requires the user's consent.
3. Keep working fully offline as an installed app with its own storage, and integrate with the phone itself, such as the system share sheet, native dialogs and other apps.
