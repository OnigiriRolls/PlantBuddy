# PlantBuddy

PlantBuddy is an Android application that identifies flowers from photos using on-device machine learning.

The app uses four TensorFlow Lite models to analyze a camera photo and combine their predictions, providing the best match or alternative suggestions.

## Features

- **Flower identification:** Capture a flower photo using the device camera.
- **On-device inference:** Run four TensorFlow Lite models directly on the device.
- **Combined predictions:** Aggregate model results to provide the best match or alternative suggestions.
- **Offline functionality:** No backend or internet connection is required for flower identification.
- **User interface:** Includes a guided scanning screen, loading animation, and results screen.

## Screenshots

### Main Screen

<img src="screenshots/main_page.jpg" width="180" height="389,83" alt="Main Screen">

### Loading Screen

<img src="screenshots/loading.jpg" width="180" height="389,83" alt="Loading Screen">

### Result Screen

<img src="screenshots/result.jpg" width="180" height="389,83" alt="Result Screen">

## Machine Learning

- **Models:** Four TensorFlow Lite classifiers are bundled:
  - MobileNet
  - EfficientNet
  - ResNet
  - ConvNet (own model)
- **Labels:** `oxford_labels.json` maps 102 flower names to the model output indices.
- **Preprocessing and runtime:** Images are resized to 224 x 224 and normalized using model-specific mean and standard deviation values.
- **Prediction combination:** Each model returns its top five labels. `ModelManager` sums scores for each label across models and counts high-confidence votes (at least 90%). If the leading label has at least two high-confidence votes, it is shown alone; otherwise the top candidates are displayed as alternatives.

## Technologies

- **Language:** Java
- **Platform:** Android
- **Machine learning:** TensorFlow Lite
- **UI:** XML, AndroidX, Material Components
- **Build:** Gradle

## Project Structure

The main components include:

- **MainActivity:** Handles camera capture and the flower identification flow.
- **ModelManager:** Runs the models and combines their predictions.
- **MlResultActivity:** Displays the identification results.

## Getting Started

1. Clone the repository.
2. Open the project in Android Studio.
3. Let Gradle sync the project.
4. Run the app on an Android device or emulator (Android 9 or newer).
5. Grant camera permission and take a photo of a flower.

## Development Branches

The repository also preserves two experimental versions:

- **`feature/plants_collection`:** An early prototype of a Plants Collection screen, displaying a paginated list of plants with names and thumbnails.
- **`version/lite`:** A lightweight standalone version of the app that uses only the MobileNet TensorFlow Lite model instead of four, while retaining the camera capture and flower identification functionality.

## Project Status

PlantBuddy is an academic project created in 2024 and is no longer actively maintained.
