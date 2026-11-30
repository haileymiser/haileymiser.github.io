# Hailey Miser · Portfolio

My portfolio website: a drawer of index-tab files. Each section is a folder you open by its tab.

Everything lives in one file, `index.html`. Photos go in the `images/` folder.

## See it live

Once GitHub Pages is on (Settings → Pages → Deploy from branch → `main` / root), the site is at:

https://haileymiser.github.io/haileymiser-portfolio/

Every change saved to `main` goes live in about a minute.

## Edit text

1. Open `index.html` on GitHub and click the pencil icon (or press `.` to open the web editor).
2. Search (Ctrl/Cmd + F) for the words you want to change and type over them.
3. Click **Commit changes**.

Each folder starts with a comment, so you can jump straight to it:

| Folder | Search for |
|---|---|
| Cover | `<!-- 00 Cover -->` |
| Selected work | `<!-- 01 Work -->` |
| AMA spotlight | `<!-- 02 AMA -->` |
| Experience | `<!-- 03 Experience -->` |
| About | `<!-- 04 About -->` |
| Contact | `<!-- 05 Contact -->` |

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

The frame crops the photo to fit, so any size works. Placeholder shapes: `r34` portrait 3:4, `r43` landscape 4:3, `r11` square.

## Change colors

The four paper colors are at the top of the `<style>` section:

```css
--daisy:#F4E1A7; --coconut:#3B2414; --coral:#DAA095; --sand:#E7CCC5;
```

Change a value there and it updates everywhere.

## Design file

The matching Figma design (colors, type styles, components, desktop and phone layouts) is in Figma: Portfolio folder → **Hailey Miser Portfolio**.
