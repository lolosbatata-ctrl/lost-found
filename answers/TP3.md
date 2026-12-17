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
