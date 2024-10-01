# PopupJS Wiki

Welcome to the PopupJS GitHub Wiki! PopupJS is a lightweight JavaScript library by AlphaBrate designed to create alerts, popups, and pull-out notifications for web applications. It is easy to use, customize, and compatible with modern web browsers.

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Getting Started](#getting-started)
4. [Usage](#usage)
5. [Customization](#customization)
6. [Functions](#functions)
7. [Examples](#examples)
8. [Best Practices](#best-practices)
9. [Browser Support](#browser-support)
10. [License](#license)
11. [Credits](#credits)

## Overview

PopupJS provides a straightforward way to enhance your web application with customizable alerts, popups, and pull-outs. It ensures smooth animations and a consistent design across all devices and browsers.

## Features

- **Alerts:** Customizable alert messages with icons and callbacks.
- **Popups:** Modal dialogs with titles, messages, and buttons.
- **Pull-Outs:** Notifications that can be swiped away.
- **Banners:** Persistent notifications until dismissed.

## Getting Started

To start using PopupJS, include the necessary CSS and JavaScript files in your HTML document:

```html
<head>
    <link rel="stylesheet" href="https://alb-cdn.web.app/popupjs/pu.min.css">
</head>
<body>
    <script src="https://alb-cdn.web.app/popupjs/pu.min.js"></script>
</body>
```

## Usage

Initialize PopupJS in your JavaScript file:

```javascript
pujs.setup.icons_path = 'path/to/icons';
pujs.setup.init();
```

### Alerts

Create simple alert messages with customizable options.

```javascript
pujs.alert('Document saved!', 'success', 3000, true);
```

### Popups

Display modal dialogs with multiple interactive buttons.

```javascript
pujs.popup('Delete Item', 'Are you sure?', [
    { text: 'Yes', callback: () => { console.log('Deleted'); }, color: 'red' },
    { text: 'No', callback: () => { console.log('Cancelled'); } }
], 'horiz');
```

### Pull-Outs

Create non-intrusive notifications that slide in and out.

```javascript
pujs.pullOut('<p>New message received!</p>', true, 'messageID');
```

### Banners

Show persistent banners for important messages.

```javascript
pujs.lastingBanner('<p>Welcome to our website!</p>', 'info', 'top', [
    { text: 'Dismiss', callback: () => { console.log('Banner dismissed'); } }
]);
```

## Customization

PopupJS allows extensive customization. Modify CSS styles in `popup.css` or add custom styles to fit your design. Replace default icons by updating SVG files in the `icons` directory.

### CSS Customization

- Modify the default styles in `pu.min.css` to match your design.
- Add your own CSS file to override specific styles.
- Change default icons by replacing SVG files in the `icons` directory.

### JavaScript Customization

- Use the `pujs.setup.todo` object to add custom events before or after alerts, popups, and pull-outs.

```javascript
pujs.setup.todo = {
    alert: {
        start: function () { return false; },
        end: function () { return false; }
    },
    pullOut: {
        start: function () { return false; },
        ending: function () { return false; }, // Ending event need if the close of the alert is animated
        end: function () { return false; }
    },
    popup: {
        start: function () { return false; },
        end: function () { return false; }
    },
    lastingBanner: {
        start: function () { return false; },
        end: function () { return false; }
    }
};
```

## Functions

PopupJS includes a variety of functions for different notification types. Each function is designed to be flexible and easy to implement.

- **Alerts:** `pujs.alert(message, type, timeout, selectable, options = {})`
- **Popups:** `pujs.popup(title, message, buttons, buttonType, input, options = {})`
- **Pull-Outs:** `pujs.pullOut(html, scroll, id, options = {})`
- **Banners:** `pujs.lastingBanner(html, type, pos, buttons, id, options = {})`

### Detailed Function Descriptions

#### Alerts

Displays a temporary message with optional icons and callbacks.

#### Popups

Creates a modal with a title, message, and interactive buttons.

#### Pull-Outs

Generates a notification that can be dismissed by the user.

#### Banners

Displays a message at the top or bottom of the screen, remaining until dismissed.

## Examples

Explore practical usage examples in the [More Examples](https://alphabrate.github.io/articles/user-manuals/popupjs/markdown/more-examples.md) section. These examples include real-world applications and code snippets to help you get started quickly.

## Best Practices

- **Styling:** Avoid global styles that might conflict with PopupJS. Use specific classes or IDs.
- **Page Layout:** Ensure your page uses `100vh` and `100vw` for full-screen displays.
- **Initialization:** Initialize PopupJS after the DOM is fully loaded to prevent errors.

### Page Styling

- Avoid adding `padding` or `margin` to the `body` or `html` elements.
- Use `button.myButton {}` instead of global styles like `button {}` to prevent conflicts.

### Initialization

Ensure PopupJS is initialized after page load to avoid missing elements:

```javascript
window.onload = () => {
    pujs.setup.init();
};
```

## Browser Support

PopupJS supports all major modern web browsers, including:

- Chrome
- Firefox
- Safari
- Edge

## License

PopupJS is © AlphaBrate 2024 and released under the APEL. For more details, refer to the [license file](LICENSE).

## Credits

PopupJS design resources are credited to [Apple Design Resources](https://developer.apple.com/design/resources/). Special thanks to all contributors and users who have helped improve PopupJS.

For more information, visit the [official project page](https://alphabrate.github.io/projects/popupjs/).