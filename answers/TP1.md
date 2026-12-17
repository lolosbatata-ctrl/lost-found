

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

## Question 3
According to the TP sheet, the message is: "Text strings must be rendered within a <Text> component." The rule: in React Native all text must be inside a <Text>, it cannot be placed directly in a <View>.

_To fill in after I run this myself:_ confirm the message on the emulator.

## Question 7
With an empty array the screen shows "0 items reported", the form and "Nothing reported yet.". An empty state tells the user that the app works and there is simply no data, instead of a blank screen that looks broken.

## Question 8
_To fill in after I run this myself:_ one visual difference between the emulator and the browser.

## Final questions
1. A prop is given to a component by its parent and is read-only for the component. State belongs to the component and can change it, which triggers a re-render.
2. React Native draws native views, not HTML. A View is only a container; Text is the component that knows how to render characters.
3. FlatList builds the rows from the data and only renders those on or near the screen, so long lists stay fast and use less memory.
