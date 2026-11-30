# Hailey Miser · Portfolio

My portfolio website: a drawer of index-tab files. Each section is a folder you open by its tab.

Everything lives in one file, `index.html`. Photos go in the `images/` folder.

## See it live

The site is live at:

https://haileymiser.github.io

Every change saved to `main` goes live in about a minute.

## Opening animation

Visitors start on a photo of a vintage walnut desk (`images/desk-wide-*.jpg` on wide screens, `images/desk-tall-*.jpg` on phones, full resolution). Clicking the stack of files (or "Open the files") zooms in and tilts to an overhead photo of the desk (`images/desk-top-*.jpg`), where the eight folders sit in a stack on the clear desk and then spread out. Clicking a folder opens that section.

- It plays once per visit. The **Home** button in the bottom bar replays it any time.
- Links that go straight to a folder (like `https://haileymiser.github.io/#ama`) skip the intro.
- To use a different opening photo, replace the files in `images/` with the same names. If the file stack is somewhere else in the new photo, the pin position is set in `index.html`: search for `FX = tall ?`.

## Navigation bar

A bar at the bottom of the portfolio has **Home** (the opening photo), **Desk** (pick another folder) and **All files** (a menu of every section). Its labels are in `index.html`: search for `class="hm-nav"`.

## Edit text

1. Open `index.html` on GitHub and click the pencil icon (or press `.` to open the web editor).
2. Search (Ctrl/Cmd + F) for the words you want to change and type over them.
3. Click **Commit changes**.

Each folder starts with a comment, so you can jump straight to it:

| Folder | Search for |
|---|---|
| Cover | `<!-- 00 Cover -->` |
| Results | `<!-- 01 Results -->` |
| Case studies | `<!-- 02 Case studies -->` |
| Social & design | `<!-- 03 Social media + graphic design -->` |
| AMA spotlight | `<!-- 04 AMA -->` |
| Experience | `<!-- 05 Experience -->` |
| About | `<!-- 06 About -->` |
| Contact | `<!-- 07 Contact -->` |

Lines marked `class="todo"` are notes for details still to add. Replace the text, or delete the whole `<p class="todo">…</p>` line.

## Add a photo

1. Upload the photo to the `images/` folder (Add file → Upload files). Use short names without spaces, like `ama-board.jpg`.
2. In `index.html`, find the placeholder, for example:
   ```html
   <div class="ph r43"><span>IMG_01<small>Chapter or board photo · 4:3</small></span></div>
   ```
3. Replace the `<span>…</span>` part with your image:
   ```html
   <div class="ph r43"><img src="images/ama-board.jpg" alt="AMA executive board at FSU"></div>
   ```

The frame crops the photo to fit, so any size works. Placeholder shapes: `r34` portrait 3:4, `r45` social post 4:5, `r43` landscape 4:3, `r11` square, `r916` story 9:16, `r169` banner 16:9.

## Change colors

The nine palette colors are at the top of the `<style>` section:

```css
--cream:#E3E1B8; --olive:#919439; --moss:#484A1C; --cocoa:#4E2A1A; --oat:#E5D7CA;
--umber:#372318; --wine:#5B0B22; --rose:#A4595D; --blush:#DAA9AA;
```

Change a value there and it updates everywhere.

## Design file

The matching Figma design (colors, type styles, components, desktop and phone layouts) is in Figma: Portfolio folder → **Hailey Miser Portfolio**.
