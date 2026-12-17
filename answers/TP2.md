# TP2

## Question 1
Error: Property 'claimed' is missing in type '{ id: string; title: string; place: string; }' but required in type 'Item'.
TypeScript complains because Item now requires claimed, and the objects in STARTER_ITEMS in index.tsx do not have it.

## Question 2
The counter shows the number of items and how many are not claimed: "3 items reported · 2 still waiting for their owner" with the starting data. The footer shows "Running on android" or "Running on web". The word comes from Platform.OS.
