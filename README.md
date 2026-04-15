# Datepicker UI Component

A clean, modern, and highly responsive static datepicker user interface built entirely with semantic HTML and modern CSS. Designed with a focus on usability, aesthetics, and flexible integration.

## Preview

> *Note: Place your target `preview.gif` or image in the root directory to display the animation here.*
>
> ![Datepicker Interface Animation](preview.gif)

## Features

- **Responsive Design**: Scales seamlessly across desktop, tablet, and mobile devices using CSS Flexbox and Grid layouts.
- **Modern Aesthetics**: Features soft shadows, rounded corners, and a clean typography hierarchy for a premium look and feel.
- **State Indicators**: Distinct visual styles for standard dates, hover states, the current date, and selected dates.
- **Interactive Micro-animations**: Smooth transitions and scaling effects applied on hover states to enhance user engagement.
- **No Dependencies**: Developed with zero JavaScript dependencies or external CSS frameworks. 

## Technologies Used

- **HTML5**: Semantic markup for structure and accessibility.
- **CSS3**: Custom properties (variables), Grid, Flexbox, media queries, and transition animations.
- **Google Fonts**: Utilizes the 'Inter' typeface for maximum legibility.

## Usage

Integration is straightforward and requires zero build tools:

1. Clone or download the source files.
2. Open `index.html` in any modern web browser to view the component.
3. To integrate into your own project, extract the HTML structure located inside the `<main class="datepicker-container">` tags.
4. Copy the contents of the `<style>` block into your project's stylesheet.

## Customization

The component utilizes CSS custom properties (variables) defined in the `:root` scope, allowing for rapid theme adaptation. 

Modify the following variables to match your design system:

```css
:root {
  --bg-color: #f8fafc;
  --card-bg: #ffffff;
  --text-main: #0f172a;
  --text-muted: #64748b;
  --text-light: #94a3b8;
  --primary-color: #3b82f6;      /* Primary brand color */
  --primary-hover: #2563eb;      /* Hover state color for buttons */
  --primary-light: #eff6ff;      /* Background for current date */
  --hover-bg: #f1f5f9;           /* Standard hover background */
  --border-radius: 1.5rem;       /* Global rounding */
  --cell-size: 2.5rem;           /* Dimensions of the date grid items */
  --transition-speed: 0.2s;      /* Global animation duration */
}
```

## Structure

The internal structure prioritizes functional class naming conventions. 

- `.datepicker-container`: Centers the component within the viewport.
- `.datepicker-card`: Defines the boundaries, background, and drop shadows.
- `.datepicker-header`: Contains navigation controls and the current month/year display.
- `.days-of-week` and `.calendar-grid`: Utilizes CSS Grid for precise 7-column alignment of all date cells.
