# Clueless Closet

Clueless Closet is a Flutter wardrobe and outfit recommendation app inspired by the outfit-selection concept from *Clueless*. It helps users digitize their closet, generate personalized outfits, track what they wear, save favorites, and adapt recommendations based on occasion, season, recent history, and local weather.

## Features

- Digital wardrobe with clothing photos
- Add photos from camera or gallery
- Edit and delete clothing items
- Persistent local storage with SQLite
- Smart outfit generation
- Color and style compatibility scoring
- Occasion-aware recommendations
- Season-aware recommendations
- Weather-aware outfit scoring
- Device-location-based local weather
- Warmth-level and rain-suitability metadata
- Recent-outfit avoidance
- Controlled recommendation variety
- Favorite outfits
- Outfit history
- Clueless-inspired outfit selection animation
- BLoC-based shared state management
- Automated unit, BLoC, and widget tests

## Recommendation Engine

The recommendation engine evaluates combinations of tops, bottoms, and shoes using several factors:

- color compatibility
- style compatibility
- occasion suitability
- season suitability
- temperature and warmth compatibility
- rain suitability and water resistance
- recent-wear penalties

The highest-quality candidates are ranked, and the app introduces controlled randomness among strong recommendations to provide variety without sacrificing relevance.

## Architecture

The app uses a layered Flutter structure:

```text
UI
↓
BLoC
↓
Services
↓
SQLite / Weather API / Device Location
```

### State Management

`flutter_bloc` is used to manage shared wardrobe, favorite, and history state across the application.

### Persistence

`sqflite` stores:

- clothing items
- favorite outfits
- outfit history

Clothing images selected by users are copied into permanent application storage.

### Weather

The app uses the device's current location to retrieve weather data from Open-Meteo. Weather data influences outfit scoring but remains optional, so the recommendation engine still works if location or network access is unavailable.

## Tech Stack

- Flutter
- Dart
- BLoC / flutter_bloc
- SQLite / sqflite
- Open-Meteo API
- geolocator
- image_picker
- path_provider
- HTTP
- bloc_test
- mocktail

## Project Structure

```text
lib/
├── bloc/
├── models/
├── screens/
├── services/
├── theme/
├── widgets/
└── main.dart
```

## Testing

The project includes automated tests for:

- model serialization
- copyWith behavior
- recommendation generation
- weather scoring
- recent-wear penalties
- BLoC state transitions
- error handling
- reusable widgets

Run:

```bash
flutter test
```

Static analysis:

```bash
flutter analyze
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Fenet004/clueless_closet.git
```

Install dependencies:

```bash
flutter pub get
```

Run the app:

```bash
flutter run
```

## Permissions

The app requests location access while in use so it can provide local weather-aware recommendations.

Location is not stored in the application's SQLite database.


## Future Improvements

Potential future improvements include:

- richer clothing categories such as outerwear
- cloud synchronization
- multi-occasion clothing tags
- more advanced recommendation models
- AI stylist functionality

## Disclaimer

Clueless Closet is an independent portfolio project inspired by the general outfit-selection concept seen in *Clueless*. It is not affiliated with or endorsed by the film or its rights holders.