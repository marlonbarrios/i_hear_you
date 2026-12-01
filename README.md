# I Hear You

**Live captions for people who are hard of hearing.** You open it, tap one button, and whatever anyone says shows up as very large text on the screen.

Designed and created by [Marlon Barrios Solano](https://marlonbarrios.github.io).

### ▶️ Open the app: **https://marlonbarrios.github.io/i_hear_you/**

<p>
  <img src="screenshots/1-welcome.jpg" width="200" alt="Welcome screen">
  <img src="screenshots/2-listening.jpg" width="200" alt="Listening: words appear as people speak">
  <img src="screenshots/4-saved-board.jpg" width="200" alt="Saved messages board">
</p>

- **Free.** It uses the speech recognition built into the browser, so there's no account, API key or subscription.
- **Light.** It's a single page of about 15 KB with nothing else to download, so it opens instantly, even on a slow connection.
- **Simple.** One big button starts listening, and the words appear in big letters.

---

## How to use it

### 1. Start listening
Tap the green **🎤 Escuchar** button. The first time, the phone or computer asks for permission to use the microphone. Tap **Allow**.

<img src="screenshots/1-welcome.jpg" width="260" alt="Welcome screen">

### 2. Read what people say
Whoever is talking can just talk. The app keeps listening through pauses until you tap **⏹ Parar** (stop).

- **Yellow text** at the bottom is what's being said right now. It can still change as the person keeps talking.
- **White text** is a finished sentence.
- **Gray text** is an older sentence.

<img src="screenshots/2-listening.jpg" width="260" alt="Live captions while listening">

### 3. Save important messages 📌
Everything someone says without a long pause (about 4 seconds) is grouped into one **message**, with the time it started shown above it. Tap a message to save **all of it**, for example a doctor's appointment with all its details. It gets a 📌 and turns yellow. If the person keeps talking, the saved copy keeps growing until they pause. Tap it again to un-save it.

<img src="screenshots/3-pinned.jpg" width="260" alt="A pinned message">

### 4. See saved messages
Tap the **📌** button to open **Guardados** (saved). Each saved message shows the **day, date and time** it was said, then the first three lines of the message. Tap a message (or **▾ Ver todo** / **Show all**) to open the whole thing, and tap again to close it. Tap **🗑 Borrar** to delete one.

<p>
  <img src="screenshots/4-saved-board.jpg" width="240" alt="Saved messages, collapsed">
  <img src="screenshots/8-saved-expanded.jpg" width="240" alt="A saved message opened in full">
</p>

### 5. Make it comfortable

| Button | What it does |
|---|---|
| **A− / A+** | Makes the text smaller or bigger |
| **☀️ / 🌙** | Switches between dark mode (default) and light mode |
| **🗑** | Clears the conversation from the screen (saved messages stay) |
| **ℹ️** | Opens the **About** page |
| **ES / ES-US / EN** | Language being spoken: Spanish, US Spanish or English. The app understands one language at a time, so pick the one being spoken. **The whole app switches language too:** EN shows every button and page in English, and ES / ES-US in Spanish. |

The app remembers all of these settings.

<img src="screenshots/5-light-mode.jpg" width="260" alt="Light mode">

### 6. About
Tap **ℹ️** to read who made the app, and why.

<p>
  <img src="screenshots/7-about-es.jpg" width="240" alt="About page in Spanish">
  <img src="screenshots/6-about-en.jpg" width="240" alt="About page in English">
</p>

---

## The story behind it

This app is a small gift to my aunt, a wonderful elder who is having difficulty hearing. I hope it helps her and our family communicate, and keep sharing care and love.

*Marlon Barrios Solano*

---

## Install it like an app (one time)

The app is online at **https://marlonbarrios.github.io/i_hear_you/**. You can install it so it opens from its own icon, in its own window, with no browser address bar.

### On a phone or tablet
- **iPhone/iPad:** open the link in **Safari** → tap **Share** → **Add to Home Screen**.
- **Android:** open the link in **Chrome** → tap **⋮** → **Add to Home screen** (or **Install app**).

The **I Hear You** icon will be on the home screen. Tap it, then tap **Escuchar**.

### As a Chrome app on a computer (Mac, Windows, Chromebook)
1. Open https://marlonbarrios.github.io/i_hear_you/ in **Chrome**.
2. Click the **install icon** (a small screen with a down arrow) at the right end of the address bar.
   If you don't see it, open the **⋮** menu → **Cast, save, and share** → **Install page as app…** (in older versions of Chrome: **⋮** → **Install I Hear You…**).
3. Click **Install**.

**I Hear You** opens in its own window and shows up like any other app: in the Dock or Launchpad on a Mac, in the Start menu on Windows, and in the launcher on a Chromebook. You can pin it so it's always one click away. To remove it, open the app, click **⋮** at the top of its window, and choose **Uninstall**.

The first time, allow the microphone when Chrome asks.

Microsoft **Edge** can install it the same way: **⋯** menu → **Apps** → **Install this site as an app**.

## Host your own copy

The microphone only works on a secure (**https**) web address, so a copy of the app has to be online. Both options below are free.

**Option A: Netlify Drop (easiest)**
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. You'll get a link like `https://something.netlify.app`. Create a free account if you want the link to stay up.

**Option B: GitHub Pages**
1. Put this folder in a GitHub repository.
2. Go to *Settings → Pages*, choose the `main` branch, and save.
3. The link will look like `https://your-username.github.io/repository-name/`.

## Try it locally

```bash
cd ~/Desktop/subtitulos && python3 -m http.server 8770
```

Then open http://localhost:8770 in **Chrome**.

---

## Good to know

| | |
|---|---|
| **Works in** | Chrome (computer or Android), Safari (iPhone/iPad), Edge |
| **Doesn't work in** | Firefox (it has no speech recognition) |
| **Internet** | Chrome sends the audio to Google to turn it into text, so it needs a connection. Recent iPhones can do some of it on the device. |
| **Privacy** | Saved messages stay only on that phone or computer and are never uploaded. Clearing the browser's data erases them. |
| **Screen** | The screen stays on while the app is listening. |
| **Accuracy** | Works best with one person talking at a time, close to the phone, without much background noise. |

### Tips
- Put the phone on the table between her and the person talking, with the microphone side facing them.
- If the words stop appearing, tap **Parar**, then **Escuchar** again.
- If it shows a "permite el micrófono" (allow the microphone) message, turn on microphone access for the browser in the phone's settings.

## Files

```
index.html            the whole app (HTML + CSS + JavaScript)
manifest.webmanifest  lets it be installed like an app
icon.svg              home-screen icon
screenshots/          images for this README
LICENSE               MIT license
```

## License

[MIT](LICENSE) © 2026 [Marlon Barrios Solano](https://marlonbarrios.github.io)
