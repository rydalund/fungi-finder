# 🍄 FungiFind — Mushroom Identifier App

FungiFind is a mobile application built with **Expo** that allows users to identify mushrooms by taking photos and saving their locations using GPS coordinates. The app leverages machine learning models for mushroom identification and communicates with an API to store and manage findings.

> ⚠️ **Disclaimer**: This app is for educational purposes only. Mushroom identification results should **not** be relied upon for determining edibility or safety.

## Features

* **Mushroom Identification**: Capture photos of mushrooms and identify them using a machine learning model.
* **Location Tracking**: Automatically save GPS coordinates for each identified mushroom.
* **Find History**: View and manage previously identified mushrooms and their locations.
* **Clean UI**: Simple and intuitive interface for capturing images and viewing results.

## Table of Contents

* [Installation](#installation)
* [Usage](#usage)
* [Contributing](CONTRIBUTING.md)
* [License](LICENSE.md)

## Installation

1. **Install Node.js**
   Download and install Node.js from [nodejs.org](https://nodejs.org/).

2. **Clone the Repository**:

   ```bash
   git clone https://github.com/rydalund/fungi-finder
   ```

3. **Navigate to the Project Directory**:

   ```bash
   cd fungi-finder
   ```

4. **Install Dependencies**:

   ```bash
   npm install
   ```

## Usage

1. **Start the App**:

   ```bash
   npx expo start
   ```

2. **Run on a Device or Emulator**:

   * Scan the QR code using the **Expo Go** app on your mobile device.
   * Or run the app on an Android emulator or iOS simulator.

3. **Identify a Mushroom**:

   * Open the app and navigate to the **Identify** tab.
   * Take a photo of a mushroom.
   * View the identification result along with the GPS location.

4. **View Saved Finds**:

   * Go to the **Finds** tab to browse all previously identified mushrooms and their locations.

## Project Structure (Optional)

```
FungiFind/
├── assets/
├── components/
├── screens/
├── services/
├── App.js
└── package.json
```
