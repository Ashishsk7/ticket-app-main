# 🎫 Ticket App

A modern React + Vite application for browsing events, selecting seats, processing payments, and managing ticket bookings with QR code generation.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [File Naming Convention](#file-naming-convention)
- [Component Overview](#component-overview)
- [Views](#views)
- [Utilities](#utilities)
- [Contributing](#contributing)

## ✨ Features

- **Event Browsing**: Browse and view available events
- **Seat Selection**: Interactive seat map for event selection
- **Payment Processing**: Multiple payment method support
- **Booking Management**: View and manage all bookings
- **QR Code Generation**: Generate QR codes for tickets
- **Ticket Download**: Download tickets in PDF format
- **Flash Timer**: Real-time countdown timers for booking sessions
- **Venue Information**: Modal-based venue information display

## 🛠 Tech Stack

- **Frontend Framework**: React 19.2.6
- **Build Tool**: Vite 8.0.12
- **UI Icons**: Lucide React 1.16.0
- **Styling**: CSS
- **Linting**: ESLint 10.3.0
- **Package Manager**: npm

## 📂 Project Structure

```
ticket-app-main/
├── src/
│   ├── App.jsx                 # Main application component
│   ├── App.css                 # Global styles
│   ├── main.jsx                # Application entry point
│   ├── index.css               # Index styles
│   ├── components/             # Reusable components
│   │   ├── ta_FlashTimer.jsx        # Countdown timer component
│   │   ├── ta_QRCodeSVG.jsx         # QR code generation component
│   │   ├── ta_SmartRecommender.jsx  # Event recommendation component
│   │   └── ta_VenueModal.jsx        # Venue information modal
│   ├── views/                  # Page views/screens
│   │   ├── ta_EventsView.jsx       # Events listing view
│   │   ├── ta_SeatMapView.jsx      # Seat selection view
│   │   ├── ta_PaymentView.jsx      # Payment processing view
│   │   ├── ta_ConfirmationView.jsx # Order confirmation view
│   │   └── ta_BookingsView.jsx     # Bookings management view
│   ├── utils/                  # Utility functions
│   │   ├── ta_helpers.js           # Helper functions
│   │   └── ta_downloadTicket.js    # Ticket download functionality
│   ├── data/                   # Static data
│   │   └── ta_events.js            # Events data
│   └── assets/                 # Static assets
│       ├── hero.png
│       ├── react.svg
│       └── vite.svg
├── public/                     # Public assets
├── index.html                  # HTML entry point
├── vite.config.js              # Vite configuration
├── eslint.config.js            # ESLint configuration
├── package.json                # Project dependencies
└── README.md                   # Project documentation
```

## 🚀 Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd ticket-app-main
```

2. **Install dependencies**
```bash
npm install
```

3. **Verify installation**
```bash
npm list
```

## 🏃 Getting Started

### Development Server

Start the development server with hot module replacement (HMR):

```bash
npm run dev
```

The application will be available at `http://localhost:5173` (or the next available port).

### Building for Production

Build the application for production:

```bash
npm run build
```

Output files will be generated in the `dist/` directory.

### Preview Production Build

Preview the production build locally:

```bash
npm run preview
```

### Linting

Run ESLint to check code quality:

```bash
npm run lint
```

## 📝 Available Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start development server with HMR |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint for code quality checks |

## 🏷️ File Naming Convention

All renamed files follow the naming convention: `ta_<filename>` (where `ta` stands for "ticket app").

This convention helps identify ticket-app-specific files and improves code organization.

**Renamed Files:**
- Components: `ta_FlashTimer.jsx`, `ta_QRCodeSVG.jsx`, `ta_SmartRecommender.jsx`, `ta_VenueModal.jsx`
- Views: `ta_EventsView.jsx`, `ta_SeatMapView.jsx`, `ta_PaymentView.jsx`, `ta_ConfirmationView.jsx`, `ta_BookingsView.jsx`
- Utilities: `ta_helpers.js`, `ta_downloadTicket.js`
- Data: `ta_events.js`

## 🧩 Component Overview

### Components (`src/components/`)

#### `ta_FlashTimer.jsx`
Countdown timer component for displaying time remaining for booking sessions.

#### `ta_QRCodeSVG.jsx`
Generates QR codes in SVG format for ticket verification and mobile scanning.

#### `ta_SmartRecommender.jsx`
Displays personalized event recommendations based on user preferences.

#### `ta_VenueModal.jsx`
Modal dialog for displaying detailed venue information including address, capacity, and amenities.

## 📺 Views (`src/views/`)

### `ta_EventsView.jsx`
Main landing page displaying available events with filtering and search options.

### `ta_SeatMapView.jsx`
Interactive seat map allowing users to select and reserve seats for an event.

### `ta_PaymentView.jsx`
Payment processing interface supporting multiple payment methods (credit card, digital wallets, etc.).

### `ta_ConfirmationView.jsx`
Order confirmation screen displaying booking summary and ticket details.

### `ta_BookingsView.jsx`
User dashboard showing all past and upcoming bookings with options to view, download, or cancel tickets.

## 🛠️ Utilities (`src/utils/`)

### `ta_helpers.js`
Common utility functions including:
- `genBookingId()` - Generate unique booking IDs
- Other helper functions for data processing and validation

### `ta_downloadTicket.js`
Handles ticket download functionality in PDF format with booking details and QR codes.

## 📊 Data (`src/data/`)

### `ta_events.js`
Static event data including:
- Event names and descriptions
- Dates and times
- Venue information
- Pricing details
- Available seats

## 🎨 Styling

- **Global Styles**: `src/index.css` and `src/App.css`
- **Component-specific Styles**: Each component may have scoped styles
- CSS-in-JS or CSS Modules for component isolation (if applicable)

## 🔄 Application Flow

1. **Events View**: User browses available events
2. **Seat Map View**: User selects desired seats
3. **Payment View**: User enters payment information
4. **Confirmation View**: Booking is confirmed with ticket details
5. **Bookings View**: User can view and manage all bookings

## 📦 Dependencies

### Production
- `react@^19.2.6` - React framework
- `react-dom@^19.2.6` - React DOM rendering
- `lucide-react@^1.16.0` - Icon library

### Development
- `vite@^8.0.12` - Build tool and dev server
- `@vitejs/plugin-react@^6.0.1` - React plugin for Vite
- `eslint@^10.3.0` - Code linter
- `eslint-plugin-react-refresh@^0.5.2` - React refresh plugin
- `eslint-plugin-react-hooks@^7.1.1` - React hooks plugin
- TypeScript types for development

## 🚦 ESLint Configuration

The project uses ESLint for code quality. Configuration is in `eslint.config.js` and includes:
- JavaScript best practices
- React specific rules
- React hooks rules
- React refresh rules

## 🔧 Vite Configuration

Vite is configured in `vite.config.js` with:
- React plugin for JSX support
- HMR (Hot Module Replacement) for development
- Optimized build output

## 📱 Browser Support

- Modern browsers with ES2020+ support
- Chrome, Firefox, Safari, Edge (latest versions)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

Created with ❤️ for event ticket management

## 📞 Support

For issues, questions, or suggestions, please open an issue on the project repository.

---

**Last Updated**: May 2026
