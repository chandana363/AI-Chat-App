# AI Chat Mobile Application

A production-ready AI Chat Mobile Application built with a Flutter app and a Node.js/Express backend. 
It connects to the OpenAI API to generate AI responses.
The Flutter code strictly adheres to Clean Architecture principles and utilizes Riverpod for state management.

## Project Overview

- **Mobile App**: Flutter application with an intuitive, scrolling chat interface, typing indicators, auto-scroll behavior, and dark mode support.
- **Backend**: Node.js API with Express that acts as a secure bridge to the OpenAI API.

## Folder Structure Explanation

### `backend/`
- `.env`: Environment variables (API Keys, PORT).
- `server.js`: Express application setup and routing.
- `routes/chat.js`: The `/api/chat` POST route handler.
- `services/aiService.js`: Integration with the OpenAI SDK.

### `mobile_app/`
Adheres to Feature-Driven Clean Architecture.
- `lib/main.dart`: Application entry point and top-level settings.
- `lib/core/`: Application-wide utilities.
  - `constants/api_constants.dart`: Network endpoints and timeouts.
  - `theme/app_theme.dart`: Centralized color themes, bubble colors, and dark mode setup.
  - `widgets/error_snackbar.dart`: Reusable UI element for exceptions.
- `lib/features/chat/`: The main Chat feature domain.
  - `data/`: Interfaces with the backend.
    - `services/api_service.dart`: HTTP client wrapper for the backend.
    - `repositories/chat_repository_impl.dart`: Concrete implementation of the Chat Repository.
  - `domain/`: Business logic rules.
    - `models/message_model.dart`: Structure of user/AI messages.
    - `repositories/chat_repository.dart`: Abstract repository interface.
  - `presentation/`: Riverpod State management and UI components.
    - `providers/chat_provider.dart`: `StateNotifier` that manages the chat history list and API loading states.
    - `screens/chat_screen.dart`: Main scrolling ListView with all widgets combined.
    - `widgets/`: Includes `chat_bubble.dart`, `chat_input_field.dart`, and `typing_indicator.dart`.

## Setup Steps

### 1. Backend Setup

1. Open a terminal and navigate to the backend folder:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file based on the template:
   ```bash
   cp .env.example .env
   ```
4. **How to add OpenAI API key**: Open `.env` and fill in `OPENAI_API_KEY=your_actual_key_here`.

### 2. Flutter App Setup

1. Make sure Flutter is installed and recognized on your system `PATH`.
2. Open a terminal and navigate to the mobile app folder:
   ```bash
   cd mobile_app
   ```
3. Get Flutter dependencies:
   ```bash
   flutter pub get
   ```

## How to Run the App

1. **Run Backend**:
   Inside the `backend` folder, run:
   ```bash
   npm start
   ```
   (Wait for the console message: `Server is running on port 3000`).

2. **Run Flutter App**:
   Inside the `mobile_app` folder, start the application:
   ```bash
   flutter run
   ```
   *(Note: The Android Emulator routes `localhost` requests through `10.0.2.2`. This is pre-configured in `lib/core/constants/api_constants.dart`.)*

## Notes on Architecture

- **State Management**: Using `Riverpod` makes observing message changes and loading states highly scalable and boilerplate-free.
- **Provider Injection**: Repositories and Services are provided via a `ProviderScope` tree making them highly mockable for unit testing.
- **Modularity**: The OpenAI logic is isolated in `aiService.js`, meaning switching to Gemini or Claude only requires altering that specific Node file rather than modifying any mobile app logic.
