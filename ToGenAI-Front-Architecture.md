# Frontend Architecture Document for Generative AI

This document outlines the frontend architecture of the application, focusing on frameworks, code structure, and conventions relevant for generating new code within the application framework. The goal is to help a generative AI understand the architecture to efficiently extend the codebase.

## Overview

The application is built with **React** and **TypeScript**, bundled with **Vite** for fast development. Vite was chosen over other bundlers like Webpack due to its significantly faster hot module replacement (HMR) and build times, which improve developer productivity. We use **Shadcn UI** and **Radix UI** as component libraries, along with **Tailwind CSS** for styling. State management is handled via **React Context API**.

## Frameworks and Libraries

- **React**: The foundation for our component-based frontend.
- **TypeScript**: For type checking and improved code quality.
- **Vite**: For fast bundling and development server.
- **Shadcn UI & Radix UI**: Pre-built, accessible UI components.
- **Tailwind CSS**: Utility-first CSS framework for rapid styling.
- **React Router**: For client-side routing.

## Code Structure and Conventions

- **Components**: Located in `src/components/`. Each component has its own folder containing the `.tsx` file and accompanying styling if necessary. Styling files are typically placed alongside the component in the same folder for better modularity and maintainability.
- **Services**: API calls and business logic are kept in `src/services/`.
- **Context**: Shared state is managed via React Context API in `src/context/`. It is recommended to create a dedicated context for each major domain (e.g., `BookingContext`, `CustomerContext`, etc.). This approach improves modularity, maintainability, and ensures a clear separation of concerns.
- **Types**: All shared types and interfaces are defined in `src/types.ts` for easy access and maintenance.

## Coding Standards

- **TypeScript**: Used consistently throughout all files to ensure type safety.
- **Functional Components**: We use functional components with React Hooks.
- **Import Conventions**: Named imports and relative paths are preferred.
- **Styling**: Tailwind CSS classes are used directly in components.

## Best Practices for Generating Code

### Creating a New Component

1. Create a new folder in `src/components/` with the component's name.
2. Create a `.tsx` file with the same name as the folder.
3. Import necessary types from `src/types.ts`.
4. Use Tailwind CSS classes for styling.

```tsx
// src/components/BookingForm/BookingForm.tsx
import React from 'react';
import { Booking } from '../../types';

interface BookingFormProps {
  onSubmit: (booking: Booking) => void;
}

const BookingForm: React.FC<BookingFormProps> = ({ onSubmit }) => {
  // Component logic here
  return (
    <form onSubmit={/* handle submit */}>
      {/* Form fields */}
    </form>
  );
};

export default BookingForm;
```

### API Calls and Services

- All API calls are handled in `src/services/` to separate network logic from components. The services interact with `config.js`, which in turn manages the communication with backend APIs, providing a centralized configuration for all endpoints and API settings. It is highly recommended to implement these services using TypeScript to prevent errors and ensure type safety, improving the reliability and maintainability of the API layer. It is recommended to implement a consistent error handling strategy in these services, such as retry logic or fallback mechanisms, to ensure robustness across the application.
- Use `fetch` or `axios` for HTTP requests.
- Services return `Promise` with typed data.

```ts
// src/services/bookingService.ts
import { Booking } from '../types';

export const createBooking = async (bookingData: Booking): Promise<Booking> => {
  const response = await fetch('/api/bookings', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(bookingData),
  });
  if (!response.ok) {
    throw new Error('Network response was not ok');
  }
  return response.json();
};
```

### Import Paths Configuration

To simplify imports and keep the file structure clean, we use an alias configuration in `tsconfig.json` to refer to files in the `src` folder. For example, this aliasing has been particularly beneficial when refactoring large parts of the codebase, as it minimizes the need to update multiple relative paths and reduces the risk of errors due to incorrect paths. This configuration allows the use of `@/` for all imports from `src`, making path management simpler and improving code readability.

### Example:

```typescript
// Instead of a long relative path like:
import { Booking } from '../../../types';

// Use this shorter and clearer path:
import { Booking } from '@/types';
```

**Configuration in ************`tsconfig.json`************:**

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

Using this alias structure helps avoid issues with long file paths and makes it easy to move files within the `src` folder without needing to update relative imports throughout the code.

---

