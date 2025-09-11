## Usage Examples & Code Snippets

### 1. Basic Usage Example

Here's a simple example of how to use the `Button` component in your application:

```jsx
import React from 'react';
import Button from './components/Button'; // Assuming Button is one of the 12 components

function App() {
  return (
    <div>
      <h1>Welcome to My Application</h1>
      <Button label="Click Me" onClick={() => alert('Button clicked!')} />
    </div>
  );
}

export default App;
```

### 2. Common Use Cases

#### Form Submission

To handle form submission without page reloads, you can use the `Form` component along with state management:

```jsx
import React, { useState } from 'react';
import Form from './components/Form';

function ContactForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');

  const handleSubmit = (event) => {
    event.preventDefault();
    console.log(`Name: ${name}, Email: ${email}`);
    // Here you would typically send an AJAX request or update the server state
  };

  return (
    <Form onSubmit={handleSubmit}>
      <input type="text" value={name} onChange={(e) => setName(e.target.value)} placeholder="Your Name" required />
      <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} placeholder="Your Email" required />
      <button type="submit">Send Message</button>
    </Form>
  );
}
```

### 3. Code Snippets for Main Features

#### Alert Notification Component

A snippet showing how to create a reusable alert notification component using hooks:

```jsx
import React, { useState } from 'react';

const AlertNotification = ({ message }) => {
  const [showAlert, setShowAlert] = useState(true);

  const closeAlert = () => setShowAlert(false);

  if (!showAlert) return null;

  return (
    <div className="alert-notification">
      <p>{message}</p>
      <button onClick={closeAlert}>Close</button>
    </div>
  );
};
```

### 4. Integration Examples

#### Using Context for Theme Swapping

You might want to swap themes dynamically across your app. A common approach is to use React Context:

```jsx
import React, { createContext, useContext, useState } from 'react';

const ThemeContext = createContext();

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme: setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  return useContext(ThemeContext);
}
```

Then, wrap your entire app with `<ThemeProvider>` and access the current theme via `useTheme()` within any component that needs it.

### 5. Best Practices

- **Component Reusability**: Design your components to be as generic and reusable as possible. Avoid duplicating logic between components.
- **Prop Types**: Use PropTypes or TypeScript to enforce prop types and improve developer experience by catching errors early.
- **Accessibility**: Ensure all interactive elements are accessible, including proper ARIA roles, labels, and keyboard navigation support.
- **Testing**: Write tests for your components using testing libraries such as Jest and React Testing Library to ensure they behave as expected.
- **Styling**: Keep styling consistent and maintainable. Consider using CSS modules or styled-components for scoped stylesheets.

These examples should give you a good starting point for utilizing the provided components and integrating them into your React application effectively.