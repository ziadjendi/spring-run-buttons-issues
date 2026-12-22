# Changelog

## 0.3.2

- Gradle builds with several modules: Run starts only the app you picked. For the app at the root, `bootRun` also ran in
  modules that apply the Spring Boot plugin.
- Library modules that switch `bootJar` off are no longer offered as apps.
- Settings can now be different for each folder in a window with several folders. The two settings for the
  status bar still count for the whole window.
- No more warnings about them in the editor's log.

## 0.3.1

- Cursor hides extension buttons in the editor title bar by default. The extension now offers once to pin its buttons there (only with your OK, through Cursor's `cursor.general.pinnedTitleActions` setting), and the new command **Spring: Show Buttons in the Editor Title Bar (Cursor)** does the same at any time, and so does a pin button in the Spring panel's title, shown until the buttons are pinned.
- The output panel logs which app the open file belongs to.

## 0.3.0

- New **Spring Boot panel** in the activity bar: one row per app with its state and configuration, inline Run, Debug, Restart, Restart in Debug Mode or without the debugger, Open in browser, Logs and Stop, and the app's configurations as children (click to select). It can be moved to the bottom panel.
- **Editor title buttons** now appear on any file inside an app's folder and start that file's app. While an app runs they show Restart, Stop and Open in browser, with Logs and the mode switch in the `…` menu.
- **Run is a plain process again**, without a debug session, so the debug toolbar no longer appears for Run. Debug keeps the debug session and Cursor's debug toolbar for stepping; that toolbar gains Restart without Debugger, Open App in Browser and Show App Logs.
- **Open App in Browser** uses the address the app prints at startup (port and context path), or `--server.port`, `SERVER_PORT` or 8080 before that.
- Starting a different app while one runs asks before stopping it.
- The selected configuration is remembered per app.

## 0.2.0

- Run and Debug start a `springboot` debug session, so the floating debug toolbar (Restart, Stop) appears for Run too. In Debug mode the JVM debugger is attached as a child session in the same toolbar.
- Apps appear in the Run and Debug view under **Spring Boot…**, and `launch.json` accepts `"type": "springboot"` entries with `app`, `configuration` and `mode`.
- Starting the app that is already running restarts it without asking.
- Run configurations can live in `.vscode/spring-run.json` in the project folder, checked against a small schema. **Edit configurations…** opens (and creates) that file. Configurations in the `springButtons.configurations` setting still work and come after the file's.
- Help for writing configurations: ready-made entries on Ctrl+Space, hover text with examples for every field, and a guide (gear button, then **How to write configurations**, or the command **Spring: How to Write Run Configurations**). A new or empty file opens with the ready-made entries already showing.
- Fix: **Edit configurations…** froze Cursor. It used to open the settings or `.code-workspace` file, and Cursor locks up while loading the full settings schema for those files.

## 0.1.2

- Status bar buttons are coloured by default: Run green, Debug orange, Stop red. New setting `springButtons.coloredButtons` and theme colours `springButtons.runForeground` and `springButtons.debugForeground`.
- In a workspace with several apps, a status bar button shows the selected app; click it to switch.
- The gear button opens one menu with the configurations, Switch app and Edit configurations. The menu always closes cleanly when dismissed.

## 0.1.1

- The configuration button shows the configuration a Run will use, or "Choose configuration" when there are several and none is selected.
- Starting an app closes the terminal of the previous, already stopped run.

## 0.1.0

- Run, Debug and Stop buttons that appear only in Spring Boot workspaces (Kotlin or Java, Gradle or Maven).
- Debug starts the app waiting on port 5005 and attaches the JetBrains Kotlin debugger, or Debugger for Java.
- Run configurations with Spring profiles, environment variables, an env file, program arguments and build tool arguments.
- Multi-module Gradle builds run the module's `bootRun` task.
