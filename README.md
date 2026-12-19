# FLAME University Campus Navigation

A React-based campus navigation prototype designed to help students, staff, and visitors identify their location and navigate the FLAME University campus through a visual map interface.

The application uses browser geolocation to request the user's current coordinates and displays location information, including latitude, longitude, accuracy, and the latest update time.

## 1. Overview

FLAME University Campus Navigation is a web application built to make campus orientation more accessible through a visual map interface and browser-based location detection.

The project combines a custom SVG campus map with React components and browser geolocation capabilities. Its interface includes a map display, location information panel, zoom controls, and a campus navigation header.

## 2. Core Features

- **Campus Map Display:** Renders a custom SVG map asset within the application.
- **Browser Geolocation:** Requests location permission and retrieves the user's geographic coordinates.
- **Location Accuracy:** Displays the reported GPS accuracy in metres.
- **Location Updates:** Uses the browser Geolocation API to watch for location changes.
- **Location Sampling:** Maintains a sliding window of recent location samples and calculates a weighted average based on reported accuracy.
- **Map Zoom:** Provides controls to zoom in and out of the displayed map.
- **Map Interaction:** Supports mouse-based dragging and repositioning of the map.
- **Permission Handling:** Displays guidance when location access is denied or unavailable.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | Component-based user interface |
| JavaScript (ES Modules) | Application logic |
| Vite 7 | Development server and build tooling |
| CSS Modules | Component-level styling |
| HTML5 Geolocation API | Browser-based location detection |
| SVG | Custom map asset |
| ESLint 9 | Code quality and linting |

Additional dependencies include React DOM, Leaflet, React Leaflet, and React SVG. The current application source primarily implements its map interface using a custom SVG asset rather than Leaflet map components.

## 4. System Architecture

The application follows a component-based frontend architecture. The main page coordinates location data and renders the interface through reusable components.

### Application Flow

1. The application loads the main navigation page.
2. The browser is asked for permission to access the user's location.
3. The Geolocation API retrieves the initial position.
4. The application starts watching for subsequent location updates.
5. Recent location samples are combined using an accuracy-weighted average.
6. The main page updates its location state.
7. The location information panel displays the coordinates, accuracy, and update time.

### Component Responsibilities

| Component | Responsibility |
|---|---|
| `App.jsx` | Application entry component |
| `Home.jsx` | Main page and application state management |
| `Header.jsx` | Campus navigation header |
| `MapContainer.jsx` | Map layout wrapper |
| `Map.jsx` | SVG map display, zoom, and dragging interactions |
| `Controls.jsx` | Location information display |
| `LocationPermission.jsx` | Geolocation permission and location tracking |
| `Footer.jsx` | Footer interface |

## 5. Location Management

The application uses the browser's native Geolocation API rather than a third-party location service.

Two browser methods are used:

- `getCurrentPosition()` retrieves the initial location.
- `watchPosition()` monitors subsequent location changes.

### Location Accuracy Processing

To reduce the influence of less accurate GPS readings, the application maintains up to eight recent location samples.

Each sample is assigned a weight based on its reported accuracy:

`weight = 1 / accuracy`

The weighted latitude and longitude are then calculated to produce an averaged position.

The application also records the latest sample timestamp and calculates an approximate combined accuracy value.

### Location Information

The interface displays:

- Latitude
- Longitude
- Reported location accuracy
- Last location update time
- Location acquisition status

## 6. Map Interaction

The map interface uses a custom SVG asset located at:

`src/assets/map.svg`

The map component implements basic interaction using React state and event handlers.

Current interactions include:

- Zooming in and out.
- Dragging the map using mouse events.
- Repositioning the map through translation.
- Displaying a location marker on the map.

The current marker position is calculated from hardcoded example coordinates and map bounds. Although the detected GPS position is passed through the component hierarchy, it is not yet connected to the marker calculation.

Therefore, the displayed marker should not be interpreted as the user's verified live position on the campus map.

## 7. Project Structure

```text
Flame-University-Map/
│
├── public/
│   └── vite.svg
│
├── src/
│   ├── assets/
│   │   ├── map.svg
│   │   └── react.svg
│   │
│   ├── components/
│   │   ├── Controls/
│   │   │   ├── Controls.jsx
│   │   │   └── Controls.module.css
│   │   │
│   │   ├── Footer/
│   │   │   ├── Footer.jsx
│   │   │   └── Footer.module.css
│   │   │
│   │   ├── Header/
│   │   │   ├── Header.jsx
│   │   │   └── Header.module.css
│   │   │
│   │   ├── LocationPermission/
│   │   │   └── LocationPermission.jsx
│   │   │
│   │   ├── Map/
│   │   │   ├── Map.jsx
│   │   │   ├── Map.module.css
│   │   │   ├── mapUtils.js
│   │   │   └── index.js
│   │   │
│   │   └── MapContainer/
│   │       ├── MapContainer.jsx
│   │       └── MapContainer.module.css
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   └── Home.module.css
│   │
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   ├── index.jsx
│   └── main.jsx
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── eslint.config.js
└── README.md
```

## 8. Application State Management

The application uses React's built-in state management through `useState`.

The main page maintains:

- `userLocation`: Current latitude and longitude.
- `permissionError`: Location permission or geolocation error information.
- `locationData`: Location coordinates, accuracy, and last update time.

The location component uses `useRef` to maintain recent GPS samples and the active geolocation watch identifier without requiring additional state updates for those internal values.

## 9. Browser Permissions and Compatibility

Location detection depends on browser support for the Geolocation API.

The application:

- Checks whether geolocation is supported.
- Requests location permission through the browser.
- Checks permission status where the Permissions API is available.
- Handles permission denial and location errors.
- Clears the active location watch when the component is unmounted.

For browser security, geolocation generally requires a secure context, such as HTTPS, or a local development environment.

Users must grant location access for the location information features to work.

## 10. Local Development Setup

### Prerequisites

- Node.js
- npm
- A modern web browser

### Clone the Repository

```bash
git clone https://github.com/ibrahgraphix/Flame-University-Map.git
cd Flame-University-Map
```

### Install Dependencies

```bash
npm install
```

### Start the Development Server

```bash
npm run dev
```

Open the local URL provided by Vite in your browser.

### Build for Production

```bash
npm run build
```

### Preview the Production Build

```bash
npm run preview
```

### Run Code Linting

```bash
npm run lint
```

## 11. Engineering Considerations

The project demonstrates practical frontend engineering concepts, including:

- React component composition and separation of concerns.
- Browser API integration.
- Asynchronous location permission handling.
- GPS sample processing and weighted averaging.
- State and reference management with React hooks.
- Interactive map transformations.
- Modular CSS architecture.
- Development and production workflows using Vite.

The current implementation is a frontend prototype. It does not include a backend service, database, authentication system, external mapping API, or server-side location processing.

## 12. Future Improvements

Potential areas for further development include:

- Connect the detected GPS coordinates to the actual campus map marker.
- Calibrate geographic coordinates against the campus SVG map.
- Add searchable campus buildings and facilities.
- Introduce destination selection and route guidance.
- Improve touch-based map interactions for mobile devices.
- Add clearer location accuracy and GPS status indicators.
- Improve accessibility and responsive layouts.

## 15. Author

**Ibrahim Suphian Shelukindo**

Full-Stack Developer

- GitHub: [@ibrahgraphix](https://github.com/ibrahgraphix)
- LinkedIn: [@ibrahim-shelukindo](https://www.linkedin.com/in/ibrahim-shelukindo-a8a496225/)
