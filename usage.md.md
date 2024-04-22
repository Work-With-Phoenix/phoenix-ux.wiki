# Usage Documentation

## Integrating Phoenix-UX Components

To integrate Phoenix-UX components into your Next.js project, follow these steps:

1. Import the desired component from the `phoenix-ux` package in your React component file:

   ```javascript
   import React from 'react';
   import { Magnetic } from 'phoenix-ux';
   ```

2. Use the imported component within your JSX code:

   ```javascript
   const MyComponent = () => {
       return (
           <Magnetic>
               {/* Your content here */}
           </Magnetic>
       );
   };

   export default MyComponent;
   ```

## Customization Options

Phoenix-UX components offer various customization options to tailor the appearance and behavior of the animations to your project's needs. Here are some common customization options:

- **Animation Properties**: Adjust animation properties such as duration, easing, and delay to achieve the desired effect.
- **Styling**: Customize the styling of components using CSS or inline styles to match your project's design.
- **Event Handling**: Implement event handlers to trigger animations based on user interactions such as clicks or scrolls.

Refer to the documentation for each individual component to learn more about available customization options and how to use them.

## Examples

Explore the [Examples](examples.md) section for code examples demonstrating how to use Phoenix-UX components in real-world scenarios. These examples showcase various use cases and provide inspiration for incorporating animations into your Next.js project.

## Framework Integration

Phoenix-UX seamlessly integrates with popular frameworks like Next.js, making it easy to incorporate animations into your project's workflow. Check out the [Framework Integration](framework-integration.md) section for guides on integrating Phoenix-UX with different frameworks and optimizing performance for your application.
