[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/BMrh2GPn)

# Save2Gether

Save2gether is a web-based platform designed to help consumers maximise the value of promotional deals.

Unlike most existing applications, such as Flipp, which only consolidate deals in one place, Save2gether goes a step further. It not only centralises available promotions but also connects users with others who are interested in redeeming the same group-based deals. This solves a key problem for consumers: the difficulty of finding someone to share a promotion with.

On Save2gether, users can post the deals they wish to redeem. If the deal already exists on the platform (i.e., someone else has posted it), the user can join an existing group, or create a new group if the current ones are full. The platform also offers an integrated chat feature, allowing users to coordinate the redemption together easily.

To enhance the browsing and discovery experience, the platform integrates Google Maps and Places APIs to provide location-based deal suggestions, distance calculations, and visual context for each promotion.

Overall, Save2gether aims to streamline the deal discovery and redemption process, overcoming a key challenge faced by many consumers: the difficulty of finding someone to share a promotion with.

## Features

- User authentication (email/password and Google sign-in)
- Create and join savings groups
- Post and discover deals
- Real-time chat functionality
- Location-based deal searching with Google Maps integration
- Deal filtering and sorting
- User profiles and analytics
- Reviews and ratings for users

## Prerequisites

- Node.js (v16 or higher)
- NPM or Yarn
- Firebase account
- Google Maps API key

## Installation

1. Clone the repository:

```
git clone https://github.com/BT3103AppDev1/l2-finaltermproject-2425s2l2_group_22.git
cd l2-finaltermproject-2425s2l2_group_22
cd save2gether
```

2. Install dependencies:

```
npm install
```

3. Create a `.env` file in the `save2gether` directory with the following Firebase and Google Maps configuration:

```
# Firebase Configuration
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
VITE_FIREBASE_MEASUREMENT_ID=your_firebase_measurement_id

# Google Maps API Key
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

## Running the Application

To run the application in development mode:

```
npm run dev
```

The application will start and be available at `http://localhost:5173/` (or another port if 5173 is in use).

## Building for Production

To build the application for production:

```
npm run build
```

The optimized build will be generated in the `dist` folder.

To preview the production build locally:

```
npm run preview
```

## Project Structure

```
save2gether/
├── public/               # Public assets
├── src/
│   ├── assets/           # Images, icons, and CSS files
│   ├── components/       # Vue components
│   ├── firebase/         # Firebase configuration and services
│   ├── router/           # Vue Router configuration
│   ├── views/            # Vue page components
│   ├── App.vue           # Root component
│   └── main.js           # Application entry point
├── .env                  # Environment variables (not in repo)
└── package.json          # Project dependencies and scripts
```

## Technologies Used

- Vue.js 3
- Firebase (Authentication, Firestore, Storage)
- Vue Router
- Google Maps API
- Chart.js (for analytics)
- Vite (build tool)

## Firebase Setup

1. Create a Firebase project at [https://console.firebase.google.com/](https://console.firebase.google.com/)
2. Enable Authentication (Email/Password and Google sign-in)
3. Create a Firestore database
4. Set up Firebase Storage
5. Get your Firebase configuration and add to the `.env` file

## Google Maps Setup

1. Create a Google Cloud Platform project
2. Enable the Maps JavaScript API
3. Create API credentials and add the API key to your `.env` file

## Relevant Links

| Item                                  | Description                                                                                                                   |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Deployed Website**                  | [Save2Gether](https://save2gether-90146.web.app/)                                                                             |
| **GitHub Repository**                 | [Repository Link](https://github.com/BT3103AppDev1/l2-finaltermproject-2425s2l2_group_22)                                     |
| **Final Report**                      | [Google Docs](https://docs.google.com/document/d/1qKo4IAUQOltkaJOn8_h37ReHMRDR-BHaL7ZsGM7g_Fo/edit?usp=sharing)               |
| **User Testing Form**                 | [Google Form](https://docs.google.com/forms/d/e/1FAIpQLScph6cCJV_74YU9UdAoJSJenbpSD7D8WbSjOLJsP4CF3wdBUg/viewform?usp=dialog) |
| **SCRUM Artefacts**                   | [Google Sheet](https://docs.google.com/document/d/1qKo4IAUQOltkaJOn8_h37ReHMRDR-BHaL7ZsGM7g_Fo/edit?usp=sharing)              |
| **Video**                             | [Project Video](https://drive.google.com/file/d/1M7Tzi_i1FEOPD1NPN1qsogWPZk1iTHjY/view?usp=sharing)                           |
| **Test User Email**                   | `testuser@test.com`                                                                                                           |
| **Test User Password**                | `123456`                                                                                                                      |
| **Data Model and User Flow Diagrams** | [Figma Diagrams](https://www.figma.com/board/fWKH1XCsSwl3jTzjWwulN1/Save2gether-Diagrams?node-id=0-1&t=8mOG1ruT8eYdWLqw-1)    |

## Contributors

| Name               | Role                      |
| ------------------ | ------------------------- |
| Maximus            | Scrum Master + Developer  |
| Winston Ho Rui Wei | Product Owner + Developer |
| Soh Jian Hao       | Developer                 |
| Kevan Oo Jet Kai   | Developer                 |
| Elgin Song Zhanyi  | Developer                 |
| Arin Ng Ning       | Developer                 |
