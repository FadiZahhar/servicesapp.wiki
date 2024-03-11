To adapt the global confirmation dialog context solution to TypeScript for a Next.js or React application, you'll define types for your context and implement the context provider and hook in TypeScript. This approach provides type safety and integrates seamlessly with TypeScript-based projects.

### Step 1: Define the Context and Provider in TypeScript

Create a `ConfirmDialogContext.tsx` file to define your context, types, and provider.

```tsx
// ConfirmDialogContext.tsx
import React, { createContext, useContext, ReactNode, useState, useCallback } from 'react';

interface ConfirmDialogContextType {
  requestConfirm: (message: string, onConfirm: () => void) => void;
}

const ConfirmDialogContext = createContext<ConfirmDialogContextType | undefined>(undefined);

interface ConfirmDialogProviderProps {
  children: ReactNode;
}

export const ConfirmDialogProvider: React.FC<ConfirmDialogProviderProps> = ({ children }) => {
  const [isOpen, setIsOpen] = useState<boolean>(false);
  const [message, setMessage] = useState<string>('');
  const [onConfirmCallback, setOnConfirmCallback] = useState<() => void>(() => () => {});

  const requestConfirm = useCallback((message: string, onConfirm: () => void) => {
    setMessage(message);
    setOnConfirmCallback(() => onConfirm);
    setIsOpen(true);
  }, []);

  const handleClose = useCallback(() => setIsOpen(false), []);
  const handleConfirm = useCallback(() => {
    onConfirmCallback();
    handleClose();
  }, [onConfirmCallback, handleClose]);

  return (
    <ConfirmDialogContext.Provider value={{ requestConfirm }}>
      {children}
      {isOpen && (
        <div className="modal">
          <p>{message}</p>
          <button onClick={handleConfirm}>Yes</button>
          <button onClick={handleClose}>No</button>
        </div>
      )}
    </ConfirmDialogContext.Provider>
  );
};

// Hook to use the confirm dialog context
export const useConfirmDialog = (): ConfirmDialogContextType => {
  const context = useContext(ConfirmDialogContext);
  if (context === undefined) {
    throw new Error('useConfirmDialog must be used within a ConfirmDialogProvider');
  }
  return context;
};
```

### Step 2: Wrap Your Application with the `ConfirmDialogProvider`

In your `_app.tsx` or the main component file, wrap your application's component tree with the `ConfirmDialogProvider` to make the context available throughout the app.

```tsx
// pages/_app.tsx or App.tsx
import { ConfirmDialogProvider } from '../context/ConfirmDialogContext'; // Adjust the import path as necessary

function MyApp({ Component, pageProps }) {
  return (
    <ConfirmDialogProvider>
      <Component {...pageProps} />
    </ConfirmDialogProvider>
  );
}

export default MyApp;
```

### Step 3: Use the `useConfirmDialog` Hook in Your Components

Anywhere in your application, you can now use the `useConfirmDialog` hook to show the confirmation dialog.

```tsx
// SomeComponent.tsx
import React from 'react';
import { useConfirmDialog } from '../context/ConfirmDialogContext'; // Adjust the import path as necessary

const SomeComponent: React.FC = () => {
  const { requestConfirm } = useConfirmDialog();

  const handleDelete = () => {
    // Your delete logic here
    console.log("Item deleted.");
  };

  return (
    <div>
      <button onClick={() => requestConfirm('Are you sure you want to delete this item?', handleDelete)}>
        Delete Item
      </button>
    </div>
  );
};

export default SomeComponent;
```

### Step 4: Styling the Modal

Apply the same CSS styling as mentioned in the previous JSX example to style your confirmation modal. You can include these styles in your global stylesheet, a CSS module, or inline styles as per your project's styling approach.

This TypeScript implementation ensures type safety for your global confirmation dialog logic, making it easier to manage and use across your TypeScript-based React or Next.js application.

The final approach of using a global context, or the Context API, in a React or Next.js application is a powerful pattern for managing and sharing state across different components without the need to prop-drill (pass down props at every level). This summary explanation will cover the key concepts and advantages of using the global context approach:

### Key Concepts

1. **Context Creation**: The Context API allows you to create a global context object that can hold the state and provide a way to share this state with any component in your application. This is done using `React.createContext()`.

2. **Provider Component**: The context object includes a `Provider` component that wraps your application's component tree (or part of it) where the context should be accessible. This Provider component receives a `value` prop, which can be any data you want to make available to the components that consume the context.

3. **Consuming Context**: Components within the Provider's component tree can access the context's value in several ways:
   - The `useContext` hook, which allows functional components to subscribe to context changes.
   - The `Context.Consumer` component, a pattern used mainly in class components or specific scenarios in functional components.
   - Higher-order components (HOCs) that wrap another component to inject context as props.

4. **Updating Context**: While the Context API is not inherently built for managing complex state updates, you can integrate it with state management logic (using `useState`, `useReducer`, or external state management libraries) within your Provider to allow context consumers to trigger state updates.

### Advantages

- **Simplified State Sharing**: Easily share state across the entire app or within specific component trees, avoiding the complexity of passing props through multiple levels of components.
- **Reusable Logic**: Encapsulate and reuse stateful logic (e.g., authentication status, theme settings) across your application by placing it within a context provider.
- **Performance Optimization**: Optimize component re-renders by isolating state changes to the relevant parts of your component tree. Components that consume context only re-render when the context value changes.
- **Scalability**: As your application grows, managing global state via context keeps your component hierarchy clean and makes it easier to maintain and update state logic.

### Use Cases

- **Theme Switching**: Storing UI theme preferences (dark mode/light mode) in a global context allows any component to access and apply the current theme or toggle it.
- **User Authentication**: Holding user authentication status and user data in context enables protected routes and components to adapt based on the user's login status.
- **Localization**: Managing language preferences and providing localized strings through context makes it easier to build multi-language applications.

### Conclusion

The global context approach, facilitated by the Context API in React and Next.js, offers a streamlined way to manage and access global application state. By leveraging context, you can build more maintainable, scalable, and cleaner codebases, focusing on component composition and reusability. It's a powerful tool in the React developer's toolkit, especially when used judiciously in scenarios that benefit from shared state logic across many components.