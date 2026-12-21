# Terrarium — How It Works (for reimplementation)

## Core idea
A live QML playground: edit QML text -> serve it over a local HTTP endpoint -> reload a preview `Loader` from that URL. This avoids writing temp files and lets the QML engine fetch/parse the current buffer.

## Components

- **App entry (`src/main.cpp`)**: Qt Quick app (`QQmlApplicationEngine`), registers QML types `HttpServer`/`DocumentHandler`/`HttpRequest`/`HttpResponse`, exposes context props `platform`, `platformIP` (first non-loopback IPv4), and `Grabber` (`QuickItemGrabber`).
- **Main UI (`qml/main.qml`)**: `Window` with two panes:
  - Editor: `TextEdit` + line numbers + current-line highlight.
  - Preview: `Loader` (`id: viewLoader`) that loads QML from the local server.
  - `NaviBar` toggles split/editor/view states; `Timer` (500ms debounce) triggers reload.
- **Embedded HTTP server (`qml/HttpServer.qml` + vendored `qhttpserver/src/*`)**: listens on `platformIP:5000`.
  - `GET /?...` -> `200`, body = current `editor.text` (QML source).
  - `GET /update?...` -> decodes URL payload, replaces `editor.text`, responds `200`, reloads preview (remote update hook).
  - else -> `404`.
- **Editor intelligence (`src/documenthandler.{h,cpp}`, `src/qmlhighlighter.{h,cpp}`)**: `DocumentHandler` attaches to `TextEdit`'s `QQuickTextDocument` and installs `QMLHighlighter` (`QSyntaxHighlighter`) for basic QML/token highlighting.
- **Persistence**: `QtQuick.LocalStorage` SQLite DB (`terrarium`, table `previous`) saves/restores last editor content on exit/start.
- **Error handling**: on `Loader.Error`, show parsed `Line: N` message, mark that gutter line red; if error contains `Connection refused`, recreate the HTTP server and retry.
- **Utility (`src/quickitemgrabber.{h,cpp}`)**: grabs a `QQuickItem` to `QImage`/file (exposed to QML as `Grabber`).

## Runtime flow
1. Startup creates HTTP server component, starts timer, restores saved text from LocalStorage.
2. User types -> `TextEdit.onTextChanged` restarts 500ms debounce timer.
3. Timer fires `reloadView()`: `viewLoader.setSource('http://' + platformIP + ':5000/?' + Math.random())` (cache-bust).
4. QML engine requests that URL; server responds with current editor buffer; loader renders it.
5. On parse/runtime load error, UI surfaces error + line; on destroy, content is saved.

## Reimplementation notes
- Keep the preview isolated via URL-loaded `Loader` (or equivalent) so reload replaces the component cleanly; debounce edits.
- Serve the in-memory buffer (not a file) for instant feedback; include cache-busting.
- Provide line-number extraction from loader/runtime errors and map back to editor.
- Expose platform/network info needed to bind/reach the local server; handle server restart on connection failure.
- For Qt6 port: move to `QQmlApplicationEngine` only, `QRegularExpression` highlighter, `qtHaveModule(webenginequick)` if needed, Qt6 QML imports/GraphicalEffects replacement, and remove pre-Qt5.4 grabber/private-API paths. Build is qmake (`terrarium-app.pro`); qhttpserver sources are compiled directly into the app.
