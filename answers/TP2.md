# TP2

## Question 1
Error: Property 'claimed' is missing in type '{ id: string; title: string; place: string; }' but required in type 'Item'.
TypeScript complains because Item now requires claimed, and the objects in STARTER_ITEMS in index.tsx do not have it.

## Question 2
The counter shows the number of items and how many are not claimed: "3 items reported · 2 still waiting for their owner" with the starting data. The footer shows "Running on android" or "Running on web". The word comes from Platform.OS.

## Question 3
Both screens use the same ItemsContext. The add screen calls addItem, which updates the state in ItemsProvider, and the home screen reads that state with useItems(), so it re-renders with the new item.

## Question 4
The id is part of the URL (/item/2). The hook useLocalSearchParams reads it, then items.find() gets the item with that id.

## Question 5
The card becomes faded and shows "✓ Claimed", and the number of items still waiting goes down by one. On an iPhone, the same Switch would be drawn as the native iOS switch.

## Question 6
For /item/999 the app shows "This item does not exist (anymore)." with a link back to the list. The confirmation dialog does not appear in the browser: Alert dialogs with buttons only work on a device or emulator.
