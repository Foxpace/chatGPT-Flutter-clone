<p align="center">
  <img src="docs/images/readme/icon.svg" width="132" alt="ChatGPT Flutter clone icon">
</p>

<h1 align="center">ChatGPT Flutter clone</h1>

<p align="center">
  Follow a message from a Flutter chat screen to an HTTP request and back.
</p>

<p align="center">
  <img alt="UI Flutter" src="https://img.shields.io/badge/UI-Flutter-02569B?logo=flutter&amp;logoColor=white">
  <img alt="State Cubit" src="https://img.shields.io/badge/State-Cubit-5342B5">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-228363"></a>
</p>

## The idea

What should a chat screen show while it waits for a reply? The sample adds the outgoing message immediately, ignores another send while loading, and updates the conversation when the request succeeds or fails.

<p align="center">
  <img src="result.gif" width="300" alt="Demo of the Flutter chat conversation">
</p>

## Follow a message

1. [The chat screen](lib/main_screen.dart) displays the conversation.
2. [ChatBloc](lib/chat_bloc.dart) is a Cubit that emits `ChatLoading`, then `ChatContent` or `ChatError`.
3. [ChatGptRepo](lib/repo/chat_gpt_repo.dart) converts the conversation to JSON and posts it to the Chat Completions endpoint.

## Run the UI

With the Flutter SDK installed and a device or emulator connected, run the following from the project root.

```sh
flutter pub get
flutter run
```

> [!WARNING]
> This teaching example reads `ChatGptSecret.privateKey` from client code. Leave the key empty and keep real credentials out of the app and Git. A live reply requires authentication and access to the model configured in the repository.

To experiment without a live call, implement [ChatRepo](lib/repo/chat_repo.dart) with a fixed reply and pass it to `ChatBloc`. For a deployed app, send requests through your own backend and keep credentials there.
