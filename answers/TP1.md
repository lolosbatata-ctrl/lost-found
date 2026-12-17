

\## Question 4

keyExtractor gives React a unique key for each row of the FlatList, so it can tell the items apart and update only the ones that changed. If two items have the same id, React warns about duplicate keys and may display, update or remove the wrong row.

## Question 1
node_modules is in .gitignore. After cloning, run `npm install`: it reads package.json and package-lock.json and downloads the packages again.

## Question 2
index.tsx is the home screen (route /). _layout.tsx is the layout around all the screens, here a Stack navigator.

## Question 4
keyExtractor gives each row a unique key so React can tell the items apart and update the right ones. With two identical ids, React warns about duplicate keys and may display, update or remove the wrong row.

## Question 5
The counter goes up by one (with 4 starting items: 4 before, 5 after). The two fields become empty, because of setTitle('') and setPlace('') at the end of addItem.

## Question 6
push modifies the existing array, so React receives the same array and may not re-render. [newItem, ...items] creates a new array, so React detects the change.
