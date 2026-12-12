# Image Studio for Experience Workspace · Google Nano Banana

A side panel for [Adobe Experience Workspace](https://www.aem.live/docs/ew/developing/apps-plugins)
that makes and edits images for the page an author is working on, with
Google's Nano Banana (Gemini image) models, saves the good ones to the site
with alt text, and lets the author drag them onto the page.

| Reference product | Generated from the page, product kept as it is |
|---|---|
| ![A kraft-paper bag of Fréscopa Autumn House Blend coffee](tools/studio/demo/bag.jpg) | ![The same bag on a café table with a mug, hazelnuts and apple, autumn trees outside](tools/studio/demo/hero-1.jpg) |
| **A photo already on the site** | **Edited: "autumn evening, put the coffee bag on the counter"** |
| ![A bright café counter with an espresso machine and pastries](tools/studio/demo/cafe.jpg) | ![The same café counter in warm autumn light, with the Fréscopa bag and orange leaves on it](tools/studio/demo/edit-1.jpg) |

All four images were made with this panel's code and Nano Banana 2.

## What it does

- **Knows the block you're in.** The prompt is written from the hero or card the cursor is
  in, and the shape is picked for that block. **Replace selected** swaps only that one image
  and keeps the block's text, links and other images.
- **Drag and drop, both ways.** Drag a generated image onto an image on the page to replace
  it, or drag **+ Add** between content to add it, with its alt text. Drop product shots from
  your desktop onto the panel to use them as references.
- **Works with Workspace chat.** **Ask chat to place it** hands the image, its alt text and the
  current block to the Workspace assistant, ready to check and send. An optional
  [chat skill](#optional-a-chat-skill-for-ask-chat-to-place-it) teaches the assistant to change
  only that image.
- **Edit what the site already has.** "Same shot, but autumn": change a photo from the page,
  the Library or your computer, and keep the rest of it.
- **Keep the real product.** Add product shots as references, and the product appears as it
  really is, label included.
- **On brand.** A style set once in the site config goes into every prompt.
- **Accessible by default.** Every saved image gets alt text written for it, which the author
  can edit, or mark decorative.
- **Choose the model.** Nano Banana or Nano Banana Pro, with the author's own Gemini key. Other
  models plug in through [one adapter](#other-image-models).

## The problem

Authors get stuck on images. Stock photos look generic, and a small change to
a photo the site already has ("same shot, but autumn") means a ticket to a
designer and a wait. Suites like Optimizely and Sitecore now generate images
inside the CMS. Experience Workspace authors don't have that, and they can't
choose which model to use.

## How an author uses it

1. **Open a page and the panel.** The **Create** tab starts with a prompt
   written from the page: its heading and opening copy. With the cursor in a
   block, the prompt is written from that block instead, and a hero or cards
   block picks its usual shape. The site's brand style is switched on. Edit the
   prompt, or write your own.

   <img src="docs/screenshots/01-create-from-block.png" alt="The Create tab: the prompt written from the Cards block the cursor is in, the Card shape picked and the site's brand style switched on" width="420">

2. **Make a new image or edit one.** **New image** generates from the prompt.
   **Edit an image** changes an image from the page, the Library or your
   computer ("autumn café background, warmer light") and keeps everything else.

   <img src="docs/screenshots/08-workspace-edit.png" alt="In Experience Workspace: Edit an image, offering a barista photo from the page, From your computer and From the Library" width="420">

3. **Keep the real product.** Add up to three **reference images**, such as a
   product shot, and the product appears as it really is, label included.
   Image files dropped on the panel are added as references (or become the
   image to edit, in **Edit an image** before one is picked).

   <img src="docs/screenshots/04-edit-with-reference.png" alt="Editing a café photo from the page, with a coffee bag as a reference image" width="420">

4. **Pick the shape:** Hero (16:9), Card (4:3), Square or Portrait. Each run
   makes three variants. **Edit this** refines one; **Discard** drops it.

   <img src="docs/screenshots/02-three-variants.png" alt="Three generated variants of the coffee bag on a café table, each with Accept, Edit this and Discard" width="420">

5. **Accept.** Only accepted images leave the browser: each is saved to the
   site's `/media/studio/` folder in DA with alt text written for it. The alt
   text is editable on the saved image, or switch on **Decorative image** to
   insert it with empty alt text (`alt=""`) so screen readers skip it. Insert,
   Replace selected and **+ Add** all use what you see there.

   <img src="docs/screenshots/03-saved-alt-text-and-place.png" alt="A saved image with alt text written by Gemini, a Decorative image switch, and Insert, Ask chat to place it, Replace selected and Add" width="420">

6. **Put it on the page.** Two drag handles, because Workspace decides what a
   drop does from what is dragged:
   - **The picture** (an image file): drop it on an image to replace it. The
     file carries no alt text, so the panel then offers **Add alt text** (click
     the image first; outside a block it shows the text to paste).
   - **+ Add** (the image's HTML): drop it between content to add it, with alt
     text and no second upload.

   Or use **Insert** (at the cursor) or **Replace selected** (the image selected
   on the page), both with alt text. Workspace shows only a copy cursor while
   you drag, so the panel dims the source and shows a reminder until you drop.

   Or **Ask chat to place it**: the Workspace assistant gets the image, its alt
   text and the block your cursor is in, ready for you to check and send:

   ```text
   Add this image to the page in the Cards block where my cursor is.
   Image: https://content.da.live/aemxsc/frescopa26/media/studio/card-autumn-house-blend-hazelnut-latte-20261120-025659-1.jpg
   Alt text: A bag of Fréscopa Autumn House Blend beside a mug of coffee, hazelnuts and sliced apple on a wooden café table
   If an image is already there, ask me before replacing it. Change nothing else on the page.
   ```

   The optional [chat skill](#optional-a-chat-skill-for-ask-chat-to-place-it)
   tells the assistant how to handle it.
7. **Library.** The **Library** tab shows the site's images a folder at a time,
   newest first. Move between folders from the path or the **Subfolders** menu.
   Any image can be dragged onto the page, edited, or used as a reference.

   <img src="docs/screenshots/06-library.png" alt="The Library tab: the folder path Site, media, studio, a Subfolders menu, and the site's images as cards" width="420">

Screenshot 2 is from Experience Workspace. The others show the panel's own code
with the demo images.

## Try it without a key

[Open the demo](https://main--ew-image-studio--aemxsc.aem.page/tools/studio/studio.html?demo=1):
sample images made with Nano Banana, nothing is sent to Google or saved. Add
`?demo=1` to the library `path` to try it inside Workspace the same way.

## Before you start

- **An Experience Workspace site** (a DA site with Experience Workspace enabled).
- **A Gemini API key** for each author, from
  [Google AI Studio](https://aistudio.google.com/app/apikey). Image generation
  is billed to the key's Google Cloud project; see
  [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) for
  rates and free-tier limits.

  Each author needs their own billed Gemini API key. The panel stores it in
  that author's browser (`localStorage`), not in the site config; see
  [What data goes where](#what-data-goes-where).

## Add it to a site

1. Open the site config: `https://da.live/config#/{org}/{site}/`.
2. In the `library` sheet (add a tab called `library` if there is none), add a
   row:

   | title | path | icon |
   |---|---|---|
   | Image Studio | `https://v1--ew-image-studio--aemxsc.aem.page/tools/studio/studio.html` | `https://v1--ew-image-studio--aemxsc.aem.page/tools/studio/icon.svg` |

   Leave `ref`, `experience` and `format` empty. The `v1` branch is the
   [v1.0.0 release](https://github.com/AEMXSC/ew-image-studio/releases/tag/v1.0.0);
   it moves only when a new 1.x release is tagged, never with ordinary changes to `main`.
3. Save the config.
4. Open a page of the site in Workspace and choose **Image Studio** in the
   **Panels** menu under Extensions. Each author pastes their Gemini key once.

   <img src="docs/screenshots/07-connect.png" alt="The panel before connecting: Connect Google Gemini, with a field for the API key" width="380">

### Optional: a brand style for every image

Add a tab called `image-studio` to the site config with `key` and `value`
columns, and a row with key `style`:

| key | value |
|---|---|
| style | Warm, natural light; muted autumn colours; real cafés, not studio sets. |

The panel adds it to every prompt. Authors can switch it off per image.

### Optional: a chat skill for Ask chat to place it

[`skills/image-studio.md`](skills/image-studio.md) tells the Workspace
assistant how to place an image the panel hands it: the given address and alt
text, only that one image changed in the block, and a question before replacing
anything. Without it the assistant still gets the prompt; the skill makes it
more careful.

To share it with everyone on a site, add a row for `image-studio` (with the
contents of [`skills/image-studio.md`](skills/image-studio.md)) to the `skills`
sheet of the site's DA config, or save it as a skill folder at
`/.da/skills/image-studio/skill.md` and have a site administrator start one new
chat on the site (and again after any edit). Individual authors can also upload
it as a personal skill in the Workspace **Skills** manager. Avoid saving it as a
loose single file at `/.da/skills/image-studio.md` without a `skills` sheet row:
the upgraded assistant does not load unlinked single `.md` files.

### Run your own copy

The row above loads the code from this repository's `v1` branch, so a new
1.x release reaches your authors without your review, and the code can read
their Gemini key. To review updates first, fork this repository, install
[AEM Code Sync](https://github.com/apps/aem-code-sync/installations/new) on the
fork, and use `https://v1--{repo}--{owner}.aem.page/tools/studio/studio.html`
(and `icon.svg`) in the library row. There is no build step.

## What happens when

| Author action | Google | DA (the site) | The page |
|---|---|---|---|
| Generate / Make edits | The prompt, plus the edited image and references | – | – |
| Accept | The image, to write alt text | Saved to `/media/studio/{prompt-words}-{time}.jpg` | – |
| Drag the picture | – | Workspace uploads the image file next to the page | The dropped-on image replaced; **Add alt text** follows |
| Drag **+ Add** | – | – | `<img>` with alt text, inserted where it's dropped |
| Insert / Replace selected | The image, if it has no alt text yet | – | `<img>` with alt text |
| Ask chat to place it | The image, if it has no alt text yet | – | Nothing until the author sends the chat prompt |

## What data goes where

- **The Gemini key** stays in the author's browser, in local storage of the
  panel's web address, and is sent only to Google, in a header. It never goes
  to Adobe or into the site config. **Disconnect Google** in the **⋯** menu
  removes it.
- **Google gets** the prompt, the images used as input, and accepted images (to
  write alt text). Images the author doesn't accept are never saved anywhere.
- **Adobe's APIs** are called with the author's Workspace sign-in, only to list
  and save images in DA, read the page and read the site config. The panel only
  sends that sign-in with requests for the site's own DA files, never to Google
  or other hosts.
- **The panel page** has a Content Security Policy: scripts and styles only from
  its own site and `da.live`; network only to Google's Gemini API, DA and public
  Edge Delivery media.

## Limits

- Gemini may decline prompts or images under Google's policies; the panel says
  so. Generated images can still get details wrong; check before you publish.
- Dragging the picture sends the image file, because Workspace replaces an
  image only when a file is dropped on it. Workspace uploads that file again
  next to the page, and the drop carries no alt text: **Add alt text** writes it
  afterwards, but only once the cursor is in that block (a panel can only edit
  the block the cursor is in). **+ Add** and **Insert** reuse the saved image.
  Dragging needs a mouse or touch; **Insert** is the keyboard route.
- **Dropping the picture onto an image under text or a shaded overlay** (most
  hero banners) doesn't work. Workspace checks only the topmost element under
  the pointer, and there that's the overlay or the text, not the image. The
  panel says so; click the block's text and use **Replace selected** instead,
  which goes by the cursor and keeps the block's text and links.
- **Replace selected** inside a block (hero, cards…) sends the block back with
  only that image changed, so its text, links and other images stay; Workspace
  replaces whole blocks, so a lone image would wipe them. If the block has
  several images, the panel asks which one.
- **Replace selected** needs the image selected on the page and a Workspace
  version that supports replacing; otherwise insert the new image and delete the old one.
- Images on other hosts than DA or Edge Delivery can't be edited from the page.
- The Library lists one folder at a time; open subfolders from its **Subfolders** menu.

## Other image models

`tools/studio/gemini.js` is the only file that knows Gemini. Another model
(Adobe Firefly, OpenAI, a model behind your own gateway) needs an adapter with
the same three methods, passed to `mountPanel` as `modelFactory`:

| Method | Returns |
|---|---|
| `models()` | `[{ id, label }]`, the image models the key can use |
| `generate({ model, prompt, images, aspect })` | `{ mime, data }` (base64) |
| `describe(image)` | alt text, or `''` |

## Develop

```sh
npm test            # unit tests (node --test), no install needed
npm install && npm run lint   # ESLint and Stylelint with the adobe-rnd/ew-extensions config
npx @adobe/aem-cli up   # serves the panel at http://localhost:3000
```

Open `http://localhost:3000/tools/studio/studio.html?org={org}&site={site}&path=/{page}`
to run it outside Workspace (standalone mode starts after 3 seconds), or use
that address as the library `path` to load your local copy inside Workspace.

| File | What it does |
|---|---|
| `tools/studio/studio.html` | Page loaded in the side-panel iframe |
| `tools/studio/studio.js` | Waits for the Workspace SDK, falls back to standalone |
| `tools/studio/panel.js` | State, flows and rendering |
| `tools/studio/create-view.js` | The Create tab |
| `tools/studio/library-view.js` | The Library tab |
| `tools/studio/model.js` | Prompts, page reading, file names, DA paths (pure, tested) |
| `tools/studio/gemini.js` | Google Gemini adapter |
| `tools/studio/da.js` | DA: list, save and read images, page and config |
| `tools/studio/images.js` | JPEG and base64 conversion in the browser |
| `tools/studio/demo-adapter.js` | Demo mode |

## License

Apache 2.0. See [LICENSE](LICENSE).
