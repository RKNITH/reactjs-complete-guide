# ⚛️ React.js Complete Theory Guide with JavaScript

> A deep, comprehensive reference covering every major concept in React.js with working code examples.

---

## 📋 Table of Contents

1. [What is React?](#1-what-is-react)
2. [JSX – JavaScript XML](#2-jsx--javascript-xml)
3. [Components](#3-components)
4. [Props](#4-props)
5. [State & useState](#5-state--usestate)
6. [Event Handling](#6-event-handling)
7. [Conditional Rendering](#7-conditional-rendering)
8. [Lists & Keys](#8-lists--keys)
9. [Forms & Controlled Components](#9-forms--controlled-components)
10. [useEffect Hook](#10-useeffect-hook)
11. [useRef Hook](#11-useref-hook)
12. [useContext Hook](#12-usecontext-hook)
13. [useReducer Hook](#13-usereducer-hook)
14. [useMemo & useCallback](#14-usememo--usecallback)
15. [Custom Hooks](#15-custom-hooks)
16. [Component Lifecycle](#16-component-lifecycle)
17. [Error Boundaries](#17-error-boundaries)
18. [React Router (v6)](#18-react-router-v6)
19. [Context API vs Redux](#19-context-api-vs-redux)
20. [Performance Optimization](#20-performance-optimization)
21. [React Patterns](#21-react-patterns)
22. [Project Structure](#22-project-structure)

---

## 1. What is React?

React is a **declarative, component-based JavaScript library** built by Meta (Facebook) for building user interfaces. It uses a **Virtual DOM** to efficiently update the real DOM.

### Key Concepts
- **Virtual DOM**: A lightweight in-memory copy of the real DOM. React diffs it to minimize real DOM updates.
- **Unidirectional Data Flow**: Data flows from parent → child via props.
- **Declarative UI**: You describe *what* the UI should look like, React figures out *how* to update it.

```bash
# Create a new React app
npx create-react-app my-app
cd my-app
npm start

# OR with Vite (faster)
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

---

## 2. JSX – JavaScript XML

JSX is a syntax extension that looks like HTML but compiles to `React.createElement()` calls.

```jsx
// JSX
const element = <h1 className="title">Hello, World!</h1>;

// Compiles to:
const element = React.createElement('h1', { className: 'title' }, 'Hello, World!');
```

### JSX Rules

```jsx
// ✅ 1. Must return a single root element (or Fragment)
function App() {
  return (
    <>
      <h1>Title</h1>
      <p>Paragraph</p>
    </>
  );
}

// ✅ 2. Use className instead of class
const btn = <button className="btn-primary">Click</button>;

// ✅ 3. Self-closing tags must close
const img = <img src="logo.png" alt="Logo" />;

// ✅ 4. JavaScript expressions in curly braces {}
const name = "Ravi";
const greeting = <h1>Hello, {name}!</h1>;

// ✅ 5. Inline styles are objects
const style = { color: 'red', fontSize: '16px' };
const el = <p style={style}>Styled text</p>;

// ✅ 6. Ternary / logical operators
const isLoggedIn = true;
const ui = (
  <div>
    {isLoggedIn ? <p>Welcome back!</p> : <p>Please log in.</p>}
    {isLoggedIn && <button>Logout</button>}
  </div>
);
```

---

## 3. Components

Components are the building blocks of React apps. They are **reusable, independent pieces of UI**.

### Functional Components (Modern Standard)

```jsx
// Simple functional component
function Welcome(props) {
  return <h1>Hello, {props.name}!</h1>;
}

// Arrow function style
const Welcome = ({ name }) => <h1>Hello, {name}!</h1>;

// Usage
function App() {
  return (
    <div>
      <Welcome name="Ravi" />
      <Welcome name="Priya" />
    </div>
  );
}
```

### Class Components (Legacy)

```jsx
import React, { Component } from 'react';

class Welcome extends Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}
```

### Component Composition

```jsx
// Breaking UI into small, composed components
function Avatar({ user }) {
  return <img src={user.avatar} alt={user.name} className="avatar" />;
}

function UserInfo({ user }) {
  return (
    <div className="user-info">
      <Avatar user={user} />
      <span>{user.name}</span>
    </div>
  );
}

function Comment({ author, text, date }) {
  return (
    <div className="comment">
      <UserInfo user={author} />
      <p className="comment-text">{text}</p>
      <span className="comment-date">{date}</span>
    </div>
  );
}
```

---

## 4. Props

Props (Properties) are **read-only** inputs passed from parent to child components.

```jsx
// Passing different types of props
function ProductCard({ name, price, inStock, tags, onBuy }) {
  return (
    <div className="card">
      <h2>{name}</h2>
      <p>₹{price}</p>
      <p>{inStock ? "In Stock ✅" : "Out of Stock ❌"}</p>
      <ul>
        {tags.map(tag => <li key={tag}>{tag}</li>)}
      </ul>
      <button onClick={onBuy} disabled={!inStock}>
        Buy Now
      </button>
    </div>
  );
}

// Usage
function App() {
  const handleBuy = () => alert("Item added to cart!");

  return (
    <ProductCard
      name="Laptop"
      price={49999}
      inStock={true}
      tags={["electronics", "computers"]}
      onBuy={handleBuy}
    />
  );
}
```

### Default Props

```jsx
function Button({ label = "Click Me", color = "blue", size = "md" }) {
  return (
    <button style={{ backgroundColor: color }} className={`btn btn-${size}`}>
      {label}
    </button>
  );
}

// Or with defaultProps (class components)
Button.defaultProps = {
  label: "Click Me",
  color: "blue",
};
```

### children Prop

```jsx
// Card component that wraps any content
function Card({ title, children }) {
  return (
    <div className="card">
      <h3 className="card-title">{title}</h3>
      <div className="card-body">{children}</div>
    </div>
  );
}

// Usage — anything between tags becomes children
function App() {
  return (
    <Card title="My Profile">
      <p>Name: Ravi Kumar</p>
      <p>City: Muzaffarpur</p>
      <button>Edit Profile</button>
    </Card>
  );
}
```

### Prop Spreading

```jsx
// Spread operator to forward props
function Input({ label, ...inputProps }) {
  return (
    <div>
      <label>{label}</label>
      <input {...inputProps} />
    </div>
  );
}

// Usage
<Input label="Email" type="email" placeholder="you@example.com" required />
```

---

## 5. State & useState

State is **mutable data** owned by a component. When state changes, React re-renders the component.

```jsx
import { useState } from 'react';

// Basic counter
function Counter() {
  const [count, setCount] = useState(0); // [state, setter]

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
      <button onClick={() => setCount(count - 1)}>-</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

### Functional Updates (for async safety)

```jsx
// ❌ BAD — may use stale value
setCount(count + 1);
setCount(count + 1); // Both see the same old count!

// ✅ GOOD — functional update always uses latest value
setCount(prev => prev + 1);
setCount(prev => prev + 1); // Works correctly
```

### Object State

```jsx
function ProfileForm() {
  const [user, setUser] = useState({
    name: '',
    email: '',
    age: 0
  });

  // MUST spread old state — React replaces, doesn't merge objects
  const handleChange = (e) => {
    setUser(prev => ({
      ...prev,
      [e.target.name]: e.target.value
    }));
  };

  return (
    <form>
      <input name="name" value={user.name} onChange={handleChange} placeholder="Name" />
      <input name="email" value={user.email} onChange={handleChange} placeholder="Email" />
      <input name="age" value={user.age} onChange={handleChange} type="number" />
      <pre>{JSON.stringify(user, null, 2)}</pre>
    </form>
  );
}
```

### Array State

```jsx
function TodoList() {
  const [todos, setTodos] = useState([]);
  const [input, setInput] = useState('');

  const addTodo = () => {
    if (!input.trim()) return;
    setTodos(prev => [...prev, { id: Date.now(), text: input, done: false }]);
    setInput('');
  };

  const toggleTodo = (id) => {
    setTodos(prev =>
      prev.map(todo => todo.id === id ? { ...todo, done: !todo.done } : todo)
    );
  };

  const deleteTodo = (id) => {
    setTodos(prev => prev.filter(todo => todo.id !== id));
  };

  return (
    <div>
      <input value={input} onChange={e => setInput(e.target.value)} placeholder="New todo..." />
      <button onClick={addTodo}>Add</button>
      <ul>
        {todos.map(todo => (
          <li key={todo.id} style={{ textDecoration: todo.done ? 'line-through' : 'none' }}>
            {todo.text}
            <button onClick={() => toggleTodo(todo.id)}>✓</button>
            <button onClick={() => deleteTodo(todo.id)}>✗</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## 6. Event Handling

React uses synthetic events that wrap native browser events.

```jsx
function EventExamples() {
  // Click
  const handleClick = (e) => {
    console.log('clicked!', e.target);
  };

  // Input change
  const handleChange = (e) => {
    console.log(e.target.value);
  };

  // Form submit
  const handleSubmit = (e) => {
    e.preventDefault(); // prevent page reload
    console.log('submitted!');
  };

  // Keyboard
  const handleKeyDown = (e) => {
    if (e.key === 'Enter') console.log('Enter pressed!');
    if (e.ctrlKey && e.key === 's') {
      e.preventDefault();
      console.log('Ctrl+S pressed!');
    }
  };

  // Mouse events
  const handleMouseEnter = () => console.log('hovered!');

  return (
    <div>
      <button onClick={handleClick}>Click Me</button>
      <input onChange={handleChange} onKeyDown={handleKeyDown} />
      <form onSubmit={handleSubmit}>
        <button type="submit">Submit</button>
      </form>
      <div onMouseEnter={handleMouseEnter}>Hover me</div>
    </div>
  );
}

// Passing extra data to handlers
function ItemList({ items }) {
  const handleDelete = (id, e) => {
    e.stopPropagation(); // stop event bubbling
    console.log('Delete item:', id);
  };

  return (
    <ul>
      {items.map(item => (
        <li key={item.id}>
          {item.name}
          <button onClick={(e) => handleDelete(item.id, e)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

---

## 7. Conditional Rendering

```jsx
function Dashboard({ user, isLoading, error }) {
  // 1. Early return
  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  if (!user) return null; // render nothing

  // 2. Ternary
  return (
    <div>
      <h1>{user.isAdmin ? "Admin Dashboard" : "User Dashboard"}</h1>

      {/* 3. Logical AND */}
      {user.notifications.length > 0 && (
        <span className="badge">{user.notifications.length}</span>
      )}

      {/* 4. Logical OR for fallback */}
      <p>{user.bio || "No bio provided"}</p>

      {/* 5. Nested ternary (use sparingly) */}
      <span className={
        user.status === 'online' ? 'green' :
        user.status === 'away' ? 'yellow' : 'red'
      }>
        {user.status}
      </span>
    </div>
  );
}
```

---

## 8. Lists & Keys

```jsx
// Keys must be UNIQUE and STABLE (not array index if list can change)
function StudentList({ students }) {
  return (
    <table>
      <thead>
        <tr><th>Name</th><th>Grade</th><th>Score</th></tr>
      </thead>
      <tbody>
        {students.map(student => (
          <tr key={student.id}>
            <td>{student.name}</td>
            <td>{student.grade}</td>
            <td>{student.score}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}

// Nested lists
function GroupedList({ groups }) {
  return (
    <div>
      {groups.map(group => (
        <div key={group.id}>
          <h3>{group.name}</h3>
          <ul>
            {group.members.map(member => (
              <li key={member.id}>{member.name}</li>
            ))}
          </ul>
        </div>
      ))}
    </div>
  );
}

// ❌ Avoid using array index as key when list can reorder/filter
{items.map((item, index) => <li key={index}>{item}</li>)} // BAD

// ✅ Use unique, stable IDs
{items.map(item => <li key={item.id}>{item.name}</li>)} // GOOD
```

---

## 9. Forms & Controlled Components

```jsx
import { useState } from 'react';

// Fully controlled form
function RegistrationForm() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    role: 'user',
    newsletter: false,
    country: 'IN'
  });
  const [errors, setErrors] = useState({});

  const validate = () => {
    const newErrors = {};
    if (!formData.username) newErrors.username = "Username required";
    if (!formData.email.includes('@')) newErrors.email = "Invalid email";
    if (formData.password.length < 6) newErrors.password = "Min 6 characters";
    return newErrors;
  };

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const validationErrors = validate();
    if (Object.keys(validationErrors).length > 0) {
      setErrors(validationErrors);
      return;
    }
    console.log('Form submitted:', formData);
    // API call here
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <input
          name="username"
          value={formData.username}
          onChange={handleChange}
          placeholder="Username"
        />
        {errors.username && <span className="error">{errors.username}</span>}
      </div>

      <div>
        <input
          name="email"
          type="email"
          value={formData.email}
          onChange={handleChange}
          placeholder="Email"
        />
        {errors.email && <span className="error">{errors.email}</span>}
      </div>

      <div>
        <input
          name="password"
          type="password"
          value={formData.password}
          onChange={handleChange}
          placeholder="Password"
        />
        {errors.password && <span className="error">{errors.password}</span>}
      </div>

      {/* Select */}
      <select name="role" value={formData.role} onChange={handleChange}>
        <option value="user">User</option>
        <option value="admin">Admin</option>
        <option value="moderator">Moderator</option>
      </select>

      {/* Checkbox */}
      <label>
        <input
          name="newsletter"
          type="checkbox"
          checked={formData.newsletter}
          onChange={handleChange}
        />
        Subscribe to newsletter
      </label>

      <button type="submit">Register</button>
    </form>
  );
}
```

---

## 10. useEffect Hook

`useEffect` runs **side effects** after render: API calls, subscriptions, timers, DOM manipulation.

```jsx
import { useState, useEffect } from 'react';

// Dependency array controls when effect runs:
// []       → runs once after first render (componentDidMount)
// [dep]    → runs when dep changes
// no array → runs after EVERY render (careful!)

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // Fetch user when userId changes
  useEffect(() => {
    setLoading(true);
    setError(null);

    const controller = new AbortController(); // cleanup for fetch

    fetch(`https://jsonplaceholder.typicode.com/users/${userId}`, {
      signal: controller.signal
    })
      .then(res => {
        if (!res.ok) throw new Error('User not found');
        return res.json();
      })
      .then(data => {
        setUser(data);
        setLoading(false);
      })
      .catch(err => {
        if (err.name !== 'AbortError') {
          setError(err.message);
          setLoading(false);
        }
      });

    // Cleanup: abort fetch if userId changes or component unmounts
    return () => controller.abort();
  }, [userId]); // re-run when userId changes

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;
  if (!user) return null;

  return <div><h2>{user.name}</h2><p>{user.email}</p></div>;
}

// Timer example with cleanup
function Timer() {
  const [seconds, setSeconds] = useState(0);
  const [running, setRunning] = useState(false);

  useEffect(() => {
    if (!running) return;

    const interval = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);

    return () => clearInterval(interval); // cleanup on stop or unmount

  }, [running]); // restart interval when running changes

  return (
    <div>
      <p>Time: {seconds}s</p>
      <button onClick={() => setRunning(r => !r)}>
        {running ? 'Pause' : 'Start'}
      </button>
      <button onClick={() => { setRunning(false); setSeconds(0); }}>Reset</button>
    </div>
  );
}

// Event listener example
function WindowSize() {
  const [size, setSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight
  });

  useEffect(() => {
    const handleResize = () => setSize({
      width: window.innerWidth,
      height: window.innerHeight
    });

    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize); // cleanup
  }, []); // empty array = only run once

  return <p>{size.width} x {size.height}</p>;
}
```

---

## 11. useRef Hook

`useRef` gives you a **mutable ref object** that persists across renders without causing re-renders.

```jsx
import { useRef, useState, useEffect } from 'react';

// 1. Accessing DOM elements directly
function AutoFocusInput() {
  const inputRef = useRef(null);

  useEffect(() => {
    inputRef.current.focus(); // focus on mount
  }, []);

  return <input ref={inputRef} placeholder="Auto-focused!" />;
}

// 2. Storing previous value
function PreviousValue({ value }) {
  const prevRef = useRef();

  useEffect(() => {
    prevRef.current = value; // update AFTER render
  });

  return (
    <p>Current: {value} | Previous: {prevRef.current}</p>
  );
}

// 3. Storing mutable value without re-render (e.g., timer ID)
function StopwatchWithRef() {
  const [elapsed, setElapsed] = useState(0);
  const intervalRef = useRef(null);
  const startTimeRef = useRef(null);

  const start = () => {
    startTimeRef.current = Date.now() - elapsed;
    intervalRef.current = setInterval(() => {
      setElapsed(Date.now() - startTimeRef.current);
    }, 10);
  };

  const stop = () => clearInterval(intervalRef.current);
  const reset = () => {
    stop();
    setElapsed(0);
  };

  return (
    <div>
      <p>{(elapsed / 1000).toFixed(2)}s</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}

// 4. Forwarding refs to child components
import { forwardRef } from 'react';

const FancyInput = forwardRef(function FancyInput({ label, ...props }, ref) {
  return (
    <div>
      <label>{label}</label>
      <input ref={ref} {...props} />
    </div>
  );
});

function Parent() {
  const inputRef = useRef();
  return (
    <>
      <FancyInput label="Name" ref={inputRef} />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
    </>
  );
}
```

---

## 12. useContext Hook

Context lets you pass data **deep in the component tree** without prop drilling.

```jsx
import { createContext, useContext, useState } from 'react';

// 1. Create context
const ThemeContext = createContext('light');
const AuthContext = createContext(null);

// 2. Provider wraps the tree
function App() {
  const [theme, setTheme] = useState('light');
  const [user, setUser] = useState({ name: 'Ravi', role: 'admin' });

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <AuthContext.Provider value={{ user, setUser }}>
        <Layout />
      </AuthContext.Provider>
    </ThemeContext.Provider>
  );
}

// 3. Consume context anywhere in the tree
function Navbar() {
  const { user } = useContext(AuthContext);
  const { theme, setTheme } = useContext(ThemeContext);

  return (
    <nav className={`navbar navbar-${theme}`}>
      <span>Welcome, {user.name}</span>
      <button onClick={() => setTheme(t => t === 'light' ? 'dark' : 'light')}>
        Toggle Theme
      </button>
    </nav>
  );
}

// Best practice: create a custom hook for each context
function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be inside ThemeProvider');
  return context;
}

function useAuth() {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be inside AuthProvider');
  return context;
}
```

---

## 13. useReducer Hook

`useReducer` manages **complex state logic** — like Redux but local to a component.

```jsx
import { useReducer } from 'react';

// State shape
const initialState = {
  items: [],
  total: 0,
  discount: 0,
};

// Reducer: pure function (state, action) => newState
function cartReducer(state, action) {
  switch (action.type) {
    case 'ADD_ITEM': {
      const existing = state.items.find(i => i.id === action.payload.id);
      const items = existing
        ? state.items.map(i => i.id === action.payload.id
            ? { ...i, qty: i.qty + 1 }
            : i)
        : [...state.items, { ...action.payload, qty: 1 }];
      return {
        ...state,
        items,
        total: items.reduce((sum, i) => sum + i.price * i.qty, 0)
      };
    }

    case 'REMOVE_ITEM': {
      const items = state.items.filter(i => i.id !== action.payload);
      return {
        ...state,
        items,
        total: items.reduce((sum, i) => sum + i.price * i.qty, 0)
      };
    }

    case 'APPLY_DISCOUNT':
      return { ...state, discount: action.payload };

    case 'CLEAR_CART':
      return initialState;

    default:
      return state;
  }
}

function ShoppingCart() {
  const [state, dispatch] = useReducer(cartReducer, initialState);

  const addItem = (product) => dispatch({ type: 'ADD_ITEM', payload: product });
  const removeItem = (id) => dispatch({ type: 'REMOVE_ITEM', payload: id });
  const applyDiscount = (pct) => dispatch({ type: 'APPLY_DISCOUNT', payload: pct });
  const clearCart = () => dispatch({ type: 'CLEAR_CART' });

  const finalTotal = state.total * (1 - state.discount / 100);

  return (
    <div>
      <h2>Cart ({state.items.length} items)</h2>
      {state.items.map(item => (
        <div key={item.id}>
          <span>{item.name} x {item.qty} = ₹{item.price * item.qty}</span>
          <button onClick={() => removeItem(item.id)}>Remove</button>
        </div>
      ))}
      <p>Total: ₹{finalTotal.toFixed(2)}</p>
      <button onClick={() => applyDiscount(10)}>Apply 10% off</button>
      <button onClick={clearCart}>Clear Cart</button>
      <button onClick={() => addItem({ id: 1, name: 'Pen', price: 20 })}>Add Pen</button>
    </div>
  );
}
```

---

## 14. useMemo & useCallback

These hooks **memoize** values and functions to avoid unnecessary recomputation/re-renders.

```jsx
import { useState, useMemo, useCallback, memo } from 'react';

// useMemo — caches a computed VALUE
function ProductList({ products, searchTerm, minPrice }) {
  // Only recomputes when products, searchTerm, or minPrice change
  const filteredProducts = useMemo(() => {
    console.log('Filtering...'); // will only run when deps change
    return products
      .filter(p => p.name.toLowerCase().includes(searchTerm.toLowerCase()))
      .filter(p => p.price >= minPrice)
      .sort((a, b) => a.price - b.price);
  }, [products, searchTerm, minPrice]);

  return (
    <ul>
      {filteredProducts.map(p => (
        <li key={p.id}>{p.name} — ₹{p.price}</li>
      ))}
    </ul>
  );
}

// useCallback — caches a FUNCTION reference
// Needed when passing callbacks to memoized child components
const ProductItem = memo(function ProductItem({ product, onAddToCart }) {
  console.log('ProductItem rendered:', product.name);
  return (
    <div>
      <span>{product.name}</span>
      <button onClick={() => onAddToCart(product.id)}>Add to Cart</button>
    </div>
  );
});

function ProductPage({ products }) {
  const [cart, setCart] = useState([]);

  // Without useCallback: new function reference on every render → all ProductItems re-render
  // With useCallback: same function reference → ProductItems don't re-render unnecessarily
  const handleAddToCart = useCallback((id) => {
    setCart(prev => [...prev, id]);
  }, []); // empty deps: function never changes

  return (
    <div>
      {products.map(p => (
        <ProductItem key={p.id} product={p} onAddToCart={handleAddToCart} />
      ))}
    </div>
  );
}
```

---

## 15. Custom Hooks

Custom hooks let you **extract and reuse stateful logic** between components.

```jsx
import { useState, useEffect, useCallback } from 'react';

// 1. useFetch — reusable data fetching
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    if (!url) return;
    const controller = new AbortController();
    setLoading(true);

    fetch(url, { signal: controller.signal })
      .then(res => res.json())
      .then(data => { setData(data); setLoading(false); })
      .catch(err => {
        if (err.name !== 'AbortError') {
          setError(err.message);
          setLoading(false);
        }
      });

    return () => controller.abort();
  }, [url]);

  return { data, loading, error };
}

// 2. useLocalStorage — sync state with localStorage
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const item = localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch {
      return initialValue;
    }
  });

  const setStoredValue = (newValue) => {
    const valueToStore = newValue instanceof Function ? newValue(value) : newValue;
    setValue(valueToStore);
    localStorage.setItem(key, JSON.stringify(valueToStore));
  };

  return [value, setStoredValue];
}

// 3. useDebounce — delay state updates (useful for search)
function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debounced;
}

// 4. useToggle — simple boolean toggle
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue(v => !v), []);
  const setTrue = useCallback(() => setValue(true), []);
  const setFalse = useCallback(() => setValue(false), []);
  return [value, toggle, setTrue, setFalse];
}

// Usage of custom hooks
function SearchPage() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 500);
  const { data, loading, error } = useFetch(
    debouncedQuery
      ? `https://jsonplaceholder.typicode.com/posts?title=${debouncedQuery}`
      : null
  );
  const [isDarkMode, toggleDark] = useToggle(false);
  const [savedSearches, setSavedSearches] = useLocalStorage('searches', []);

  return (
    <div className={isDarkMode ? 'dark' : ''}>
      <button onClick={toggleDark}>Toggle Dark Mode</button>
      <input
        value={query}
        onChange={e => setQuery(e.target.value)}
        placeholder="Search posts..."
      />
      {loading && <p>Searching...</p>}
      {error && <p>Error: {error}</p>}
      {data?.map(post => <p key={post.id}>{post.title}</p>)}
    </div>
  );
}
```

---

## 16. Component Lifecycle

Understanding the React component lifecycle for functional and class components.

```
Functional Component Lifecycle (with hooks):

  MOUNT:
  1. Component function runs → JSX returned
  2. DOM updated
  3. useEffect(() => {...}, []) runs  ← "componentDidMount"

  UPDATE (state/props change):
  1. Component function runs again
  2. DOM updated (only changed parts)
  3. useEffect cleanup from previous render runs
  4. useEffect(() => {...}, [dep]) runs  ← "componentDidUpdate"

  UNMOUNT:
  5. useEffect cleanup function runs  ← "componentWillUnmount"
```

```jsx
function LifecycleDemo({ id }) {
  const [count, setCount] = useState(0);

  // componentDidMount equivalent
  useEffect(() => {
    console.log('Component mounted');
    return () => console.log('Component unmounted');
  }, []);

  // componentDidUpdate for `id` changes
  useEffect(() => {
    console.log('id changed to:', id);
  }, [id]);

  // Runs after every render
  useEffect(() => {
    document.title = `Count: ${count}`;
  }); // no dependency array!

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
    </div>
  );
}
```

---

## 17. Error Boundaries

Catch JavaScript errors anywhere in a component tree (class component only for now).

```jsx
import React from 'react';

class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null, errorInfo: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo);
    // Log to error tracking service (Sentry, etc.)
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-boundary">
          <h2>Something went wrong 😞</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false, error: null })}>
            Try Again
          </button>
        </div>
      );
    }
    return this.props.children;
  }
}

// Usage: wrap risky components
function App() {
  return (
    <ErrorBoundary>
      <UserDashboard />
    </ErrorBoundary>
  );
}

// Buggy component (for demo)
function BuggyCounter() {
  const [count, setCount] = useState(0);
  if (count === 3) throw new Error('Crashed at 3!');
  return <button onClick={() => setCount(c => c + 1)}>Count: {count}</button>;
}
```

---

## 18. React Router (v6)

```bash
npm install react-router-dom
```

```jsx
import { BrowserRouter, Routes, Route, Link, NavLink,
         Navigate, Outlet, useParams, useNavigate,
         useLocation, useSearchParams } from 'react-router-dom';

// App with routing
function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Home />} />
          <Route path="about" element={<About />} />
          <Route path="users" element={<Users />} />
          <Route path="users/:id" element={<UserDetail />} />
          <Route path="dashboard" element={<PrivateRoute><Dashboard /></PrivateRoute>} />
          <Route path="*" element={<NotFound />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

// Layout with navigation
function Layout() {
  return (
    <div>
      <nav>
        <NavLink to="/" end className={({ isActive }) => isActive ? 'active' : ''}>
          Home
        </NavLink>
        <NavLink to="/about">About</NavLink>
        <NavLink to="/users">Users</NavLink>
      </nav>
      <main>
        <Outlet /> {/* renders matched child route */}
      </main>
    </div>
  );
}

// URL params
function UserDetail() {
  const { id } = useParams();
  const navigate = useNavigate();
  const location = useLocation();

  return (
    <div>
      <h2>User ID: {id}</h2>
      <p>Current path: {location.pathname}</p>
      <button onClick={() => navigate(-1)}>Back</button>
      <button onClick={() => navigate('/users')}>All Users</button>
      <button onClick={() => navigate(`/users/${parseInt(id) + 1}`)}>Next User</button>
    </div>
  );
}

// Search params
function Users() {
  const [searchParams, setSearchParams] = useSearchParams();
  const page = parseInt(searchParams.get('page') || '1');
  const filter = searchParams.get('filter') || '';

  return (
    <div>
      <input
        value={filter}
        onChange={e => setSearchParams({ filter: e.target.value, page: '1' })}
        placeholder="Filter users..."
      />
      <p>Page: {page}</p>
      <button onClick={() => setSearchParams({ filter, page: String(page + 1) })}>
        Next Page
      </button>
    </div>
  );
}

// Protected route
function PrivateRoute({ children }) {
  const isAuthenticated = Boolean(localStorage.getItem('token'));
  return isAuthenticated ? children : <Navigate to="/login" replace />;
}
```

---

## 19. Context API vs Redux

### When to use Context API
- Small to medium apps
- Theme, locale, auth state
- Simple global state without complex updates

### When to use Redux Toolkit
- Large apps with complex state
- Many components need the same data
- Complex update logic, middleware, devtools

```jsx
// Redux Toolkit example
import { createSlice, configureStore } from '@reduxjs/toolkit';
import { Provider, useSelector, useDispatch } from 'react-redux';

// Slice = reducer + actions
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0, step: 1 },
  reducers: {
    increment: (state) => { state.value += state.step; },
    decrement: (state) => { state.value -= state.step; },
    setStep: (state, action) => { state.step = action.payload; },
    reset: (state) => { state.value = 0; },
  }
});

export const { increment, decrement, setStep, reset } = counterSlice.actions;

// Store
const store = configureStore({ reducer: { counter: counterSlice.reducer } });

// Component
function Counter() {
  const { value, step } = useSelector(state => state.counter);
  const dispatch = useDispatch();

  return (
    <div>
      <h1>{value}</h1>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
      <button onClick={() => dispatch(reset())}>Reset</button>
      <input
        type="number"
        value={step}
        onChange={e => dispatch(setStep(Number(e.target.value)))}
      />
    </div>
  );
}

// Root
function Root() {
  return (
    <Provider store={store}>
      <Counter />
    </Provider>
  );
}
```

---

## 20. Performance Optimization

```jsx
import { memo, useMemo, useCallback, lazy, Suspense } from 'react';

// 1. React.memo — skip re-render if props unchanged
const ExpensiveCard = memo(function ExpensiveCard({ data, onUpdate }) {
  console.log('Rendering card:', data.id);
  return <div>{data.title}</div>;
});

// 2. Code splitting with lazy + Suspense
const HeavyComponent = lazy(() => import('./HeavyComponent'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <HeavyComponent />
    </Suspense>
  );
}

// 3. Virtualization for long lists (react-window)
// npm install react-window
import { FixedSizeList } from 'react-window';

function VirtualList({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>{items[index].name}</div>
  );

  return (
    <FixedSizeList height={400} width="100%" itemCount={items.length} itemSize={50}>
      {Row}
    </FixedSizeList>
  );
}

// 4. Avoid anonymous functions in render
// ❌ BAD — new function every render
<button onClick={() => handleClick(id)}>Click</button>

// ✅ BETTER — wrap with useCallback if passing to memoized child
const handleClickItem = useCallback(() => handleClick(id), [id, handleClick]);
<button onClick={handleClickItem}>Click</button>

// 5. Batch state updates (automatic in React 18+)
// In React 18, all state updates inside async callbacks are also batched
import { flushSync } from 'react-dom';

// Force synchronous update (rarely needed)
flushSync(() => {
  setCount(c => c + 1);
});
// DOM is updated here immediately
```

---

## 21. React Patterns

### Compound Components

```jsx
// Tabs implemented as compound components
function Tabs({ children, defaultTab }) {
  const [activeTab, setActiveTab] = useState(defaultTab);

  return (
    <TabContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabContext.Provider>
  );
}

Tabs.List = function TabList({ children }) {
  return <div className="tab-list">{children}</div>;
};

Tabs.Tab = function Tab({ id, children }) {
  const { activeTab, setActiveTab } = useContext(TabContext);
  return (
    <button
      className={activeTab === id ? 'active' : ''}
      onClick={() => setActiveTab(id)}
    >
      {children}
    </button>
  );
};

Tabs.Panel = function TabPanel({ id, children }) {
  const { activeTab } = useContext(TabContext);
  return activeTab === id ? <div className="tab-panel">{children}</div> : null;
};

// Usage
<Tabs defaultTab="profile">
  <Tabs.List>
    <Tabs.Tab id="profile">Profile</Tabs.Tab>
    <Tabs.Tab id="settings">Settings</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel id="profile"><ProfileContent /></Tabs.Panel>
  <Tabs.Panel id="settings"><SettingsContent /></Tabs.Panel>
</Tabs>
```

### Render Props

```jsx
// Mouse tracker using render props
function MouseTracker({ render }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });

  return (
    <div
      style={{ height: '300px', border: '1px solid gray' }}
      onMouseMove={e => setPos({ x: e.clientX, y: e.clientY })}
    >
      {render(pos)}
    </div>
  );
}

// Usage
<MouseTracker render={({ x, y }) => (
  <p>Mouse at ({x}, {y})</p>
)} />
```

### Higher-Order Components (HOC)

```jsx
// withAuth HOC — adds authentication check
function withAuth(WrappedComponent) {
  return function AuthenticatedComponent(props) {
    const { user } = useContext(AuthContext);
    if (!user) return <Navigate to="/login" />;
    return <WrappedComponent {...props} user={user} />;
  };
}

// Usage
const ProtectedDashboard = withAuth(Dashboard);
```

---

## 22. Project Structure

```
my-react-app/
├── public/
│   └── index.html
├── src/
│   ├── assets/           # images, fonts, icons
│   ├── components/       # reusable UI components
│   │   ├── Button/
│   │   │   ├── Button.jsx
│   │   │   ├── Button.module.css
│   │   │   └── index.js
│   │   └── Modal/
│   ├── pages/            # route-level components
│   │   ├── Home.jsx
│   │   ├── About.jsx
│   │   └── Dashboard.jsx
│   ├── hooks/            # custom hooks
│   │   ├── useFetch.js
│   │   ├── useDebounce.js
│   │   └── useLocalStorage.js
│   ├── context/          # context providers
│   │   ├── AuthContext.jsx
│   │   └── ThemeContext.jsx
│   ├── store/            # Redux store (if used)
│   │   ├── index.js
│   │   └── slices/
│   ├── services/         # API calls
│   │   └── api.js
│   ├── utils/            # helper functions
│   │   └── formatters.js
│   ├── App.jsx
│   └── main.jsx
├── package.json
└── vite.config.js
```

---

## 🧰 Essential React Ecosystem

| Category | Library | Purpose |
|----------|---------|---------|
| **Routing** | react-router-dom | Client-side routing |
| **State** | @reduxjs/toolkit | Complex global state |
| **Forms** | react-hook-form | Performant forms |
| **Data Fetching** | @tanstack/react-query | Server state, caching |
| **Styling** | tailwindcss | Utility-first CSS |
| **Animation** | framer-motion | Smooth animations |
| **Testing** | @testing-library/react | Component testing |
| **Build** | vite | Fast bundler |

---

## ⚡ Quick Reference

```jsx
// Hooks Summary
useState(init)          // Local state
useEffect(fn, deps)     // Side effects
useRef(init)            // DOM refs / mutable values
useContext(ctx)         // Consume context
useReducer(fn, init)    // Complex state
useMemo(() => val, deps)    // Memoize value
useCallback(() => fn, deps) // Memoize function

// Key Rules (Rules of Hooks)
// 1. Only call hooks at the TOP LEVEL (not inside if/loops/nested functions)
// 2. Only call hooks in REACT FUNCTIONS (components or custom hooks)

// Common Pitfalls
// ❌ Mutating state directly:  state.count = 1
// ✅ Replace state:            setCount(1)

// ❌ Missing cleanup in useEffect
// ✅ Return cleanup function from useEffect

// ❌ Infinite loops in useEffect
// ✅ Correct dependencies in deps array

// ❌ Keys as array indexes when list can change
// ✅ Keys as unique stable IDs
```

---

## 📚 Resources

- [React Official Docs](https://react.dev) — The best reference
- [React Router Docs](https://reactrouter.com)
- [Redux Toolkit Docs](https://redux-toolkit.js.org)
- [TanStack Query](https://tanstack.com/query)
- [Vite](https://vitejs.dev)

---

