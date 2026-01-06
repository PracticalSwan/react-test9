# React useRef Hook Practice

This project demonstrates how to use the `useRef` hook in React to access and manipulate DOM elements directly without causing re-renders.

## What I Learned

### 1. What is useRef?
- `useRef()` is a React hook that creates a mutable reference object
- The reference persists across component re-renders
- Changing a ref does **NOT** trigger a re-render (unlike useState)
- Commonly used to access DOM elements directly

### 2. useRef Syntax
```javascript
const inputRef = useRef(null);
```
- `useRef(null)`: Creates a ref with initial value of null
- Returns an object with a `.current` property
- The `.current` property holds the actual value/DOM element

### 3. Attaching Refs to DOM Elements
```javascript
<input ref={inputRef} />
```
- Use the `ref` attribute to attach the ref to a DOM element
- After rendering, `inputRef.current` will contain the actual DOM element
- You can then access all DOM properties and methods

### 4. Accessing DOM Elements
Once attached, you can access the DOM element through `.current`:

**Focus an input:**
```javascript
inputRef.current.focus();
```

**Change styles:**
```javascript
inputRef.current.style.backgroundColor = "yellow";
```

**Access any DOM property or method:**
```javascript
inputRef.current.value
inputRef.current.style
inputRef.current.classList
```

### 5. useRef vs useState
**useState:**
- Triggers re-render when value changes
- Use for data that affects the UI
- Example: form inputs, counters, display data

**useRef:**
- Does NOT trigger re-render when value changes
- Use for accessing DOM elements
- Use for storing values that don't affect rendering
- Example: DOM manipulation, timers, previous values

### 6. Multiple Refs
This project demonstrates using multiple refs for different elements:
```javascript
const inputRef1 = useRef(null);
const inputRef2 = useRef(null);
const inputRef3 = useRef(null);
```
- Each ref manages a different input element
- Refs don't interfere with each other
- Can manipulate multiple elements independently

### 7. Practical Example: Input Focus and Styling

**Button 1 Handler:**
```javascript
function handleClick1(){
    inputRef1.current.focus();
    inputRef1.current.style.backgroundColor = "yellow";
    inputRef2.current.style.backgroundColor = "";
    inputRef3.current.style.backgroundColor = "";
}
```
- Focuses the first input
- Sets its background to yellow
- Clears other inputs' backgrounds
- Creates a visual indicator of which input is active

### 8. Common Use Cases for useRef
1. **Accessing DOM elements**: Focus, scroll, measure dimensions
2. **Storing mutable values**: Values that shouldn't trigger re-renders
3. **Keeping references**: Store previous state values
4. **Managing timers**: Store timer IDs (setInterval, setTimeout)
5. **Third-party library integration**: Pass DOM elements to libraries

### 9. Important Notes
- **Don't overuse refs**: Use state and props for most cases
- **Refs are for imperative code**: Direct DOM manipulation when declarative React isn't enough
- **Refs are undefined initially**: Check if `.current` exists before using
- **No re-renders**: Changing ref.current doesn't update the UI automatically

## Project Structure

- `App.jsx`: Main component that renders MyComponent
- `MyComponent.jsx`: Demonstrates useRef with three inputs and buttons

## How It Works

1. Three refs are created for three input fields
2. Each button's click handler:
   - Focuses its corresponding input
   - Sets its background to yellow
   - Clears the background of other inputs
3. Demonstrates direct DOM manipulation without state updates
4. Uses `useEffect` to log when component renders

## Key Concepts

- **useRef Hook**: Create references to DOM elements
- **ref Attribute**: Attach refs to JSX elements
- **.current Property**: Access the actual DOM element
- **DOM Manipulation**: Directly modify element properties
- **No Re-renders**: Ref changes don't trigger component updates
- **Focus Management**: Programmatically focus inputs
- **Style Manipulation**: Change CSS properties directly
- **Multiple References**: Manage multiple DOM elements independently

## When to Use useRef

✅ **Use useRef when you need to:**
- Access DOM elements for focus, scroll, or measurement
- Store mutable values that don't affect rendering
- Keep references to previous values
- Store timer or interval IDs

❌ **Don't use useRef when:**
- The value should trigger a re-render (use useState)
- You can achieve it with state and props
- React's declarative approach would work better
