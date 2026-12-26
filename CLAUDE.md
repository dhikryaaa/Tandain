# Tandain

A simple to-do app, like Microsoft To Do, for Windows, Linux and Android.
It is a personal app for one user, and a project for learning Flutter.

## How to help

The owner of this repo is learning Flutter and wants to write the app
themselves, step by step. There is no deadline.

- Explain and guide first. Don't write or edit app code unless asked to.
- When asked for code, show the smallest piece that answers the question and say
  what each new part does.
- Work on one small thing at a time. Don't jump ahead to later roadmap steps.
- When there is an error, help find the cause before giving the fix.
- When reviewing code, point out the most important thing or two first.

## Roadmap

1. Basic offline app
   1. Run the Flutter starter app
   2. Show a fixed list of tasks (widgets)
   3. Add tasks and tick them off (state)
   4. Save tasks on the device, so they survive a restart
   5. Multiple lists and due dates
2. Sync between devices through Supabase
3. Reminders on every device, and installers

Later ideas: repeating tasks, subtasks, shared lists.

## Technical notes

- Built with Flutter and Dart. Developed on Linux Mint.
- The app must work offline. Each device keeps its own copy of the data, and
  Supabase is only for syncing.
- Current Flutter projects import `package:material_ui/material_ui.dart`. Older
  tutorials use `package:flutter/material.dart`, which is now deprecated.
- `flutter_local_notifications` can't schedule reminders on Linux, so the app has
  to keep running in the background there.
- Never commit Supabase secret or service-role keys. This repo is public.

## Commands

```sh
flutter run -d linux   # run the app; press r to hot reload, q to quit
flutter analyze        # check the code for problems
flutter test           # run the tests
dart format .          # tidy the formatting
```
