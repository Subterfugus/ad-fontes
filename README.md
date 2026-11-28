<p align="center">
  <img src="docs/icon.png" width="112" alt="">
</p>

<h1 align="center">Ad Fontes</h1>

<p align="center">
  The ESV, the church fathers on every verse, the Reformers and the confessions alongside,<br>
  and your own notes, study plans, prayers and memory verses. For Windows and Android.
</p>

<p align="center">
  <a href="https://github.com/Subterfugus/ad-fontes/releases/latest/download/Ad-Fontes-Setup.exe"><img src="docs/download/windows.svg" width="260" alt="Download for Windows"></a>
  &nbsp;
  <a href="https://github.com/Subterfugus/ad-fontes/releases/latest/download/Ad-Fontes.apk"><img src="docs/download/android.svg" width="260" alt="Download for Android"></a>
</p>

<p align="center">
  <a href="https://github.com/Subterfugus/ad-fontes/releases/latest">Latest release and changes</a>
</p>

## What you need

- A Windows PC. It holds the library and runs the assistant, so the phone app needs it too.
- A Claude plan or a ChatGPT plan, signed in on that PC:
  - Claude: install [Claude Code](https://claude.com/claude-code), then run `claude auth login`.
  - ChatGPT: install [Codex](https://developers.openai.com/codex/cli), then run `codex login`.
- A free ESV API key from [api.esv.org](https://api.esv.org/). The app's setup takes you to the page.

Optional:

- An Android phone, with [Tailscale](https://tailscale.com/download) on the phone and the PC so the phone can reach the PC from anywhere.
- A free Cloudflare account, if you want your notes synced between the PC and the phone.

## Install

**Windows.** Run `Ad-Fontes-Setup.exe`. It installs for your account only, so it doesn't ask
for an administrator. The installer isn't code-signed, so Windows may say it protected your
PC: choose **More info**, then **Run anyway**.

**First run.** The app checks that Claude Code or Codex is signed in, and then the assistant
walks you through the rest: the ESV key, downloading the library (about 390 MB), and, if you
want them, Tailscale, the phone and sync. Every step except the ESV key and the library can
be skipped, and you can come back to it under Settings, **Set up with the assistant**.

**Android.** Open `Ad-Fontes.apk` on the phone and allow your browser or Files app to install
apps when Android asks. Then pair the phone with the PC using the six-digit code the PC shows.

## Updates

Both apps check this page for a new version when they start and once a day. They tell you
when there is one and install it when you tap **Update**. The library is updated the same
way, by the PC.

## Where your things are kept

- Your notes, prayers, plans and memory verses are on your own devices. If you turn sync on,
  they also go to a Cloudflare account that belongs to you.
- Your ESV key and any other keys are stored on your PC and are never sent to anyone but the
  service they belong to.
- The assistant runs on your own Claude or ChatGPT plan, through the Claude Code or Codex
  already signed in on your PC.
- Nothing is sent to the author of this app.

## Scripture

Scripture quotations are from the ESV® Bible (The Holy Bible, English Standard Version®),
© 2001 by Crossway, a publishing ministry of Good News Publishers. Used by permission. All
rights reserved. The ESV text is fetched from api.esv.org with your own key and is not
included in this app or its downloads. Your use of the ESV API is under
[Crossway's terms](https://api.esv.org/), which you accept when you create your key.

## Licences

- The app is released under the [MIT licence](LICENSE). It is free and not for sale.
- The library comes from many sources, each with its own terms: see [CREDITS.md](CREDITS.md).
  The word-tagging data is licensed for non-commercial use only.
- The software built into the app is listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
