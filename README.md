# TimsClone — Tim Hortons Mobile App UI

A cross-platform mobile application clone of the Tim Hortons app built with **React Native**, **Expo**, and **TypeScript**. Implements multi-screen stack and bottom-tab navigation, centralized theme management, and core loyalty/ordering flows.

## Features

- **Authentication Flow (`LoginScreen`):** Dedicated sign-in entry screen integrated into the root stack navigator.
- **Home & Ordering (`HomeScreen`):** Main dashboard with featured items, quick actions, and brand styling.
- **Explore & Menu (`DiscoverScreen`):** Browsable catalog view for menu items and promotions.
- **Rewards & Scan (`ScanScreen`):** Dedicated Tims Rewards scan interface for in-store checkout.
- **Theme Management (`ThemeContext`):** Application-wide theme provider (`src/ThemeContext.tsx`) for consistent colors and typography across screens.

## Tech Stack

- **Framework:** React Native (`0.88`), Expo (`~58`), React (`19`)
- **Language:** TypeScript
- **Navigation:** React Navigation (`@react-navigation/native`, `native-stack`, `bottom-tabs`)
- **Icons & UI:** `@expo/vector-icons`, `react-native-safe-area-context`, `react-native-screens`

## Project Structure

```text
├── App.tsx                     # Root component and theme/navigation providers
├── index.ts                    # Expo entry point
└── src/
    ├── ThemeContext.tsx        # Global theme state and styling tokens
    ├── navigation/
    │   └── AppNavigator.tsx    # Stack and bottom-tab navigator configuration
    └── screens/
        ├── LoginScreen.tsx     # User authentication screen
        ├── HomeScreen.tsx      # Main landing dashboard
        ├── DiscoverScreen.tsx  # Menu and offers discovery
        └── ScanScreen.tsx      # Rewards QR/barcode scan screen
