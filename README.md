# Naari Kavach – Women’s Safety PWA

Naari Kavach is a **Progressive Web App (PWA)** designed to provide quick access to essential personal-safety features. It includes an SOS workflow, location sharing, emergency contacts, nearby-help map, and a simulated fake-call feature.

**Live application:** https://riya1836.github.io/Naari-Kavach/  
**GitHub repository:** https://github.com/riya1836/Naari-Kavach

---

## 1. Features

- **SOS button:** Requires the user to press and hold the SOS button for three seconds before requesting the device's location.
- **Location sharing:** Retrieves coordinates through the browser Geolocation API, records an SOS event in Firestore, and prepares a WhatsApp message containing a Google Maps location link.
- **Emergency calling:** Provides a quick call link to India's emergency number, 112.
- **Nearby help:** Displays a Google Maps embed for nearby police stations, hospitals, and other help locations.
- **Emergency contacts:** Add, view, call, and delete saved contacts.
- **Fake call:** Simulates an incoming call using a caller name entered by the user, with ringtone and device vibration where supported.
- **PWA support:** Includes a web app manifest and service worker to make the app installable and cache selected application files.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and layout |
| JavaScript (ES Modules) | Application logic and browser interactions |
| Bootstrap 5.3.2 | UI components and responsive layout |
| Firebase Authentication | Anonymous sign-in |
| Firebase Cloud Firestore | Stores SOS events and emergency contacts |
| Service Worker API | Caches selected application files |
| Web App Manifest | PWA name, icons, theme, and launch settings |
| Geolocation API | Retrieves the device's latitude and longitude |
| Google Maps Embed | Displays nearby help locations |
| GitHub Pages | Hosts the deployed application |

## 3. Project Structure

```text
Naari-Kavach/
│
├── index.html       # Main application interface
├── style.css        # Application styling
├── app.js           # SOS, contacts, navigation, and fake-call logic
├── firebase.js      # Firebase initialization and anonymous authentication
├── manifest.json    # PWA configuration
├── sw.js            # Service worker and cache handling
├── icon-192.png     # PWA icon
├── icon-512.png     # PWA icon
└── ringtone.mp3     # Fake-call ringtone
```

## 4. System Architecture

```text
                    USER
                      |
                      v
          +------------------------+
          |      Web Interface     |
          |       index.html       |
          +-----------+------------+
                      |
                      v
          +------------------------+
          |      app.js            |
          |  UI Events & Workflows |
          +-----------+------------+
                      |
          +-----------+--------------------+
          |                |               |
          v                v               v
   Geolocation API    Firebase SDK    Browser APIs
          |                |          Audio / Vibration
          |                |
          v                v
   Coordinates       Firebase Auth
          |          (Anonymous)
          |                |
          v                v
   WhatsApp Link       Cloud Firestore
                       /          \
                      v            v
                 SOS Events   Emergency Contacts

          +------------------------+
          |   PWA Infrastructure   |
          | manifest.json + sw.js |
          +------------------------+
```

The interface is defined in `index.html`, styled by `style.css`, and made interactive by `app.js`. The JavaScript module uses the browser's Geolocation, audio, vibration, and navigation APIs, and communicates with Firestore through the Firebase SDK initialized in `firebase.js`. The manifest and service worker provide the PWA configuration and caching behaviour.

## 5. Application Workflow

### SOS workflow

1. The user presses and holds the SOS button for three seconds.
2. The app requests the device's current location using the Geolocation API.
3. The latitude, longitude, and server timestamp are written to the `sos_events` Firestore collection.
4. The app prepares a WhatsApp link containing a Google Maps URL for the retrieved coordinates.
5. The user can open the link and share the prepared message.

### Emergency contacts workflow

1. The user enters a contact name and phone number.
2. The app saves the details with a server timestamp in the `emergency_contacts` Firestore collection.
3. Saved contacts are retrieved in descending creation-time order.
4. The user can call a contact through the device's `tel:` link or delete the contact.

### Fake-call workflow

1. The user enters a caller name and selects **Trigger Fake Call**.
2. The app displays a simulated incoming-call screen.
3. The ringtone plays and vibration is requested where the browser/device supports it.
4. The user can accept or decline the simulated call, or end it after accepting.

## 6. Technical Concepts Used

- **Progressive Web App:** Uses a web app manifest and service worker to support installation and caching of selected static files.
- **JavaScript ES Modules:** Separates Firebase initialization from application event handling and imports Firebase SDK functions.
- **Event-driven programming:** Uses DOM event listeners for navigation, SOS press-and-hold, contact actions, and fake-call controls.
- **Asynchronous JavaScript:** Uses Promises and `async`/`await` for geolocation callbacks and Firestore operations.
- **Cloud database operations:** Uses Firestore collection queries, document creation, retrieval, deletion, ordering, and server timestamps.
- **Browser APIs:** Uses Geolocation, Audio, Vibration (where supported), and `tel:` / external links.
- **Timer-based interaction:** Uses `setTimeout` and `clearTimeout` to implement the three-second SOS hold requirement.

## 7. Run the Project Locally

### Prerequisites

- A modern web browser
- Python 3 (for a local static server)
- Access to the configured Firebase project for Firestore-backed features

### Step 1: Clone the repository

```bash
git clone https://github.com/riya1836/Naari-Kavach.git
```

### Step 2: Start a local server

Open a terminal in the directory containing the `Naari-Kavach` folder (the directory created by the clone command), then run:

```bash
python -m http.server 8000
```

### Step 3: Open the application

Visit:

```text
http://localhost:8000/Naari-Kavach/
```

Use `python3 -m http.server 8000` instead if that is the Python command on your system.

**Note:** Run the app through `localhost` or HTTPS rather than opening `index.html` directly with `file://`. Browser features such as service workers and geolocation require a secure context. The included PWA manifest also uses the `/Naari-Kavach/` base path used by the GitHub Pages deployment; if you serve the files from a different path, update the manifest and manifest link accordingly.

## 8. Firebase Configuration

The Firebase project is initialized in `firebase.js`. The application uses:

- Firebase Authentication with anonymous sign-in.
- Cloud Firestore collections:
  - `sos_events` – stores latitude, longitude, and server timestamp for SOS events.
  - `emergency_contacts` – stores contact name, phone number, and creation timestamp.

The Firebase web configuration is included in the client-side source. Firebase security must therefore be enforced through appropriate Authentication and Firestore Security Rules; client-side configuration is not a substitute for database access control.

## 9. Current Limitations

- **No automatic emergency dispatch:** The SOS workflow records the event in Firestore and prepares a WhatsApp sharing link. It does not automatically contact emergency services or send a WhatsApp message.
- **Location permission and connectivity:** Location retrieval depends on browser permission and device support. Saving SOS events and contacts requires an internet connection and access to Firebase.
- **Contact privacy:** The current Firestore contact records are not associated with a specific authenticated user in the application code. Proper per-user data ownership and Firestore Security Rules are needed before real-world use.
- **No live location tracking:** The app retrieves a location when SOS is triggered; it does not continuously track or stream the user's location.
- **Map limitations:** The nearby-help view is a Google Maps search embed, not a verified list of emergency services or guaranteed safe zones.
- **Fake-call limitations:** The fake call is only a simulation within the app and does not create a real phone call.
- **Offline limitations:** The service worker caches selected app files, but Firebase operations and other network-dependent features are unavailable offline.

## 10. Future Scope

- Associate emergency contacts and SOS records with authenticated users and enforce secure Firestore Security Rules.
- Add trusted-contact alerts with a clear consent and delivery workflow.
- Support live location sharing for a defined emergency session.
- Add reliable offline handling and synchronization for appropriate app features.
- Improve nearby-help discovery with verified location data and clearer service information.
- Add profile management, contact validation, and improved error handling.
- Add automated tests for SOS, contact management, and fake-call workflows.
- Improve accessibility, usability, and cross-device testing.

## 11. Conclusion

Naari Kavach brings together browser-based location access, Firebase-backed emergency data, emergency contact shortcuts, nearby-help mapping, and a simulated fake-call feature in an installable web application. It demonstrates the use of JavaScript, Firebase, browser APIs, and PWA technologies to build a personal-safety prototype. Stronger data privacy, reliable alert delivery, and verified emergency-service integration are important next steps before the application could be relied on for real-world emergencies.

---

**GitHub repository:** https://github.com/riya1836/Naari-Kavach  
**Live application:** https://riya1836.github.io/Naari-Kavach/
