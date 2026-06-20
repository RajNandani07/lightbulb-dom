# Bulb

A simple interactive light bulb toggle application built with HTML, CSS, and JavaScript.

## Description

This project demonstrates a basic interactive web application where users can toggle a light bulb on and off using a button. The bulb visual representation changes state when the user clicks the ON/OFF button.

## Features

- **Interactive Toggle**: Click the button to switch the bulb between ON and OFF states
- **Dynamic UI**: Button text updates based on the current bulb state
- **Responsive Design**: Centered layout with flexbox styling
- **Clean Design**: Minimalist dark theme with a white-bordered circular bulb

## Files

- `index.html` - HTML markup for the bulb and button
- `style.css` - Styling with flexbox layout and bulb appearance
- `script.js` - JavaScript logic for toggle functionality

## How to Use

1. Open `index.html` in a web browser
2. Click the button to toggle the bulb on and off
3. The button text changes to reflect the current state

## Architecture

### HTML Structure
- Single main container with a circular div (`.box`) representing the bulb
- Button element for user interaction
- Minimal DOM for simplicity

### CSS Styling
- **Global Reset**: Removes default margins and padding
- **Flexbox Layout**: Centers the bulb and button vertically and horizontally
- **Bulb Design**: 50% width/height circular shape with white border and black background
- **Button Styling**: 10px height, 20px width with rounded corners

### JavaScript Logic
- **Event Listener**: Listens for button clicks
- **Toggle Class**: Uses `classList.toggle()` to add/remove `lightUp` class
- **Dynamic Text**: Updates button text based on bulb state (ON/OFF)
- **State Management**: Class presence determines the bulb's current state

### Component Relationships
```
index.html (Entry Point)
├── style.css (Visual Styling)
└── script.js (Interaction Logic)
    └── Manipulates DOM Elements
        ├── .box (Bulb Element)
        └── button (Toggle Button)
```

## Technologies Used

- HTML5
- CSS3 (Flexbox)
- Vanilla JavaScript (DOM manipulation)

## License

Open source
