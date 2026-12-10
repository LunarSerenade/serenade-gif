# Serenade GIF

Turn a video or an animated GIF into a sprite-sheet texture and the
`llSetTextureAnim` script that plays it, for use in the Second Life®
virtual world.

**[Download the latest version](https://github.com/LunarSerenade/serenade-gif/releases/latest)**

Windows 10 / 11, 64-bit. No installer. Each release carries the program
two ways, and they are the same program:

- **`Serenade.GIF.exe`** on its own. Download it and run it. On launch it
  writes a folder named `Serenade GIF licences` beside itself, holding the
  notices and licence texts listed below. If the folder it is sitting in
  cannot be written to, it uses `%LOCALAPPDATA%\Serenade\serenade-gif\licences` instead, and the
  **Licences** button in the toolbar shows the same documents either way.
- **`Serenade.GIF.rar`**, the same `.exe` with `NOTICE.txt`,
  `EULA.txt`, a short `Guide.txt` and the `licenses` folder already
  unpacked next to it. Take this one if you have the author's permission
  to pass the program on, because those files have to travel with it,
  and so does access to the FFmpeg source (`ffmpeg-7.1.5.tar.xz`,
  `zlib-1.3.1-source.zip` and `mingw-w64-gcc-runtime-source.zip` on each
  release), which the LGPL requires of anyone passing FFmpeg on.
  Passing on the program itself needs that permission (see REDISTRIBUTION
  in the EULA); the open-source components inside it carry their own,
  broader rights that no permission of the author's can limit.

---

## Updates

The app checks this repository for a newer release a few seconds after it
starts. When one exists a strip appears at the top of the window; from
there you can read the release notes and let it install and restart
itself, or skip the version. You can also ask at any time with the
**Check for Updates** button in the toolbar. Untick **Auto-check** beside
it and the app connects only when you press that button (if a withdrawal
was already recorded on the machine, it asks before checking); you then
also will not hear about security notices or a withdrawal until you check.

The check is a read of two public files in this repository, the release
list and `status.json`. No account and nothing about the files you
process is sent. Each request carries the app's name and version (for
example `SerenadeGIF/2.0.0`), and, as with any internet request, your IP
address reaches GitHub. If the check fails, the app carries on normally,
unless a withdrawal was already recorded on that machine.

An in-app update replaces the program file only. If your copy came as the
`.rar`, the `NOTICE.txt`, `EULA.txt` and `licenses` folder beside it are
left as they were and may fall behind. The copies in the `Serenade GIF
licences` folder are rewritten every launch and are the ones that match
what you are actually running.

## What this repository holds

Serenade GIF is not open source; the source is not published here. This
repository is the distribution point:

- **Releases**, holding the `.exe` and the `.rar` for each version, plus
  the FFmpeg, zlib and runtime source described under Open-source
  components.
- **`status.json`**, a small file the app reads a few seconds after launch
  (while Auto-check is ticked) and whenever you press Check for Updates, so
  we can post a
  notice, or withdraw the software (every version at once), without
  shipping a new one.

Bug reports and feature requests are welcome in
[Issues](https://github.com/LunarSerenade/serenade-gif/issues).

## Open-source components

Serenade GIF's own code is closed, but the program is built on open-source
software and ships some of it inside the executable: FFmpeg (as a separate
`ffmpeg.exe`, with zlib and the mingw-w64 and GCC runtimes built into it),
the Rust standard library and a number of Rust crates.
Every one of them is named, attributed and licensed in `NOTICE.txt`, with
the full licence text of each in the `licenses` folder. Both travel with the download, and the program
itself has a **Licences** button in the toolbar that shows all of them
without leaving the app.

The bundled `ffmpeg.exe` is covered by the GNU Lesser General Public
License version 2.1 or, at your option, any later version. That licence carries obligations this repository has to
meet, so to be explicit about them:

- **Source.** The FFmpeg source for the bundled `ffmpeg.exe` is the
  unmodified official FFmpeg 7.1.5 release, attached to each release here
  as `ffmpeg-7.1.5.tar.xz` (with its upstream signature `.asc`), so the
  source sits in the same place as the binary. Nothing in it is patched.
  It is a static build, so zlib 1.3.1 and the mingw-w64 and GCC runtimes
  are compiled into it as well. Their source sits beside it on each
  release: `zlib-1.3.1-source.zip` and `mingw-w64-gcc-runtime-source.zip`,
  the exact Ubuntu source packages they were built from. `NOTICE.txt`
  names them and carries a written offer, good for three years, covering
  all of that source. The script the `ffmpeg.exe` was built with ships
  inside the program as `licenses/FFmpeg-build-script.txt`.
- **Replacing FFmpeg.** No FFmpeg code runs inside the program: `ffmpeg.exe`
  is a separate program it starts. The app writes it to
  `%LOCALAPPDATA%\Serenade\serenade-gif\bin` on first run, where you can
  copy it. Set `SERENADE_FFMPEG` to your own `ffmpeg.exe` (or put one beside
  the app) and the app uses that in place of the bundled one. Requests go
  through Issues. 1.x releases also carried a relink kit; 2.0 has nothing
  linked in that needs one.
- **Modification and reverse engineering.** The EULA permits you to modify
  your own copy for your own use and to reverse engineer it as far as
  needed to debug those modifications, and permits extracting any bundled
  third-party component out of the executable and redistributing it under
  its own licence. A withdrawal of the software does not take the first
  permission back (see the EULA), and the second comes from those
  components' own licences, so it is not the author's to withdraw.
  The components that are not open source (the Microsoft runtime code
  linked into the program and the click sound) keep their own
  restrictions.

## Legal

Second Life, SL, and inSL are trademarks of Linden Research, Inc.
Linden Lab® is also a trademark of Linden Research, Inc. SerenadeSL,
Serenade and Serenade GIF are not affiliated with or sponsored by
Linden Research.

Use of the software is governed by the EULA included with the download.
