# Trendsniper AI

AI-powered trend analysis platform built with Next.js and integrated with Vercel Web Analytics.

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm, yarn, pnpm, or bun package manager

### Installation

1. Install dependencies:

```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

2. Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the application.

## Vercel Web Analytics Integration

Vercel Web Analytics has been integrated into this project to track visitor metrics and page views.

### Features

- **Automatic Route Tracking**: Routes are automatically tracked in production
- **Real-time Data**: View visitor data in real-time on the Vercel Dashboard
- **Privacy-Focused**: Analytics are collected with privacy standards in mind
- **No Additional Configuration**: The Analytics component is already set up in the root layout

### Setup on Vercel

1. **Enable Web Analytics**:
   - Go to your project on the [Vercel Dashboard](https://vercel.com/dashboard)
   - Click the **Analytics** tab
   - Click **Enable** to enable Web Analytics

2. **Deploy Your App**:

```bash
vercel deploy
```

3. **View Analytics**:
   - Once deployed, visit your site to generate some traffic
   - Go back to the Vercel Dashboard and check the **Analytics** tab
   - After a few hours, analytics data will start appearing

### Implementation Details

The Analytics component is integrated in `src/app/layout.tsx`:

```tsx
import { Analytics } from "@vercel/analytics/next";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

The Analytics component:
- Automatically tracks page views
- Collects Web Vitals
- Requires no additional configuration
- Works seamlessly with Next.js routing

### Custom Events

To track custom events (e.g., button clicks, form submissions), use the `track` function from `@vercel/analytics`:

```tsx
import { track } from "@vercel/analytics";

export function MyComponent() {
  return (
    <button onClick={() => track("Button Clicked", { id: "my-button" })}>
      Click me
    </button>
  );
}
```

### View Analytics Data

Once your app has traffic:

1. Go to your [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your project
3. Click the **Analytics** tab
4. Explore data by filtering and viewing different panels

For more information, see the [Vercel Web Analytics Documentation](https://vercel.com/docs/analytics).

## Build

Build the application for production:

```bash
npm run build
```

The build output will be stored in the `.next` directory.

## Start

Start the production server:

```bash
npm start
```

## Lint

Run ESLint to check code quality:

```bash
npm run lint
```

## Project Structure

```
src/
├── app/
│   ├── layout.tsx      # Root layout with Analytics component
│   ├── page.tsx        # Home page
│   └── globals.css     # Global styles
```

## Technologies Used

- **Next.js 16+**: React framework for production
- **React 19+**: UI library
- **TypeScript**: Type-safe JavaScript
- **Tailwind CSS**: Utility-first CSS framework
- **@vercel/analytics**: Vercel Web Analytics integration

## License

ISC
