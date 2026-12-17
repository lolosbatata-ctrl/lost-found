# TP2

## Question 1
Error: Property 'claimed' is missing in type '{ id: string; title: string; place: string; }' but required in type 'Item'.
TypeScript complains because Item now requires claimed, and the objects in STARTER_ITEMS in index.tsx do not have it.
