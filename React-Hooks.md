## Custom Hooks

Returning an array is a best practice when returning multiple values from a custom hook, because React's built-in Hooks -- in the case of returning multiple values -- make use of arrays and therefore array destructuring as well. Using array destructuring comes with the benefit of giving the destructured values **any name** (less code than renaming values in the case of object destructuring).

Links
- https://www.robinwieruch.de/react-custom-hook/