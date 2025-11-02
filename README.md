# Angular Material Starter

A plain Angular starter project with Angular Material UI, compatible with Node 16 or 17.

## Features

- ✅ Angular 15
- ✅ Angular Material UI
- ✅ SCSS support
- ✅ No Vite (uses Angular CLI)
- ✅ No Tailwind (plain CSS/SCSS only)
- ✅ Compatible with Node 16 or 17

## Prerequisites

- Node.js 16.x or 17.x
- npm 8.x or higher

## Installation

1. Install dependencies:
```bash
npm install
```

## Development

Run the development server:
```bash
npm start
```

The application will be available at `http://localhost:4200/`

## Build

Build for production:
```bash
npm run build
```

The build artifacts will be stored in the `dist/` directory.

## Adding Angular Material Components

To add more Angular Material components, import the modules in `src/app/app.module.ts`:

```typescript
import { MatButtonModule } from '@angular/material/button';
import { MatCardModule } from '@angular/material/card';
// ... add more imports as needed

@NgModule({
  imports: [
    // ... other modules
    MatButtonModule,
    MatCardModule,
    // ... add more Material modules here
  ],
})
```

Then use them in your templates with the `mat-` prefix.

## Styling

- Global styles: `src/styles.scss`
- Component styles: Each component has its own `.scss` file
- Angular Material theme: Configured in `angular.json` (currently using indigo-pink theme)

## Project Structure

```
src/
├── app/
│   ├── app.component.ts
│   ├── app.component.html
│   ├── app.component.scss
│   └── app.module.ts
├── index.html
├── main.ts
└── styles.scss
```

