To create a modular confirmation dialog in React (applicable to a Next.js project) using JSX without the context setup for simplicity, you can build a `ConfirmDialog` component that you can use directly in any component when needed. This approach offers more flexibility for one-off confirmations without setting up a global provider.


### Step 1: Define the `ConfirmDialog` Component in TSX

Create the `ConfirmDialog` component with TypeScript by defining a props interface.

```tsx
// ConfirmDialog.tsx
import React from 'react';

interface ConfirmDialogProps {
  isOpen: boolean;
  message: string;
  onConfirm: () => void;
  onCancel: () => void;
}

const ConfirmDialog: React.FC<ConfirmDialogProps> = ({ isOpen, message, onConfirm, onCancel }) => {
  if (!isOpen) return null;

  return (
    <div className="modal">
      <p>{message}</p>
      <button onClick={onConfirm}>Yes</button>
      <button onClick={onCancel}>No</button>
    </div>
  );
};

export default ConfirmDialog;
```

### Step 2: Use the `ConfirmDialog` in Another Component with TSX

Incorporate the `ConfirmDialog` into another component, such as `SomeComponent.tsx`, managing the dialog's state with TypeScript.

```tsx
// SomeComponent.tsx
import React, { useState } from 'react';
import ConfirmDialog from './ConfirmDialog';

const SomeComponent: React.FC = () => {
  const [isDialogOpen, setIsDialogOpen] = useState<boolean>(false);

  const handleDelete = () => {
    console.log("Record has been deleted."); // Implement delete logic here
    setIsDialogOpen(false); // Close the dialog
  };

  return (
    <div>
      <button onClick={() => setIsDialogOpen(true)}>Delete Record</button>
      <ConfirmDialog
        isOpen={isDialogOpen}
        message="Are you sure you want to delete this record?"
        onConfirm={handleDelete}
        onCancel={() => setIsDialogOpen(false)}
      />
    </div>
  );
};

export default SomeComponent;
```

### Step 3: Add Styles for the Dialog

Use the same CSS from the JSX example for styling the dialog. You can include these styles in your global stylesheet or use styled-components or similar libraries for scoped styles within your TSX component.

```css
/* styles.css */
.modal {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background-color: white;
  padding: 20px;
  z-index: 100;
  border: 1px solid #ccc;
  border-radius: 8px;
}
```

### Summary

By using TypeScript (TSX), you add type safety to your components, which helps catch errors during development and provides auto-completion and documentation within IDEs. This example demonstrates how to create a reusable confirmation dialog component in a TypeScript-based React or Next.js application, enhancing the maintainability and robustness of your project.