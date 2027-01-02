# ARKITETUS — Manual

You draw the floor plan with the mouse; the sections, elevations, 3D, quantities and sheets come out of the same drawing.

> This is the English translation of the manual. The program itself can be switched to English in the
> **◐** menu at the top (**Language**).

## Getting started

Open the program, get to know the screen and make a first project from start to finish.

### Opening the program

ARKITETUS can be used in two ways, with the same account and the same project files:

- **In the browser, with nothing to install:** open **www.arkitetus.com.br/app** in Edge, Chrome, Firefox or Safari (see *On the website*).
- **Installed on the computer** (Windows, Mac and Linux): download the installer at **www.arkitetus.com.br**, install it and open it
  from the ARKITETUS icon (on the Desktop, in the Start menu or in Applications). See *Installing on the computer*.

The first time, the program asks for your account (sign-up is free: see *The account*). After that, **double-clicking an `.ark`
project** also opens ARKITETUS with it (see *The project file (.ark) and the double click*).

> **The drawing kept by itself belongs to each browser.** Chrome does not see what was kept in Edge,
> and vice versa. Changed browsers? Open your **`.ark` file** (Open): it is the same for all of them.

### The account (free sign-up)

On the website and in the installed version, ARKITETUS asks for an account. It is free and only for access: your projects
stay on your computer.

**Creating the account**
1. On the sign-in screen, click **Create account**.
2. Type the **Name**, the **E-mail** and the **Password** (at least 8 characters), repeat the password and tick **I have read and accept the terms of use**.
3. Click **Create account**. A confirmation e-mail arrives: click its link.
4. Go back to the program, type the password and click **Sign in**.

**Signing in and the license without internet**
- After you sign in, the program keeps a **license**: for up to 7 days it opens straight away, even without internet (the
  date is in **Help ▸ My account…**). With internet, the license renews by itself.
- The period passed without internet? The sign-in screen comes back: turn on the internet and sign in again.

**One account, one place at a time**
- The account can be in use in **only one place at a time**: one computer with the installed program or one browser.
- Signing in somewhere else while the account is open, the program warns **"Your account is open somewhere else"** and
  shows where. Click **Use here (ends it in the other place)** to continue.
- The place that was ended gets the warning **"Your account was opened somewhere else"** within a few minutes. Before
  signing in again, click **Save the project before leaving**: the drawing stays open until it is saved.
- Signing out through **Help ▸ My account… ▸ Sign out**, the account is free for the other place at once.
- The license kept on one computer does not work if it is copied to another one.

**Forgot my password:** type the e-mail on the sign-in screen and click **Forgot my password**. An e-mail arrives with the link
to create a new password.

**My account:** **Help ▸ My account…** shows the name, the e-mail and the date the license is valid until. **Sign out** erases
what was kept on this computer (use it on a borrowed computer).

### On the website (www.arkitetus.com.br)

**The "Your browser needs an update" notice** appears when the browser version is too old for ARKITETUS. Update Edge, Chrome, Firefox or Safari and open the page again, or click **Install ARKITETUS**: the installed program does not depend on the browser. **Continue anyway** closes the notice, but some parts may not work.

ARKITETUS also opens straight in the browser, from the website, with nothing to install. It is the same program, with
these differences, because on the website there is no program running on your computer behind the page:

1. **Textures folder and TEMPLATES folder:** they do not exist. For an image, use **From the computer…** (Options ▸ Finishes
   and Image Fills…); for a template, **New ▸ Choose a template file…** (**Save as ▸ Template** downloads the file).
2. **Publisher Set:** the files always go to the browser's **downloads folder** (the Path works in the installed version).
3. **Backup copy in the temporary folder:** it does not exist; the copy kept in the browser remains and offers to recover the project.
4. **AI Render:** it works, with your fal.ai account. The key is kept only in your browser (see *AI Render: your fal.ai account*).

DWG, DXF, PDF, IFC and everything else work the same.

### Installing on the computer (Windows, Mac and Linux)

ARKITETUS can also be installed, in its own window, without the browser. It is the same program as the website, with the
account, plus what the website does not have: the textures and templates folders (in **Documents\ARKITETUS**), the Publisher
Set Path, the backup copy in the temporary folder and AI Render with your own key.

**Windows (10 and 11, 64-bit)**
1. Download `ARKITETUS-Setup-….exe` from www.arkitetus.com.br (or from the GitHub Releases).
2. Double-click it. If Windows shows **"Windows protected your PC"**, click **More info ▸ Run anyway** (the installer does not
   have a digital signature yet).
3. Accept the terms, choose the folder (or keep the suggested one) and click **Install**. The shortcut goes on the Desktop and in the Start menu.

**Mac (macOS 11 or newer, Apple M1 to M4 or Intel)**
1. Download `ARKITETUS-…-mac.dmg` and double-click it.
2. Drag the ARKITETUS icon to the **Applications** folder.
3. Open ARKITETUS. The first time, the Mac says it cannot verify the developer: click **OK**, open **System Settings ▸
   Privacy & Security** and click **Open Anyway** (ARKITETUS does not have the paid Apple signature yet).
4. If the Mac says the file "is damaged", in Terminal: `xattr -cr /Applications/ARKITETUS.app`, and open it again.

**Linux (64-bit)**
- **.deb** (Ubuntu, Mint, Debian; the easiest): download `arkitetus_…_amd64.deb`, double-click it and click **Install**
  (or, in Terminal, `sudo apt install ./arkitetus_*_amd64.deb`). 
  1. Ubuntu shows a yellow box, **"Potentially unsafe: this package is provided by a third party"**. It is its normal notice for any
     program that does not come from the store: downloaded from www.arkitetus.com.br, you can go on.
  2. To open it: in the icon bar on the left, click the last one, at the bottom (**Show Apps**), type **arkitetus** and click the blue
     icon with the A.
  3. **Do not look for it in the App Center**: that is the store, and it does not list what was installed from outside. In Terminal,
     the command `arkitetus` also opens the program.
- **AppImage** (any distribution, no installation): download `ARKITETUS-….AppImage`, right click ▸ Properties, turn on
  **Allow executing as program** and double-click it (in Terminal: `chmod +x ARKITETUS-*.AppImage`). If it does not open on
  Ubuntu 22.04 or newer, FUSE is missing: `sudo apt install libfuse2t64` (24.04) or `sudo apt install libfuse2` (22.04, Mint 21).
- **Which file to use:** the `.deb` on Ubuntu, Debian and Linux Mint; the **AppImage** on Fedora, openSUSE, Arch and the other
  distributions (they do not install the `.deb`).
- **If the icon shows on the bar and the window does not open:** ARKITETUS uses the X11 display mode. On systems with Wayland (the
  newer Ubuntu, Debian and Fedora), X11 programs run through **XWayland**, which comes installed on those systems. On a minimal,
  hand-built installation it may be missing: install the `xwayland` package (`sudo apt install xwayland` on Ubuntu and Debian,
  `sudo dnf install xorg-x11-server-Xwayland` on Fedora), log out of the computer and log in again.

The step by step for each system is at **www.arkitetus.com.br/instalar.html**.

The first time, sign in with your account (see *The account*). Closing the window with unsaved changes asks first.

### The project file (.ark) and the double click

The ARKITETUS project is an **`.ark`** file (the backup copy next to it is the `.arkbak`; the template, the `.arkt`). Old projects,
in `.json`, still open: Save as already suggests the name with `.ark`.

**With the installed program (Windows, Mac and Linux .deb):** **double-click the `.ark` file**. ARKITETUS opens with the project, and
**Save** writes to the same file, with the `.arkbak` copy in the same folder. With the program already open, the project goes to the
same window; if the open project has unsaved changes, the program asks first. If the double click still opens another program (an
`.ark` from before the installation), right-click the file ▸ **Open with** ▸ **ARKITETUS** and tick **Always use**.

**Only in the browser (Edge or Chrome):** a website cannot be called by double-clicking a file on the computer. For that, install
ARKITETUS from the browser as an app (it is not the installer):
1. Open www.arkitetus.com.br/app in **Edge** or **Chrome**.
2. Click the **Install** icon in the address bar (the monitor with the arrow) and **Install**. ARKITETUS gets an icon and its own
   window, with the same account.
3. From then on, **double-clicking an `.ark`** opens the project in it (the first time, Windows may ask which program to open it
   with: choose ARKITETUS). If the account is already signed in, the project opens straight away; otherwise the sign-in screen comes first.

Firefox and Safari have no app: use **File ▸ Open** or **drag the `.ark` onto the window** (works in every browser).

### On the Mac

On the Mac, use ARKITETUS **installed** (the `.dmg`, see *Installing on the computer*) or **in the browser**
(www.arkitetus.com.br/app, in Safari, Chrome, Edge or Firefox).

**Keys on the Mac.** Every shortcut with **Ctrl** also works with **Cmd (⌘)**: Cmd+Z undoes,
Cmd+Shift+Z or Cmd+Y redoes, Cmd+C and Cmd+V copy between views, Cmd+A selects everything of the type,
Cmd+S saves. To **lock the grip** in the wall direction or **copy a guide line** while dragging, use
**Cmd**. The Mac keyboard **delete** key deletes the selection.

**The right button on the Mac.** **Ctrl+click** plays the role of the right button, as in any Mac
program: it ends the wall, ends the point dimension, goes back one step. (It does not add an extra
point first — the Mac browser sends both events together, and the program discards the left click.)
With a hot grip, Ctrl+click still releases the locked grip.

**Trackpad zoom.** Sliding two fingers up and down zooms in and out, at the same rate as the mouse
wheel; **pinching** also zooms. Panning is done with the middle button or with the **space bar**
held down.

**Saving in Safari and Firefox.** These two browsers do not let a page write over a file on disk. In
them, **Save downloads a copy** of the project to the Downloads folder (a new one each time:
`projeto.ark`, `projeto (1).ark`...) and the program says so on screen. To always save to the
same file, use **Chrome** or **Edge** — they also exist for the Mac.

### New version of the program

When ARKITETUS is updated while your tab is open, it **reloads by itself** and starts using the new
version — no need to clear the browser cache or close anything. If there is an **unsaved** drawing, it
does not reload over it: the notice *"A new version of ARKITETUS came out — save the project and reload
(Ctrl+R)"* appears, and you choose the moment.

Only ARKITETUS is affected: the cache of the other sites you use stays intact.

### Your first project in 10 minutes

A walkthrough from start to finish — from the first wall to the PDF of the sheet. Each step gives the
**key** and what to do; the details of each command are in the next chapters.

> [!TIP]
> In any command, the **strip at the top of the drawing** tells the next step, and **Esc** leaves the command.
> Made a mistake? [[Ctrl+Z]] undoes it.

1. **Start a project.** Click **New** on the top bar. The working unit (cm, m or mm) is next to the undo
   buttons.
2. **Draw the walls** — key [[P]]. Click the first corner, move the mouse in the direction of the wall and
   **type the length** (for example `400`) and [[Enter]]. Go on from corner to corner; clicking the first
   point closes the outline. With **Ortho** on ([[F8]]) the walls come out straight.
3. **Place doors and windows** — key [[E]]. Choose the type in the right panel and click on the wall. The
   blue measurement to the corner can be typed ([[Tab]] over it).
4. **Close it with the slab** — key [[J]]. Move the mouse inside the house and press [[space]]: the slab
   takes the outline of the walls.
5. **Name the rooms** — key [[Z]]. Click inside each room: the zone appears with the name and the area.
   Select the zone and type the name in the panel ("Living room", "Kitchen").
6. **Dimension** — key [[D]]. Click a wall and then where the dimension line goes.
7. **Cut the house** — key [[C]]. Two clicks across the plan and a third for the side the section looks to.
   The section appears as a tab at the top, next to the elevations.
8. **See it in 3D** — **3D** tab. Drag to orbit, the wheel zooms.
9. **Lay out the sheet** — **+ Sheet** tab. Choose the format, insert the views (plan, section,
   elevations) and the title block; then **PDF** in the sheet panel.
10. **Save** — [[Ctrl+S]]. The project is an `.ark` file you keep wherever you want.

> [!EXAMPLE]
> A 4 × 5 m room: [[P]], click the corner, mouse to the right, `400` [[Enter]], mouse up, `500` [[Enter]],
> mouse to the left, `400` [[Enter]] and click the first point. Then [[Z]] and a click inside: **20.00 m²**
> minus the walls.

### The sample project

A complete house to get to know the program: plans, sections, elevations, a detail, 3D, perspectives, quantities and six ready sheets.

1. **File ▸ Open sample project**. On first use, the invitation on the screen does the same.
2. In the **Navigator**, on the right, double-click the stories, the sections and the sheets of the *Layout Book*.
3. Click **3D** to see the finished house and **Documentation ▸ Quantities…** to see the quantities.

It opens as a copy: change whatever you like. **Save** asks where to keep it, and the sample stays the same. The names and registration
numbers on the sheets are made up. The file (`PROJETO_EXEMPLO.ark`) can also be downloaded at www.arkitetus.com.br and opened with **File ▸ Open…** or with a double click.

### The screen

![The ARKITETUS screen: the tools on the left, the views at the top, the drawing in the middle and the properties panel on the right.](manual/tela.jpg?v=6da8abb4)

![The plan in the Presentation style: floors by room, shadows and colored furniture.](manual/planta-apresentacao.jpg?v=736e72d8)

- **At the top, the menus** — as in Archicad: **File**, **Edit**, **View**, **Modeling**, **Documentation**,
  **Options**, **Windows** and **Help** (see *The menus*, just below). Right under them, the **top bar** (the icons
  for New, Open, Save and Save as, undo, the unit, the story, the layers, ortho, polar, guides and the Osnap, ▦ and ◐
  menus) and the **edit toolbar**: Move, Copy, Rotate, Mirror, Fillet, Trim, Extend, Split, Offset, and Stretch, each with its icon and key.
- **On the left, the toolbox**, in four groups: **Modeling** (wall, opening, slab, roof, column, beam,
  stair, ramp, guardrail, zone), **Viewpoint** (section, elevation, detail, perspective), **2D Drawing** (line, polyline, rectangle,
  circle, ellipse, arc, hatch, image, block) and **Documentation** (dimension, level, text, label, measure). **Click a group's title** to close or open it (the little ▾
  turns); the program remembers. The **little arrow ‹** at the top **collapses** the box: only the **icons** stay
  (hover to see the name and key) and the drawing gains room; **›** opens it again.
- **Just below the edit bar, the Info Box** — as in Archicad: the main settings of what is selected (or of the
  active tool) in a single row, and the **⚙ Settings…** button. See *The Info Box and the Settings*.
- **On the right, at the top, the Navigator** — as in Archicad: the **Project Map** (stories, sections, elevations,
  details, worksheets, 3D, SKETCH, schedules) and the **Layout Book** (the sheets). See *The Navigator*, just below.
- **On the right, the panel**, which changes with what you do:
  - **Selected** — appears when something is selected: its properties (wall thickness and hatch,
    opening type, dimension style, hatch pattern...). Change it and it applies at once. With something
    selected and no active command, the panel shows **only** the selection: the tool options get out
    of the way and come back when the selection is cleared.
  - **Tool** — the settings of the active tool, which apply to the **next** object: thickness and
    hatch of new walls, opening to insert, line type, dimension style, hatch to apply.
  - **Project** (click to open) — the Manual, Project Info, Finishes and Quantities. (The **story
    height** is in the **Stories** window, and the **scale** on the **bottom bar**.) It only appears with **nothing selected**: select an element and the
    panel shows only it.
- **At the top**: file, undo, unit, the **story** you draw on and the **Stories** button, **Layers**
  and the layer combination, ortho, polar, guides, the **Osnap** menu, the **▦ (Grid)** menu and the
  **◐ (Language and theme)** menu.
- **There is no Select button**, as in AutoCAD and Archicad: with no active command (press **Esc**),
  clicking an element already selects it.

The two screen menus keep choices **of your computer** (they apply to any project).

**The ◐ (Language and theme) menu:**
- **Language**: *Português*, *English* or *Español*. The whole interface switches at once, without
  reloading — buttons, panels, notices, the instruction bar and the view names. What **you** wrote (names of stories, zones, texts, finishes) stays as it is. The first
  time, the program opens in the browser's language. The manual also exists in the three languages:
  `README.md` (Portuguese), `README.en.md` (English) and `README.es.md` (Spanish) — and the **Manual**
  button, on the Project panel, opens the one of the chosen language.
- **Theme** — applies to the **buttons, panels, footer and menus**: *Same as the system* (the default:
  follows Windows or the Mac), *Light* or *Dark*. The drawing area does not change with the theme.
- **Drawing area background** — the color of the **plan, sections and views**, separate from the theme: the
  little squares (white, light gray, graphite, dark blue like AutoCAD's, black) or **any color** in the last
  one, the color picker. Lines, grid and the cursor cross adjust by themselves: light on a dark background,
  dark on a light one. On a dark background, **every dark color of the elements** (black, dark grays, the hatches,
  the lines of sections and elevations, very deep colors) comes out **light**, with the same hue, like AutoCAD's color
  7; light and strong colors (the red of dimensions), images and textures stay as they are. The sheet stays white
  paper, and PDF, SVG and DXF do not change.

**The ▦ (Grid) menu:**
- **Grid lines (1 m)**: turns the background grid on and off.
- **Origin mark (0,0)**: the two short arrows at the project's 0,0, **X** in red and **Y** in green, to
  find your way. It appears on the plan screen and on the **worksheet** (at the same point: the worksheet uses the plan coordinates); it does not go to the sheet, the SVG or the PDF.
- **Cameras on plan** (**View** menu, since 04/12/2026): turns on and off the drawing of the saved perspectives on the plan (the purple
  fan, the line to the target and the name), which clutter the drawing. Click once to hide (the ✓ goes away) and again to show. The cameras
  stay in the project, the Navigator and 3D; the one being drawn with the Perspective tool always shows. It is kept on this computer, like
  the grid, and never goes to the sheet, the SVG or the PDF.

In the panel fields, **Enter** or **Tab** confirms the value.

### The menus (as in Archicad)

The strip at the top has Archicad's menus. They add no new command: each item calls the **same command** as the
button or the key — and the key is shown next to the name, so you learn it along the way.

**Step by step:**
1. Click **Modeling**: the list opens below, with the tools and their keys (Wall **P**, Opening **E**...).
2. With the list open, **hover** over **Documentation**, **View**...: the list switches, no need to click again.
3. An item with **▸** opens a **submenu** beside it (for example *Documentation ▸ 2D drawing ▸ Circle*).
4. Click the item: the command starts and the menu closes. **Esc** or a click outside close it without doing anything.
5. The **✓** on the left shows what is on (the active tool, ortho, the grid, the open view, the unit).

| Menu | What it has |
|---|---|
| **File** | New, Open, Save (Ctrl+S), Save as (Ctrl+Shift+S); **Import…** (DXF, DWG, PDF, SketchUp, OBJ, STL, GLB: the file asks for the destination); **Libraries and Objects ▸** Library Manager, Show in Library Manager, Save Selection as ▸ Object, Door, Window, Import Blocks from DXF/DWG; **Export ▸** the view as SVG and the 3D model as OBJ, STL or GLB; Project Info, Units, Backup copy ▸, **Exit** |
| **Edit** | Undo, Redo, Copy and Paste (Ctrl+C / Ctrl+V), Select all of the type (Ctrl+A), Find & Select (Ctrl+F) and the edit tools: Move, Copy, Rotate, Mirror, Fillet, Trim, Extend, Split, Offset, Stretch |
| **View** | **Frame** (puts the whole drawing on screen — on the plan, section, sheet, 3D and SKETCH; in 3D and SKETCH also the **F** key); **Zoom ▸** Zoom In, Zoom Out, Zoom Window, Fit in Window, Previous Zoom, Next Zoom; Floor plan, 3D, SKETCH; Grid lines, Origin mark, Cameras on plan; Ortho (F8), Polar (F10), Polar angle ▸, Guides, Osnap ▸; Tracking and Reference, Graphic Overrides |
| **Modeling** | Wall, Opening, Slab, Roof, Column, Beam, Stair, Ramp, Guardrail, Zone; Door and Window Editor; Connect ▸ Trim Elements to Roof; Stories; SKETCH |
| **Documentation** | Section, Detail, Perspective; Dimension, Level dimension, Text, Label, Hatch, Image, Measure; **Model View ▸** (Model View Options…, the combinations); **2D drawing ▸** (Line, Polyline, Rectangle, Circle, Ellipse, Arc, Block); Quantities; New sheet, New worksheet |
| **Options** | Layers, Layer combination ▸, Graphic Overrides, **Finishes and Image fills…**, Composites…; Project units, Working unit ▸; Language ▸, Theme ▸ |
| **Windows** | show or hide: the **Navigator**, the collapsed toolbox, the **edit toolbar** and the **right panel** (the drawing gets the width; the program remembers) |
| **Help** | the Manual and About |

The **Fit** button is on the bottom bar, with the other zoom controls (see *Zoom: see the whole drawing or just a part*).

### The Navigator (Project Map and Layout Book)

At the top of the right column, above the panel, sits the **Navigator**, like Archicad's palette. It shows the whole
project as a tree, and any view opens from there. The buttons in its title switch what it shows (the View Map and the Publisher Sets are just below):

- **Project Map** (the house icon): **Stories** (top to bottom, numbered as in Archicad — *0* is the ground floor, *1*
  the one above, *-1* the basement), **Sections**, **Elevations**, **Worksheets**, **Details**, **3D** (the generic 3D
  view and the saved **perspectives**), **SKETCH** and the **Schedules** (Quantities).
- **Layout Book** (the book icon): each **sheet** and, inside it, the **views** placed on it.

**Step by step:**
1. **Click** an item to select it (it turns blue).
2. **Double-click** (or **Enter**) **opens** it: a story opens its plan; a section,
   elevation, detail or worksheet opens the view; a perspective takes the 3D to its camera; a sheet opens the sheet; a
   view on a sheet opens the sheet with that view already **selected**.
3. The **little ▾ arrow** next to a folder closes and opens it (so do the **← →** keys). The program remembers which
   folders you closed.
4. The **↑ ↓** keys move through the list.
5. The **open** item shows in **bold blue** — you always know where you are.
6. **Create:** the **＋** next to **Worksheets** (in the Project Map) creates a worksheet; the **＋** next to the
   project name, in the Layout Book, creates a sheet (the **＋ Sheet** button below the Book does the same). Sheets are
   only created in the Layout Book. There is no Open button: everything opens with a **double-click** on its name.
7. **Right-click** (as in Archicad): every item has its own menu. On a **story**, **Rename** changes the name right there in the tree
   (type and **Enter**; **Esc** cancels), without opening the Story Settings, which still have the name too.
   - On **Stories**: **Story Settings…** (the stories window; see *Stories*).
   - On a **story**, **section**, **elevation**, **worksheet**, **detail** or the **3D**: **Open**, **Save Current View…**
     (see *The View Map*), **Place on the open layout**; on a story, **Story Settings…**; on a section or elevation,
     **Section Settings…** / **Elevation Settings…** (the marker selected on the plan and the Settings window).
   - On the **project name**: **Project Info…** and **Story Settings…**.
   - In the Layout Book: **Open**, **Layout Settings…**, **Rename**, **Delete**; in the Publisher Sets, **Publishing Properties**.
8. **Search:** the **Search Project Map** field (on each tab, its own name) shows only the items containing the typed
   text, anywhere in the name, ignoring accents and case, with the folders above them open. **Esc** clears it.
9. **New document** (when the program opens or with **New ▸ Blank project**): the Navigator opens on the **Project Map**, with the
   Stories folder open and **0. Ground floor** active (in bold blue: it is the story open on the plan).
10. **Properties** (below the tree): the selected viewpoint shows its **ID** and **name**, with **Save Current View…** and
   its **Settings**; the Stories folder shows the number of stories and **Story Settings…**.

**Size:** drag the Navigator's **bottom edge** to make it taller or shorter, and its **left edge** to make it wider
or narrower (the panel below follows); the **little ▾ arrow** in the title
**collapses** it (only the title strip stays, and the panel gets the height). To take it off screen, **Windows ▸
Navigator**. The program remembers all of this.

The **tabs** above the drawing show only the **Floor plan**, **3D**, **SKETCH** and the **open view** (the section,
elevation, sheet, worksheet...): everything else opens from the Navigator, with a double-click.

### The View Map and the Publisher Sets (as in Archicad)

![The View Map of the sample project: plans, sections, elevation, detail and the perspectives, each with its own scale and layers.](manual/mapa-de-vistas.jpg?v=527ceaec)

Besides the **Project Map** and the **Layout Book**, the Navigator has two more buttons in its title.

**View Map** (the eye icon) — the **saved views**, as in Archicad. A **view** is a viewpoint of the Project Map (the
plan of a story, a section, an elevation, a detail, a worksheet or the 3D **camera**) stored with its **View
Settings**: the **ID** and **name**, the **layer combination**, the **scale**, the **graphic override** and the **zoom**.
This is how you get, for example, *0. FLOOR PLAN* at 1:100 for the city hall and *75 FLOOR PLAN* at 1:75 with other
layers, each one ready to go on a sheet. In the Navigator, views have a **blue icon**; Project Map viewpoints, a black one.

**The order of the views** (8 Dec 2026): drag a saved view with the mouse above or below another. A blue line shows where it goes
(upper half of the row: before; lower half: after); dropped on a view in another folder, it goes into that folder, at that place.
Dropped on a folder name, it goes into the folder, as before. **Ctrl+Z** undoes it.

**Step by step — saving a view (as in Archicad):**
1. In the **Project Map**, **right-click** the viewpoint (e.g. *0. Ground floor*) and choose **Save Current View…**. You
   do not need to open the story first. (With the view open, **＋ Save view** in the View Map, the **Save Current View…**
   button in Properties and **Documentation ▸ Save Current View…** do the same.)
2. The **Save View** window opens (the View Settings), with the screen's settings:
   - **Identification**: **ID** and **Name** — **By Project Map** (they follow the viewpoint: *0.* and *Ground floor*),
     **Custom** (type it) or, for the ID, **None**. **Source** shows where the view comes from.
   - **General**: **Layer Combination** (the layers the view shows), **Scale**, **Graphic Override** and **Model View Options** (the view's Model View Options combination).
   - **2D/3D Documents**: **Zoom** — **Zoomed area** (the screen zoom, if the viewpoint is open) or **Fit in window** —
     and **Ignore zoom when opening this view**. On a plan, the **Floor Plan Cut Plane Settings…** button (see *Floor Plan
     Cut Plane*, below): the view keeps its own cut plane.
   - **3D Only** (for the 3D view): the stored camera and 3D Cutting Planes.
   - **Get Settings from Current Window** takes the screen's settings again (with the viewpoint open).
3. **Create**: the view goes into the **View Map** (the eye icon), with the blue icon.

A drawing placed on a sheet from a saved view has the **Original Scale**, as in Archicad: change the scale, the layer combination or the graphic override in the **View Settings** and the drawing on the sheets changes too. If the view you edited is the open one, **OK** already applies to the window (choosing a "NO FURNITURE" combination removes the furniture from the section at once), without changing the zoom. If you chose another scale for it on the sheet (the sheet panel, under **Views on this sheet**), that scale stays. When the project changes, the sheet updates **at once**: a changed section or elevation shows its previous drawing while the new one is computed in the background, and the new one comes in by itself shortly after (usually in under 1 to 2 seconds), without freezing the sheet. Only a view never drawn before (just placed on the sheet, or right after opening the project) shows "Calculating…" for a moment. PDF, DXF, SVG and printing always wait for the full, up-to-date drawing.

**The view name on the sheet follows the saved view** (Archicad's *Drawing Name: By View*): rename the view in the **View
Map** (for example, from "FOUNDATION" to "FOUNDATION PLAN") and the name also changes under *Views on this sheet*, in the
Layout Book and in the view title on every sheet. If you **type another name** for it in the sheet list, that name stays
(Archicad's *Custom*); **deleting** what you typed makes it follow the saved view again. Older projects, where the name
was copied onto the sheet, now show the saved view's name (a view duplicated on the sheet, with " (2)", keeps its own).

**Step by step — using and changing the view:**
1. **Double-click** opens the view **with its settings**: the story (or the section, the 3D camera), the layers, the
   scale, the override and the zoom.
2. **Click** the view: below, **Properties** shows the **ID**, the **name** (both can be typed right there; typing makes
   them custom), the **layers**, the **scale** and the **override**, and the **Settings…** button.
3. **Settings…** (or the **⚙** at the bottom, or right-click ▸ **View Settings…**) opens the same window; **OK** saves,
   **Cancel** gives up. **Ctrl+Z** undoes.
4. **Folders**: **＋ Folder** (or right-click ▸ **New Folder**) creates a folder; **drag** views into it (and out, onto the
   project name). Deleting the folder does not delete the views: they go back to the root.
5. **Place on a sheet** (as in Archicad): open the sheet (Layout Book, double-click), go back to the View Map and **drag
   the view onto the sheet**: it lands **where the mouse was released**, with the view's name, scale, layers and
   override. The **Place on sheet** button (and right-click ▸ **Place on the open layout**) puts it in a free spot. You
   can also drag a viewpoint from the **Project Map** straight onto the sheet (with the screen's scale and layers).
6. **Rename** (**F2**) and **Delete** (**✕** or **Del**), from the bottom bar or the right-click menu.

**Floor Plan Cut Plane** (1 Dec 2026, as in Archicad) — the plan is the building **cut by a horizontal plane**: whatever
it crosses is shown cut. Its height, measured from each story's floor, is **1.20 m** by default and applies to all
stories. It decides: a **wall from a lower story** that rises past the cut plane of the story above (one linked to
Home + 2, or a tall one with its own height) appears cut on the upper plan; **doors and windows** show the part the plane
crosses (the leaf, the transom); the outside **IFC model** on the plan goes from the floor up to the cut plane.

**The wall and the cut plane** (1 Dec 2026, as in Archicad): only the wall the plane **crosses** is shown **cut**, with the
cut hatch (Hatch — plan and section) and the thick line. A wall **entirely below** it (a 1.00 m low wall with the cut at
1.20 m) is shown **in view**: only its outline, as a **thin line**, without the cut hatch; a composite one, without its
layers. A wall **entirely above** (its base raised past the cut) is shown **dashed**. Where they meet, the cut wall keeps
the corner and the one in view butts against it. Lower the cut plane (e.g. 0.80 m) and the low wall is shown cut.

**Step by step — the hatch of an uncut wall:**
1. Select the wall and open **Settings…**.
2. In the **Hatch — plan, uncut** section, choose **Own hatch** (by default: **None (outline only)**).
3. Choose the pattern and colour, as for the cut hatch, and click **OK**. It only shows when the wall is below the cut
   plane; when cut, the Hatch — plan and section applies.

**Step by step — changing the cut plane:**
1. **Documentation ▸ Floor Plan Cut Plane…** opens the **Floor Plan Cut Plane Settings** window. The drawing on the left
   shows the plane (in blue) and the limits.
2. **Cut Plane Height relative to Current Story**: type it in the project unit (e.g. *150* cm).
3. **Relative Floor Plan Range**: **Show up to** — **Current Story** or **Story(s) above** (with the number of stories) —
   and **Show down to** — **Current Story** or **Story(s) below** —, each with its **Offset**. By default: up to 1 story
   above, down to the current story. If the cut height falls outside the range (a low story, like the Foundation), the
   plane goes to its limit, as in Archicad; the last line of the window shows the cut elevation on the active story.
4. **Absolute Display Limit**: **Show down to** — **Project Zero** or a story — and the **Offset**.
5. **OK** saves it in the project (**Ctrl+Z** undoes); **Cancel** gives up.

**A saved view** keeps its own cut plane: saving the plan (Save Current View…) takes the screen's; in the **View
Settings**, the **Floor Plan Cut Plane Settings…** button changes only the view's. **Opening the view** puts its cut plane
on the screen, and **on the sheet** the view uses its own.

In Archicad, the Relative Range and the Absolute Limit apply to elements whose **Show Projection** is limited (in their
settings); ARKITETUS does not have that option on elements yet: the values are kept, and only the range already acts,
bringing the cut plane inside it. Stairs keep their break line at 1.50 m (NBR 6492).

The 3D view can be saved (the camera) and opened, but it does not go on a sheet yet. Archicad's View Settings also have
the Pen Set, Model View Options, Partial Structure Display, Renovation Filter and Design Options: ARKITETUS does not have
those features, so they do not appear.

**Publisher Sets** (the printer icon) — each set is a list of sheets and a **format**. **Publish** generates all the
files at once, without opening sheet by sheet.

**Step by step — publishing the set of sheets:**
1. In the Navigator, click the **printer** (Publisher Set) and then **＋ Set**. The set is born with the **PDF** folder,
   with **all** sheets checked **☑**. (Or use **File ▸ Publish…**.)
2. To have the same sheets in another format, **right click** the set and choose **New Folder**. After PDF comes **DWG**, already in DWG; type another name if you want and press **Enter**.
3. Click the **☑** mark of a sheet to take it out of that folder (**☐**); click again to put it back.
4. The **format** belongs to each folder: select the folder and choose it on the bottom list (a folder named PDF, DWG, DXF or SVG is renamed along; a name you gave stays): **PDF (one file)**, **PDF (one per sheet)**,
   **DXF**, **DWG** or **SVG** (one file per sheet).
5. Select the set (or any folder or sheet of it) and click **Publish**: the whole set comes out at once, all folders. With no Path, the files go to the **downloads folder**, with the folder name in front (e.g. *PDF - 01 Plans.pdf*). Publish waits for the project images (the master logo, the image hatches of the elevations) and for the views still being rebuilt: the file always comes out complete, even when published right after opening or changing the project.

**Publishing to a folder on the computer** (as in Archicad):

1. **Right click** the set and choose **Publish Properties** (or select the set and click **⚙**, at the bottom).
2. Choose how to save: **Create real folder structure** (each folder of the set becomes a folder on disk, with the sheets inside), **Create flat file structure** (everything straight in the Path) or **Create a single file (PDF)** (all sheets in one PDF, named after the set).
3. In **Path**, click **Browse…** and choose the folder, or type the whole path (e.g. `D:\DELIVERIES`). Below, the window shows the folders that will be created.
4. Click **OK** and then **Publish**. The notice tells how many files were saved and where.

Archicad example: the set **1 - Layouts**, with the **PDF** and **DWG** folders and the same sheets in both, Path `D:\DELIVERIES` and real folder structure. One click on **Publish** saves `D:\DELIVERIES\PDF\00 CITY HALL.pdf`, `D:\DELIVERIES\DWG\00 CITY HALL.dwg` and the others. Each file has the sheet's ID and name; publishing again replaces the file with the same name.

Right clicking a folder gives **Rename Folder…** and **Delete**. A set from an old project shows as a single folder with its name and comes out with the same names as before.

> [!NOTE]
> Only the program itself saves to the folder: another site open in the browser cannot. The folder window is the system's (on Linux, zenity's). Differences from Archicad: the format belongs to the folder, not to each sheet; there are no folders inside folders; and there is only the **Save files** method (Archicad also publishes to BIMcloud and prints).

You can have several sets (e.g. *City hall* as a single PDF and *Site* in DWG). Double-click a sheet in the set to open it.

### The Info Box and the Settings (as in Archicad)

The **Info Box** is the strip just below the edit bar. It shows, in a single row, the **main** settings of what is in
focus, and you change them right there, without going to the panel:

- **With something selected:** the icon and the name (e.g. *Wall*, *Walls (3)*) and its fields — for a wall,
  thickness, reference line, height and base; for a door/window, type, width, height and sill; for a slab, thickness
  and position; for a column and a beam, the section; and the **layer**.
- **With nothing selected:** the settings of the **active tool** — what applies to the **next** element (the thickness
  of new walls, the door/window to insert, the slab thickness, the roof pitch...).

The Info Box fields are **the same** as the right panel's: change one and the other changes, with the same rules and
the same **Undo** (Ctrl+Z).

**Step by step — changing from the Info Box:**
1. Select the wall (or choose the tool).
2. In the Info Box, type the value (e.g. thickness **20**) and press **Enter** — or pick from the list.
3. Done: the wall changes. **Esc** in the field discards what was typed.

**The selection no longer takes up the right panel:** with something selected, all its settings are in the Info
Box and in **⚙ Settings…** (the dialog has the same fields this manual calls the "right panel").
**The exception is the commands that use the drawing** — while the Settings dialog is open the drawing is locked, so
they stay in the **right panel, below the Navigator**, as soon as you select the element: **Cut a hole with a 2D
drawing of this view…** and **Remove the last hole** (wall, in a section or elevation), the **Holes** of slabs and
roofs, **Edit a step** (stair), **Eave sides / Planes and gables** (roof) and **Pass to other windows/doors** (the
the syringe, already with the opening). The Settings dialog says so at the bottom when the element has any of them.

**The Settings (the full dialog):** the **⚙ Settings…** button, right after the Info Box fields, opens the
**Selected Wall Settings** dialog (or *Selected Column*, *Selection — Walls (3)*...), with **all** the panel settings in
a larger window. While it is open, the drawing behind it is frozen.

1. Change whatever you want in the dialog.
2. **OK** (or **Enter** in a field) keeps everything.
3. **Cancel** (or **Esc**, or the **✕**) **undoes everything** changed in the dialog — the element goes back to how it
   was and stays selected.

**The dialog's panels (as in Archicad):** when the settings don't fit in the dialog, each group becomes a **grey bar
with the little ▾ arrow** — the element's own (e.g. *Wall*) first and open; *Hatch — plan and section*, *Show on
stories* and the others closed; *Layer* and *ID* in **Classification and layer**, at the end. **Click the bar** to open
or close the panel; the program remembers which ones you left open. With several panels open, the dialog's **scroll
bar** goes down to the end — **OK** and **Cancel** are always visible. When everything fits, the dialog shows it all at
once, without bars.

**The tool Default Settings:** **double-click the tool icon** in the left box (e.g. **Slab**). The **Slab Default
Settings** dialog opens, with the settings of the **next** elements. It only has **OK**: these settings do not touch
the drawing. The same two commands are in the **Edit** menu (*Settings of the selection…* and *Tool default
settings…*).

To remove the Info Box from the screen: **Windows ▸ Info Box**. The program remembers.

### Keyboard shortcuts

| | |
|---|---|
| **P** | Wall — click to start, click to chain, **Esc** or double click ends |
| **E** | Opening (door/window) — choose the type on the right panel and click on a wall. The swing door and the 1-leaf sliding door ask for a second click, for the opening side |
| **C** | Section — two clicks define the line; then choose **where it looks**. (With an outline being built, C closes the outline — see below) |
| **J** | Slab — click the corners, or use the wall outline; floor or ceiling |
| **K** | Roof — perimeter, sides with eaves (right button), eave, number of slopes, fall; in Settings, the Edge Angle (vertical or perpendicular) |
| **⇧I** | Column — click where it goes; the section and the height are on the panel |
| **⇧V** | Beam — two ends; the section, the height and the plan line type are on the panel |
| **M** | Move — click the objects, the **right button** ends the selection, then the base point and the destination |
| **Shift** held (moving, copying, pulling a grip, drawing) | **Align**: locks the direction the mouse is going; the mouse on a point of another element aligns with it |
| **F** | Fillet — click both walls, on the part that should stay: they extend or trim until they form the corner |
| **T** | Trim — click the part of the wall **or line** that should go: it cuts up to what crosses it |
| **X** | Extend — click near the end that should grow: it goes up to what is in front |
| **V** | Copy — selection, base point, destination; each click leaves one more copy |
| **R** | Rotate — selection, rotation center, reference arm, destination (or the typed angle) |
| **L** | Mirror — selection and the two points of the axis |
| **Esc** | Leaves the command. With no command, **click an object** to select it, or drag a **window**; **Shift** adds; **Del** deletes |
| **Space** (a tap) | the same as **Enter**: ends the command in progress (the polyline, the chain of lines, the outline of the slab, zone and roof, the dimension points, the railing), as in AutoCAD. **Holding** Space and dragging still pans the view, and **Space + click** still inverts Quick Selection |
| **D** | Dimension — click a wall (the whole wall) or the corners; then where the line goes |
| **⇧F** | **Elevation**: two clicks define the line; then click on the side it looks at (the Eye cursor). See *Elevations, as in Archicad* |
| **⇧Y** | **Mesh**: click the corners of the outline. Selected, click a point and use **Elevate**. See *The Mesh Tool* |
| **⇧E** | **Grid**: two clicks define the line, with a bubble at each end. See *The Grid Tool* |
| **⇧W** | **Detail**: two corners of the region and the place of the marker — the enlarged region (1:10, 1:5...) gets its own tab |
| **H** | Hatch — click inside a rectangle, closed polyline, circle, ellipse, room or outline made of loose lines |
| **Alt** + click | **Pick Up Parameters**: the eyedropper recognizes the element, takes its properties and activates its command. **Ctrl + Alt** + click applies to another |
| **I** | Wall by face: flips the side the wall grows to |
| **O** or **F8** | Turns ortho on/off |
| **F10** | Turns polar on/off |
| **G** | Turns the guides on/off |
| **⇧L ⇧P ⇧R ⇧C ⇧E ⇧A** | 2D drawing: **L**ine, **P**olyline, **R**ectangle, **C**ircle, **E**llipse, **A**rc |
| **⇧B** | **Object**: places a library item (2D or 3D) |
| **⇧X** | **Marquee**: marks the area that F5 shows in 3D |
| **F5** | Shows the selection or the Marquee in 3D (to reload the page: Ctrl+R) |
| **⇧D** | **Split** (*Dividir*): splits the wall, slab or 2D line in two pieces by a guide line or a 2D line crossing it (also on the sheet and the master layout) |
| **⇧T** | Text — click where it starts and type; **Enter** confirms, **Shift+Enter** makes a new line |
| **⇧M** | **M**easure — the distance between two points |
| **Z** | Zone — click inside a room or a closed 2D outline; or draw it by rectangle/polygon |
| **space** | In Zone, Slab and Roof: takes the closed outline under the cursor (Archicad's magic wand) |
| **PageUp / PageDown** | Goes to the story above / below |
| **Tab** / Shift+Tab | With the mouse still over several objects: highlights the next one below; the click selects. Over the **blue measurement** of a door or window, opens the value to type |
| **C** | **Close** — **during** a drawing, closes the outline (line, polyline, slab, zone, hatch). With no drawing in progress, C is still the **Section** |
| Ctrl+C / Ctrl+V | Copies the selected 2D drawing, text, hatch and **image** and **pastes into another view** (plan → section, section → sheet…) |
| **Ctrl+F** | **Find & Select**: the palette that selects by criteria |
| **Ctrl+A** | **Selection filter**: takes everything of the active tool type — or the **similar** ones to what is already selected |
| **⇧O** | **Offset**: parallel at a distance, for walls and 2D drawings (also on the sheet and the master layout) |
| **⇧S** | **Stretch**: stretches by window — the thick one takes **all stories**; on the sheet and the master layout, only the sheet lines |
| wheel | Zoom · **space** or middle button pans the screen |
| Ctrl+Z / Ctrl+Shift+Z | Undo / redo |
| Ctrl+S / Ctrl+Shift+S | Save (over the same file) / Save as |

A strip at the top of the drawing area always says what the next step is.

### All commands, one by one

**The top bar**, from left to right:

| Button | What it does | Where it is explained |
|---|---|---|
| **New** | starts a blank project or one from a **template** | *Opening*, *Templates* |
| **Open** | opens an `.ark` file (or the old `.json`) — or an AutoCAD/ZWCAD drawing (`.dxf`, `.dwg`) as a new project | *Opening*, *Opening an AutoCAD drawing* |
| **Save** (Ctrl+S) | writes to the project file | *Opening* |
| **Save as** (Ctrl+Shift+S) | writes to a new file — or as a **template**, in the TEMPLATES folder or in a folder you choose (**Save the template in…**) | *Opening*, *Templates* |
| **↶** and **↷** | undo and redo (Ctrl+Z and Ctrl+Shift+Z) | — |
| **cm / m / mm** | the unit of what is typed and shown | *Unit* |
| **Ground floor (0,00)** (the list) | the story you draw on | *Stories* |
| **Stories** | the **Story Settings** (also: Navigator, right-click on Stories): Insert Above/Below, name, elevation, height, Delete Story | *Stories* |
| **Layers** and the **Complete** list | the layers window and the screen combination | *Layers* |
| **Ortho** (O or F8) | horizontal and vertical only | *Ortho and polar* |
| **Polar** (F10) and the step (5° to 90°) | the cursor sticks to multiples of the angle | *Ortho and polar* |
| **Guides** (G) | the automatic alignments from the ends | *Guide lines* |
| **Osnap ▾** | which points attract the cursor | *Osnap*, just below |
| **▦ ▾** | grid lines and origin mark | *The screen* |
| **◐ ▾** | language and color theme | *The screen* |
| **The menus** (the strip at the top) | File, Edit, View, Modeling, Documentation, Options, Windows and Help; **View ▸ Frame** puts the whole drawing on screen (the old Fit) | *The menus* |
| **The Navigator** (top right) | Project Map, View Map, Layout Book and Publisher Sets: double-click opens; **right-click** gives the item's commands (Save Current View…, Story Settings…); **search**; drag the view onto the sheet | *The Navigator*, *The View Map* |
| **Floor Plan Cut Plane…** (Documentation; and in the View Settings of a plan) | the cut height relative to the story, the Relative Floor Plan Range and the Absolute Display Limit; OK saves, Cancel gives up | *Floor Plan Cut Plane* |
| **Uncut Elements** (section or elevation Settings ▸ Model Appearance) | Texture Fill (presentation, with the images), Color (without the images) or None (technical); and the Fill Foreground in View | *Uncut Elements* |
| **Layout Book** (Navigator, or Documentation ▸ Layout Book) | ＋ Sheet, ＋ Master, ＋ Folder, Settings… and ✕; the Masters folder; dragging organizes and assigns the master | *Layout Book* |
| **Turn Type** (click the landing of the selected stair) | the landing flat or with steps; which flight the steps come from | *Stair: Turn Type and spiral* |
| **Stair with three flights** (Shape ▸ Three flights) | three flights and two turns of 90° or 180°, each with its own side and turn | *Stair: Turn Type and spiral* |
| **Spiral stair** (Shape ▸ Spiral) | the steps around a center, with the Turn and the Inner radius | *Stair: Turn Type and spiral* |
| **Niche** (Holes ▸ Niche, on walls, slabs and roofs) | the hole with a depth, from the top or the bottom | *Niche: the hole with a depth* |
| **Edit the niche** (Holes ▸ the list, with the element selected) | Through or Niche, depth and face of each hole; the ✕ removes only that one | *Niche: the hole with a depth* |
| **Selection window in SKETCH** (drag with Select) | to the right, what is entirely inside; to the left, what it touches | *SKETCH: selection window* |
| **Drag a DWG or DXF** onto the screen | comes in where dropped, in the right unit; on a sheet, the title block window | *Dragging a DWG in* |
| **File ▸ Print the open sheet** | sends the sheet to the printer | *Why not use "Print" to make the PDF* |
| **View Map** (Navigator, the eye) | saved views with name, scale and layers; ＋ Save view, double-click opens, Place on sheet, Rename (F2), ✕ | *The View Map and the Publisher Sets* |
| **Publisher Sets** (Navigator, the printer) | sets of sheets with a format (single PDF, PDF per sheet, DXF, DWG, SVG); ☑ picks the sheets; Publish generates everything | *The View Map and the Publisher Sets* |
| **Composite walls** (Options ▸ Composites…) | layered walls (plaster, brick, plaster...) with each layer's hatch on the plan and in the section; Structure in the panel and for new walls; ⇄ Flip the layers | *Composite walls* |
| **Composite slabs and roofs** (Structure) | slab and roof in layers, parallel to the top face in the section; Use in: walls, slabs, roofs in the Composites window | *Composite slabs and roofs* |
| **Navigator width** | drag the Navigator's left edge | *The Navigator* |
| **Navigator height** | drag the line right below the list (above the buttons and Properties), in any tab; the height is kept | *The Navigator* |
| **Line Types** (Options ▸ Element Attributes ▸ Line Types…) | solid, dashed or symbol; the list with samples on the Infobox; create, duplicate, edit with the flags, Paste to Pattern; Model or Paper size; saved in the project | *Line Types* |
| **Vectorial fills** (Options ▸ Element Attributes ▸ Fills…) | create and edit fills: the unit drawn on the grid, the size, the rotation, Paste to Pattern from the drawing, Restore Factory; saved in the project | *Vectorial fills: create and edit* |
| **Display Order** (Edit ▸ Display Order) | Bring to Front, Bring Forward, Send Backward, Send to Back, Reset Display Order: what stays in front among lines, objects, fills, zones, images, dimensions and texts | *Display Order* |
| **Dimension marker** (dimension Settings ▸ Marker) | tick, filled or hollow dot, filled or open arrow, each with its size; also in PDF and DXF | *Dimension marker* |
| **Structural Function** (Settings ▸ Classification and Properties) | Automatic, Structural Element or Non-Structural Element; on walls and roofs, Count the weight in the structural calculation; on roofs, Roof weight (kN/m²) | *What the Structural Function is* |
| **To VigaWeb Pro** (File ▸ Export ▸ To VigaWeb Pro…) | the .vigaweb file for the structural calculation, with the check before saving | *Exporting to VigaWeb Pro* |
| **Only the structure and the loads** (File ▸ Export ▸ The model in IFC…, Elements) | the IFC for the calculation: the same as To VigaWeb Pro takes | *Exporting IFC for the calculation* |
| **Text font** (Options ▸ Text font…; Font in the text, zone, label and dimension style Settings; Name font and Scale font in the view Title on the sheet) | any font installed on the computer (⌕ brings the list); the project's and each element's | *Text font* |
| **.pat hatches** (Options ▸ AutoCAD hatches) | imports AutoCAD hatch patterns (mm or inches) into the hatches; saved in the project | *AutoCAD hatches (.pat)* |
| **Dashboard** (Quantities) | the big numbers, the bars and the items by construction stage; clicking a row selects the elements on the plan | *The quantities dashboard* |
| **Excel workbook** (Quantities) | the formatted workbook: cover, summary, charts and one sheet per table, with filter and totals | *The Excel workbook, the budget worksheet and the PDF report* |
| **Budget worksheet** (Quantities) | another workbook, with the columns used with SINAPI; you fill in the code, the price and the BDI | *The Excel workbook, the budget worksheet and the PDF report* |
| **PDF report** (Quantities) | the dashboard and the tables on A4 sheets | *The Excel workbook, the budget worksheet and the PDF report* |
| **Materials and Prices…** (Options, or the button on the Quantities dashboard) | the prices of cement, lime, sands, gravel, steel by bar size, bricks, roof tile, gutters and flashings...; the mixes, the concrete by fck and the waste; gives the materials cost on the dashboard, the workbooks and the PDF | *Materials and prices: the building cost* |
| **fck** (Settings of the beam, column, grade beam, pile cap, bored pile, slab and lintel) | the concrete strength (15 to 40 MPa; factory default 20 MPa): changes the mix and the cost | *Materials and prices: the building cost* |
| **Unit value** (Settings of the door, window and gate) | the price of one unit, already with what it takes to install; All of this type | *Materials and prices: the building cost* |
| **Sill** and **Threshold** (Settings ▸ Estimate of the window and door) | unchecked, the piece leaves the quantities and the estimate | *Materials and prices: the building cost* |
| **Price per m²** (Finishes window) | the price of the finish, for the cost in the quantities | *Materials and prices: the building cost* |
| **Logo…** (Quantities) | the image on the cover of the workbook and of the report | *The Excel workbook, the budget worksheet and the PDF report* |
| **IFC** (File ▸ IFC (BIM) ▸ Save as IFC…) | the BIM model with the chosen translator: IFC4 for Archicad and Revit (editable walls, slabs, columns and beams, doors and windows in openings), IFC2x3 or Reference View | *Exporting the model to IFC (BIM)* |
| **Import IFC Model…** (File ▸ IFC (BIM)) | an external model (structure, plumbing, electrical) as a reference, filtered by discipline, class and story; discipline colors in 3D and plan | *Importing external IFC models* |
| **IFC Models in the Project…** (File ▸ IFC (BIM)) | show, opacity, colors, position, disciplines, classes, stories, layers, reload, delete | *Importing external IFC models* |
| **Classification Manager…** (Options) | classification systems and the IFC type of each classification | *Element classification* |
| **The Info Box** (below the edit bar) | the main settings of the selection or of the tool in one row; **⚙ Settings…** opens the full dialog (OK / Cancel); double-click the tool icon: the Default Settings | *The Info Box and the Settings* |
| **The edit toolbar** (below the top bar) | Move, Copy, Rotate, Mirror, Fillet, Trim, Extend, Split, Offset, Stretch | *Editing* |
| **Trace** (bottom bar) | another story tinted beneath the active one, to draw on top | *Trace & Reference* |

**The tools** (the left toolbox, in Archicad's groups; the edit tools on the edit toolbar, at the top):

| Group | Tool (key) | What it does | Where it is explained |
|---|---|---|---|
| Modeling | **Wall** (P) | chained walls, by the axis or by the face | *Drawing*, *Wall by the face* |
| Wall settings | **Top of the wall** (Home + 1, + 2..., Not linked) and **Top offset** | the wall rises through the upper stories and appears cut in their plans | *Wall height and base* |
| Settings and Infobox of wall, slab, roof, column and beam | **Home Story** | shows the element's story; changed, it moves the element to another story | *Wall height and base* |
| Column settings and Infobox | **Top** (Home + 1, + 2..., Not linked) | the column rises through the upper stories and appears cut in their plans | *Columns and beams* |
| Wall settings | **Finish at the ends** (None, At the start, At the end, At both ends) | the plaster (the outer layer of the composite) wraps the free end of the wall: plan and quantities | *Wall height and base* |
| Wall settings | **Baseboard** (Type, Height, Thickness, Embedded, Side, Material) | the baseboard on the face, stopping at doors: 3D, section, elevation and quantities (meters) | *Wall height and base* |
| Wall settings | **Flashing on top (wall, parapet)** | the 1 cm sheet with a 1 cm drip edge on each side: 3D, section, elevation and quantities (meters) | *Wall height and base* |
| Wall settings | **Brick or block**, **Laying** (standing, lying), **Laying mortar** (1.5 or 2 cm) | the Bricks and blocks table in the quantities, from the masonry area without openings, structure and lintels | *Wall height and base* |
| Modeling | **Opening** (E) | doors, windows, gate, open span | *Openings* |
| Viewpoint | **Section** (C) | the section line and the side it looks to | *Sections* |
| Modeling | **Slab** (J) | floor or ceiling slab, with holes and cuts | *Slabs* |
| Slab settings | **System** (Solid concrete, Precast H8 to H25 with ceramic or EPS; on the ground floor, Subfloor) | the Slabs table: concrete or topping, 2 cm screed, area to finish, 2 cm plaster and paint underneath | *Slabs* |
| Modeling | **Roof** (K) | perimeter, eaves, slopes, gutters | *Roofs* |
| Modeling | **Column** (⇧I) and **Beam** (⇧V) | the concrete structure | *Columns and beams* |
| Modeling | **Stair** (U) | straight, L or U stair, by Blondel's formula | *Stairs* |
| Modeling | **Guardrail** (on the stair panel) | guardrail / handrail on one side of the stair, 6 models; follows the stair | *Stairs* |
| Modeling | **Ramp** (⇧U) | straight, L or U ramp, by the slope (NBR 9050: up to 8.33 %); curve, bend, landings and guardrail like the stair | *Ramps* |
| Modeling | **Guardrail** (⇧H) | free guardrail: drawn point by point (curve, add vertex) or on the slab outline; part thicknesses; axis offset to the left or right | *Free guardrail and the thicknesses* |
| Edit toolbar | **Move** (M) | takes the selection from one point to another | *Move* |
| Edit toolbar | **Move by grip** (palette; Ctrl copies) | moves or copies the element from any of its grips | *Move and copy by any grip* |
| Edit toolbar | **Align with Shift** (held) | moving, copying, pulling a grip or drawing: locks the direction and aligns with the point of another element | *Align with Shift* |
| Edit toolbar | **Copy** (V), **Rotate** (R), **Mirror** (L) | copies, rotation and mirror | *Copy, rotate and mirror* |
| Edit toolbar | **Fillet** (F), **Trim** (T), **Extend** (X) | closes corners, deletes stretches, extends ends | *Fillet, Trim and Extend* |
| Edit toolbar | **Split** (⇧D) | splits the wall, slab or 2D line in two by the line crossing it; also on the sheet | *Split* |
| Edit toolbar | **Offset** (⇧O) | the parallel at a distance; also on the sheet | *Offset* |
| Edit toolbar | **Stretch** (⇧S) | stretches by window, also on all stories; on the sheet, the sheet lines | *Stretch* |
| Documentation (2D drawing) | **Line** (⇧L), **Polyline** (⇧P), **Rectangle** (⇧R), **Circle** (⇧C), **Ellipse** (⇧E), **Arc** (⇧A) | the 2D drawing | *2D drawing* |
| Modeling | **Object** (⇧B) | places a library item (2D or 3D) | *Libraries and Objects* |
| Toolbox | **Marquee** (⇧X), with **F5** | marks an area; F5 shows only it in 3D | *Marquee and F5* |
| Top bar | **3D Cutaway** | planes that cut the model in the 3D view | *3D Cutaway* |
| File | **Exit** | closes the program; with unsaved changes, it asks first | *Exiting the program* |
| Help | **My account…** | (on the website and in the installed version) the name, the e-mail, the license validity and Sign out | *The account (free sign-up)* |
| Help | **About ARKITETUS** | the version, creation date, credits, the contact (contato@arkitetus.com.br) and the **Support ARKITETUS** button (donation, on www.arkitetus.com.br/doar) | *Exiting the program* |
| Corner hotspot | **drag onto the neighbouring corner** | deletes the corner (slab, roof, mesh, zone, hatch, lot, polyline), as in Archicad | *Deleting a corner* |
| File | **Open sample project** | opens a copy of the sample house, with the plans, sections, 3D and sheets | *The sample project* |
| File | **Open by double click** | the `.ark` opens in the installed program (and in the Edge or Chrome app) with the project | *The project file (.ark) and the double click* |
| File | **Save** (Ctrl+S) | saves the project and the **.arkbak backup** in the same folder; opening a damaged `.ark` offers the backup | *The backup copy (.arkbak)* |
| Slab settings | **Reference Plane Location** | Top, Bottom, Core Top and Core Bottom: the plane of the offset; in 3D, the thick blue line | *Slabs* |
| Options ▸ Finishes and Image fills… | **OK** / **Cancel** | OK keeps what was done in the window; Cancel leaves without keeping anything | *One window: Finishes and image fills* |
| Edit | **Find & Select…** (Ctrl+F, or the magnifier on the top bar) | selects by criteria (type, layer, story, thickness, height, name, ID, Marquee), with **and**/**or**, Copy Settings, Selection **+** and **−** and the sets saved in the project | *Find & Select* |
| Arrow Infobox | **Quick Selection** (or **Edit ▸ Quick Selection**) | on: a click on any part selects; off: only the outline; **Space** + click inverts it | *Quick Selection* |
| File | **Import…** | DXF, DWG, PDF, OBJ, STL, GLB, glTF and SKP in one place | *Import* |
| File | **Import…** (a PDF) | the PDF page becomes an editable 2D drawing (lines, arcs, hatches, texts and layers), at the chosen scale | *Import a PDF as a 2D drawing* |
| File | **Import…** (the sketch, destination Sketch → plan) | the AutoCAD/ZWCAD sketch becomes the plan: walls, doors, windows, floors, named zones and the lot | *The AutoCAD sketch becomes the plan* |
| File | **Libraries and Objects ▸ Save Selection as ▸ Object, Door, Window** | saves the selection in the library | *Libraries and Objects* |
| Infobox | **Surface ▾** | the material of each face of the element | *Surface Override* |
| 3D view | **Render with AI…** (also in View) | realistic AI image tied to the geometry: time of day, **lights on** by place, automatic description, camera and volumes always kept (with a notice when the AI changes them), **quality reference** (the approved photo applies to every new image), variations, quality (1K, 2K, 4K), gallery; **Retouch** with colored marks (one color and one request per element); **Upscale** 2× or 4K; **Model** (Nano Banana Pro or 2.1); **Video** 5 to 15 s (Kling O3 Pro or Seedance 2.0, movement, final image, estimated cost) | *Render with AI* |
| View | **Humanized Plan with AI…** | the floor plan (of the story or from an image) becomes a colored presentation plan seen from above: floors by room, furniture, garden and shadows; the original linework on top (exact walls, texts and dimensions); the whole plan, without cropping | *Humanized plan* |
| Plan (object selected) | Furniture **stretch hotspots**; **Tab** rotates the piece before placing | changes width and depth on the plan (the list of pieces in the tutorial); 90° per Tab | *Parametric furniture* |
| Render with AI | **⛶ Full screen** (or double-click the bar) | the window fills the whole browser; the corner resizes it | *Render with AI* |
| Library Manager | **Landscaping** (Libraries in Project) | trees, palms, shrubs and hedges, 2D only; hand-drawn or geometric, colored or black and white; plan, elevation and section | *Landscaping* |
| Bottom bar | **Graphic Override ▸ Apresentação colorida** (or the **Presentation style** in a combination) | the presentation plan without AI: floor by zone, wall shadows and colored furniture; vector, on the layout and PDF | *Graphic Overrides* |
| 3D view | **Surface Painter**, **Cut Surface Display**, **M** (Move) and hot spots | paints one face (also on objects; Shift: its whole material); the cut color; edits directly in 3D | *Editing directly in 3D* |
| Layers | **Wireframe** | in 3D, only the edges of what is on the layer | *Layers* |
| Modeling | **Mesh** (⇧Y) | the surface by the elevations of its points: terrain, sidewalk, street; Elevate on plan and in 3D, new points, hole, materials and favorites | *The Mesh Tool* |
| Documentation | **Grid** (⇧E) | the axis line with a bubble at each end; hot spots lengthen and stagger | *The Grid Tool* |
| Edit | **Pick Up Parameters** (Alt + click), **Inject Parameters** (Ctrl + Alt + click) | the eyedropper and the syringe, in any command | *Pick Up and Inject Parameters* |
| Modeling | **Connect ▸ Solid Element Operations…** | Subtraction, with extrusion, Intersection and Addition between elements | *Solid Element Operations* |
| View | **Zoom** (**−**, **+**, **Window**, **Fit**, **‹**, **›**, on the bottom bar) | moves away and closer, enlarges a rectangle, puts the whole drawing on screen and returns to previous zooms | *Zoom* |
| View | **Standard Views**, **Parallel Projection**, **3D View Styles** | camera and style of the 3D view | *Navigating in 3D* |
| Modeling | **Door and Window Editor…** | door or window type from its sizes; click the leaf to divide | *Door and Window Editor* |
| Modeling | **Opening ▸ Type** (Doors, Gates, Windows) | pivot, folding, double-acting, pocket, with transom; up-and-over, sectional, roller, sliding, swing and pivot gates; sash, casement, tilt-and-turn, top-hung, louvered windows | *Door, window and gate types* |
| Options | **Complex Profiles ▸ Profile Manager…** / **Capture Profile from Selection** | the drawn section (hatches) for wall, beam, column and cove: New, draw, drag corners, Use with | *Complex profiles and coves* |
| Modeling | **Brise-soleils and panels** | slatted screens, vertical or horizontal louvers and panels, along a two-click line; ready-made models, the slat from a complex profile; in meters in the quantities | *Brise-soleils and panels* |
| Modeling | **Corner Window** | the same window on both walls of a corner, each reaching the end, with the corner open | *Corner Window* |
| Modeling | **Cove and ceiling molding** | the cove by room (click inside) or free (the corners), at the ceiling height, in meters in the quantities | *Complex profiles and coves* |
| Modeling | **Bond Beams…** | the beams on top of the walls of the open story (the wall width minus the plaster, 30 cm high), the same as the Beam tool's | *Bond beams* |
| Modeling | **Grade Beams…** | grade beams on the Foundation story, under the walls or one by one, with the reinforcement | *Reinforcement and grade beams* |
| Modeling | **Pile Cap** | a cap on 1, 2, 3 or 4 piles on the axis of the column under the cursor, on the Foundation; boundary cap | *Pile caps, bored piles and each opening's lintel* |
| Modeling | **Lot (Site Boundary)**, **Convert Polyline to Lot**, **Review Pile Cap Boundaries** | the site boundary, by perimeter or rectangle, dashed on screen only; each side's type; the site area; the boundary cap by itself | *Pile caps, bored piles and each opening's lintel* (The Lot) |
| Modeling | **Bored Pile** | a bored pile on the column axis, with the top at the grade beam bottom | *Pile caps, bored piles and each opening's lintel* |
| Opening settings | **Lintel/Sill beam** | on and off; overlap or up to the column; width; conventional, lattice or reinforced joint | *Pile caps, bored piles and each opening's lintel* |
| 3D + Layers | **Wireframe** on the walls' layer | lintels, sill beams and the reinforced joint appear inside the wall and follow every change | *Pile caps, bored piles and each opening's lintel* |
| Column and beam Settings | **Reinforcement (for the quantities)** | longitudinal bars (CA-50), stirrups (CA-60), cover and spacing; concrete, 12 m bars and steel weight | *Reinforcement and grade beams* |
| Modeling | **Connect ▸ Trim Elements to Roof…**, **Remove Trim to Roof** | the wall goes up to the roof, from any story | *Roofs: which story it sits on* |
| File | **Libraries and Objects ▸ Library Manager** | tabs, folders, search, icons or list, 3D preview, duplicate, export, delete | *Libraries and Objects* |
| File | **Library Manager ▸ Redo plan and edges** | the imported model with the plan from the top view and only the real edges | *3D Warehouse models without weighing down the project* |
| Object settings | **Edges in 3D** | turns the object's lines in 3D on or off | *3D Warehouse models without weighing down the project* |
| File | **Library Manager ▸ Furniture** | parametric beds, sofas, armchair, chair, tables, bathroom and kitchen (Custom Settings) | *Parametric furniture* |
| Documentation | **Dimension** (D) | wall dimensions, by points or by a free line; **radius** and **diameter** | *Dimensions*, *Radius and diameter dimension* |
| Documentation | **Ctrl + click** on the selected dimension | adds a point to the chain (on a corner, end, jamb) or removes one (on the extension line) | *Dimensions* |
| Documentation | **Hatch** (H) | hatch inside an outline | *Hatch* |
| Documentation | **Text** (⇧T) | single or multi-line texts; left, center, right or justified; fixed block (Block width) or flexible | *Texts* |
| Modeling | **Zone** (Z) | the name and area of each room | *Zones* |
| Viewpoint | **Elevation** (⇧F) | a new viewpoint: the line, the side (the Eye cursor) and the horizontal range, infinite or limited; the hotspots move the line, the limit, the marker with its text, or only the text | *Elevations, as in Archicad* |
| Viewpoint | **Detail** (⇧W) | the region of a plan, section or elevation enlarged at its own scale, with a tab to dimension and document; follows the project | *Details* |
| Navigator | **＋** on Worksheets | an independent drawing canvas for the sketch (DXF, DWG, image); "Show as Trace & Reference" puts it under the plan | *Worksheets* |
| Documentation | **Finish legend** (zone panel) | floor, wall, ceiling, baseboard and threshold of the room: the symbols with the code in the stamp and the tables in the quantities | *Zone finish legend* |
| Documentation | **Label** (⇧N) | the element ID with an arrow | *Label and element ID* |
| Bottom bar | **Model View** (Documentation ▸ Model View) | the Model View Options: doors and windows entire, with or without the stamp, opening only or hidden, and the zone stamp, in combinations; each saved view with its own | *Model View Options* |
| Documentation | **Door handle and pull** (door Settings) | the door handle or pull (lever, knob, tubular, bar, flush, panic bar) and the finish, in 3D and in the views | *Doors and windows* |
| Documentation | **Level** (⇧Q) | level dimension: on the plan (round marker) and in section/elevation (triangle) | *Level dimension* |
| Documentation | **Image** (⇧G) | the image (JPG, PNG, WEBP...) on plan, section, elevation and sheet: crop, scale, rotate | *Images, image fills and 3D textures* |
| Project | **Image fills…** | the library of repeating images: fills and 3D textures, the TEXTURAS folder | *Images, image fills and 3D textures* |
| Finishes and image fills | **Image fills** tab: **New**, **From the computer…**, **Rename**, **Delete** | one window with both tabs; renames any fill, the program's too | *Images, image fills and 3D textures* |
| Viewpoint | **Perspective** (⇧K) | places the 3D camera on the plan | *3D view* |
| 3D panel | The perspective's **blue eye** / **also in the View Map** | saves the perspective in the View Map, with the View Settings (layers, override, 3D Style) | *The perspective in the View Map* |
| 3D | **Walk** (3D panel) | goes inside the house: double-click the floor, dragging looks around, W/S walks | *3D view* |
| Documentation | **Measure** (⇧M) | the distance between two points | *Measuring distance* |
| SKETCH | **Select** (Space), **Line** (L), **Rectangle** (R), **Circle** (C), **Push/Pull** (P), **Eraser** (E), **Move** (M), **Rotate** (Q), **Paint Bucket** (B), **Tape Measure** (T), **Chamfer** (J), **Fillet** (K), **Follow Me** (S), **Component** (G), **Group** (Ctrl+G), **Orbit** (O), **Hand** (H), **Frame** (F) | free modeling of furniture, in the SKETCH tab | *SKETCH* |

**On the drawing, top right:** **┄ Guide line** (places a guide), **👁** (shows and hides the guides) and
**✕** (deletes the guides of the view) — see *Guide lines*.

**The tabs, above the drawing:** **Floor plan**, **3D**, **SKETCH** and the **open view** (the section, elevation,
sheet...) — the others open from the **Navigator**. On the plan, the **Automatic view / Floor plan / Roof** list chooses how the story
with a roof is seen (see *Roofs*).

**The bottom bar:** on the left, the status (walls, openings, sections, the current osnap and the cursor
position); right after the cursor position, the screen tools — **Overrides** (see *Graphic Overrides*),
**Trace** (see *Trace & Reference*) and the **Scale**.

**The scale (on the bottom bar):** a single selector for the open view — on the **plan** it shows and changes
the **plan scale**; in a **section** or **elevation** (and their documentation), the **scale of sections and
elevations**. The label beside it says which. On the **sheet** and in **3D** it disappears: on the sheet each
view has its own scale (in the *Views on this sheet* table). "Paper" hatches and dimension texts and ticks come
out the same printed size at any scale.

**The right panel:** *Selected* (only with the Info Box hidden — while it shows, the selection is edited in the Info
Box and in **⚙ Settings…**), *Tool* (the options of the active tool) and *Project* —
with **Manual**, **Project Info…**, **Finishes…**, **Image fills…**, **Quantities…**, the story height and the scales. Each has
its own section in this manual.

### Templates: starting a project from your standard

The **template** is your starting point — like Archicad's *.tpl*: the stories, layers and combinations, dimension
styles, finishes, image fills, blocks, **Project Info**, scales, the sheets with the title block and the
worksheets, ready for each new project.

**Creating a template:**

1. Set up (or open) a project with everything the way you want to start.
2. **Save as** → in the window, under **Template**, give it a **name** (for example *Standard house*).
3. Check **Take the drawing along** only if the template should bring walls, slabs and sections (for example, a
   lot with the boundary wall already drawn). Unchecked, only the settings go.
4. **Save as template**: the file goes to the **Documents\ARKITETUS\TEMPLATES** folder (in the installed program). The open project
   stays the same.
5. Or **📁 Save the template in…**: the Windows save window opens and you choose the **folder** and the **file
   name** (a flash drive, the office network folder, OneDrive...). To start a project from it: **New** →
   **Choose a template file…**.

**Starting from a template:**

1. **New** → the window shows **Blank project** and the templates in the folder.
2. Click the template. The new project is born as a **copy** of it — the template does not change.
3. The project has no file yet: **Save** asks where to write it.

> [!TIP]
> **Choose a template file…** opens a template kept in any folder (an `.arkt` from a colleague, for
> example). **Open the TEMPLATES folder** shows the folder in Windows, to copy, rename or delete templates.

## Drawing with precision

Osnap, typed measurements, ortho, polar and guide lines: the cursor goes exactly where you want.

### Osnap (the points that attract the cursor)

The **Osnap ▾** menu, at the top, turns each type of point on and off:

| Point | What it attracts |
|---|---|
| **Endpoint** | ends and corners: of walls (the axis and the **face corners**: outer corner, inner corner, L and T junctions, free end, door jamb), lines, polylines, slabs, roofs, columns, beams (axis and corners), stairs, railings, grids, drawn zones, hatches, library objects piece by piece, images, the text point and the generated drawing in the section |
| **Midpoint** | the middle of each stretch |
| **Center** | the center of circle, ellipse, arc and curved wall |
| **Perpendicular** | the foot of the perpendicular from the previous point |
| **Nearest** | any point on a line or a face |
| **Intersection** | the crossing of two lines near the cursor: face with face, line with line, grid axes, beam face, slab edge, the view drawing on the sheet |

Near one of these points its mark appears, and the bottom strip shows its name (*snap endpoint*, for example).
The choice is kept on the computer. Osnap works in **every** command that asks for points — measure, dimension, draw, move,
copy, rotate, mirror, wall, stair, section, text — on the plan, in sections, elevations and sheets, whenever the point type is
on in the menu. The **wall face corners** attract in all of them (since 30 Nov 2026). Drawing a **Wall by its axis** (or
stretching its end), the **axis** end of another wall, when within reach, wins over the face corner: it is what joins the two
walls. The **2D drawing**, **slab**, **zone**, **hatch** and **dimension** also take the middle and any point of the face. In
**3D**, **Measure** and the edits take the end and the middle of the visible edges (walls, slabs, library objects, furniture).
In **Measure**, holding **Alt** turns osnap off for that click.

**What attracts** (since 12/09/2026): besides walls, slabs, roofs, columns, beams, pile caps and piles, stairs, railings, meshes, zones, hatches, images, texts, grids, the lot and the 2D drawing, also **the column and the wall from another story that appear cut on the plan** (a Ground floor column with its Base at −30 cm on the Foundation plan, a wall going up), **dimensions** (the dimension line and the extension lines; with the Dimension tool they keep the usual alignment), **labels** (the tip, the elbow and the arrow), **the level dimension** and **the SKETCH furniture** on the plan. With **Trace & Reference**, the reference story attracts too.

**On top of a point, that point wins:** inside the radius, an endpoint beats a midpoint and a center (the usual priority); but with the mouse **on top of** another point (the midpoint of a column side, the center) and the chosen endpoint much farther, the point under the mouse wins, as in AutoCAD. The end of a wall axis still beats the face corner, so walls join.

### Selecting what is underneath (Tab)

When one object is under another — the ceiling slab under the roof, a wall under a dimension —, the
click takes the one on top. To reach the one below, as in Archicad:

1. Rest the mouse over the place.
2. Press **Tab**. The next object under the cursor is **highlighted in pink**, and the top strip says
   what it is ("Ceiling slab (2 of 3)").
3. **Tab** again goes to the next one; **Shift+Tab** goes back.
4. **Click** to select the highlighted one (with Shift, it adds to the selection).

Moving the mouse or pressing Esc gives up. It also works while choosing objects in Move, Copy, Rotate
and Mirror.

**With the mouse over the blue measurement of a door or window**, Tab does something else: it opens
that number for you to **type the distance** to the wall, without having to hit the text with the
click. Only when there is no measurement or dimension under the cursor does it switch elements.

### Find & Select (Ctrl+F)

Archicad's **Find & Select** palette: selects elements by **criteria** (type, layer, story, thickness, height, name, ID, the
Marquee) instead of clicking them one by one. It stays open over the drawing while you work.

1. Open it with **Edit ▸ Find & Select…**, **Ctrl+F** or the magnifier button on the top bar (next to Redo).
2. In **Criteria Set Name**, pick a ready one: **All Elements**, **All 2D Elements** (lines, texts, dimensions, hatches, images,
   labels, grids, sections, elevations) or **All 3D Elements** (walls, doors and windows, slabs, roofs, columns, beams, stairs,
   railings, zones, meshes, objects).
3. Or build the list: the first row is always the **Element Type** (is / is not). In **Add…**, pick another criterion (Layer,
   Story, Element ID, Name, Thickness, Height and, when there is a Marquee on the plan, Marquee inside/outside). Each row has
   the operator (is, is not, contains, =, ≠, >, <) and the value, in the project unit.
4. Between the rows, **and** or **or**. **And** binds tighter, as in arithmetic: *Wall and Ground floor or Slab* takes the
   ground-floor walls and every slab. **Remove** deletes the chosen row (click it first; the first row stays).
5. **Copy Settings**: select an element in the drawing and click — the row values become its values (type, layer,
   thickness...). To find *every wall like this one*: Add ▸ Thickness, select the wall, Copy Settings.
6. Click **+** (Selection) to **add** what meets the criteria to the selection, or **−** to **remove** it. Below, **Selected**
   (how many are selected) and **Editable** (how many of them are in the open view, on a visible, unlocked layer).
7. **Save as…** keeps the list under a name, **in the project** (it goes with the file); **Rename…** and **✕** rename or delete
   the saved set. The three ready ones cannot be changed.

As in Archicad, the search looks only at the **open view** (the plan story, the sheet, the section): what is on a **hidden or
locked layer** is left out. After the selection, everything works as before: Move, Copy, Del, the Settings window, changing
the layer.

### Selecting everything at once (Ctrl+A)

Archicad's **selection filter**: **Ctrl+A** does not take everything blindly — it takes what makes
sense at the moment.

| Situation | What Ctrl+A takes |
|---|---|
| **An active tool** | everything of its type: with **Wall**, all walls; with **Opening**, all doors and windows; with **Slab**, **Roof**, **Zone**, **Dimension**, **Text**, **Hatch** or **Section**, likewise; with any **2D drawing** tool (Line, Polyline, Rectangle, Circle, Ellipse, Arc), all the 2D drawing |
| **Something already selected** | the **similar** ones: a selected wall pulls all walls; a circle pulls all the 2D drawing; wall + text pull both types |
| **No command and no selection** | everything selectable on the story |

What is on a **locked or hidden layer stays out** — that is how layers protect what you do not want to
touch. On the **sheet**, Ctrl+A takes the sheet's drawing (lines, texts, hatches and dimensions), not
the views.

After that, everything that applied to a selection still applies: **Move**, **Copy**, **Rotate**,
**Mirror**, **Del**, change the layer, change the hatch, the syringe.

### Selection window

With no command (or in Move, Copy, Rotate and Mirror, while choosing objects), click on empty space
and drag:

- **to the right** — **blue** window, solid outline: takes only what is **entirely inside**
- **to the left** — **green** window, dashed: takes **everything it touches**

With **Shift** the window adds to the selection. Clicking on empty space without dragging clears the
selection.

The window works the same **on the sheet**: that is how you take at once a title block imported from
DXF, which comes in exploded into hundreds of pieces.

### Cursor

Over the drawing area the cursor is the AutoCAD cross: one horizontal and one vertical line crossing
the screen, with the small square in the center.

- In the commands that **pick objects** — Fillet, Trim, Extend, and Move, Copy, Rotate and
  Mirror while you select — the cross disappears and **only the small square** remains: it is the sign
  that a command is waiting for you to click an object. When the command starts asking for points,
  the cross comes back.
- **Magnet on grips**: when getting close to a grip (the small blue squares of what is selected), the
  cursor **jumps to its center** and stays there until you move the mouse away. Clicking at that
  moment, you take the grip.

### Typing measurements

While drawing a wall or moving something, **start typing a number**: a box opens next to the cursor.
The **direction is the mouse's** (with ortho on, only right, left, up or down) and **Enter** confirms.
Esc closes the box without applying.

The box also has an **angle** field. Reach it with **Tab**, or type directly in the AutoCAD format:
`300<45` is 300 in the current unit at 45°. If you type only the angle, the direction is locked and
the length comes from the mouse. The angle is **absolute**: 0° points right and grows
counterclockwise (90° is up, 180° left). The **<** key opens the box already on the angle field.

### Ortho and polar

The program **always opens** with **ortho off** and **polar on** (what was left last time does not count).

With **ortho** on, only right, left, up and down. Off, **polar** comes in: when the mouse passes near
a multiple of the step chosen at the top (5°, 10°, 15°, 30°, 45° or 90°), the line sticks to that
angle and a dotted green ray appears with the value. With both on, ortho rules and the Polar button
goes dim.

### Guide lines

It is Archicad's *guide line*. From each wall end come three invisible alignments: the horizontal, the
vertical and the extension of the wall itself. When the cursor gets close to one of them the point
sticks there and a **dashed blue line** appears, coming out of a ring at the end that served as
reference. The bottom strip shows `snap alinhamento`.

The case that helps most: you went up on the left, crossed over the top and now come down on the
right. Ortho already locks the direction vertically; the horizontal guide comes from the end where the
wall started. What sticks is the **crossing of the two** — so the wall ends at the exact alignment
and, when turning left, the junction closes perfectly.

With no locked direction (ortho off, or on the first point of a wall), the point is projected on the
nearest guide; if two transverse guides are nearby, the **crossing of the two** wins — it is the way
to hit at first a corner that does not exist yet. The guides also work when stretching an end by
**grip**.

**Osnap stays in front**: near a real end, the endpoint rules. The **Guides** button at the top
(**G** key) turns all this off, and the choice is kept.

### Guide lines (the ones you place and that stay)

They are Archicad's *guide lines*: infinite straight lines, **orange and dashed**, which you place
wherever you want and which **attract the cursor** while drawing. Do not confuse them with the *Guides*
above (G key), which appear and disappear by themselves. They work on the **plan** and on the **sheets**.

**Creating:**

- Click **┄ Guide line** on the bar at the top right corner of the drawing. Hover the mouse over the
  **face** of a wall, its **axis**, the **side** of a line, rectangle, slab, roof or zone — the guide
  preview appears **aligned to it**, in its direction (horizontal, vertical or inclined) — and click.
  Away from everything, the guide comes out **horizontal** through the point (or through an osnap
  end/middle); with **Shift**, **vertical**.
- Or, as in Archicad, **drag from the orange tabs on the edges of the drawing**: the left one brings a
  vertical guide, the top one a horizontal one. Dropping near a face or side, it aligns to it; dropping
  outside the drawing, it gives up.
- On the **plan** and on the **worksheet**, the guide also locks onto the **origin axes** (the X and Y arrows of 0,0): near the X axis it
  is born horizontal exactly at y = 0; near the Y axis, vertical at x = 0 — clicking with the tool or dragging
  from the tab. The **0,0** point also attracts the cursor, like an end.
- **On the sheet**, the guide aligns to the **four paper edges**, the **frame** (when on), to the sheet drawings, the **view frames** and the **wall faces inside the views**
  — it is the way to align two plans side by side and to draw on the sheet edge.

**Using:** with any tool (wall, line, dimension, slab…), the cursor sticks to the guide, to the
**crossing of two guides** and to the crossing of a guide with a face or side (crossing mark on the
point).

**Moving and copying by the handle** (as in Archicad, and **without any command**):

1. **Hover the cursor over the guide.** A **round handle with the move cross** appears on it, and the
   mouse cursor becomes the drag cross. It is the sign that it is in hand.
2. **Press the handle and drag.** The guide follows the mouse, always in its direction, sticking to
   faces and corners through osnap. A line with the **distance** traveled comes out, and the old
   position stays marked in light orange. Release wherever you want.
3. For the **exact measurement**, press **Tab** in the middle of the drag: the box opens already with
   the traveled distance, selected — **Enter** confirms, or type another value and **Enter**.
4. To **copy** instead of moving, give **a tap on Ctrl** during the drag (the top strip starts saying
   *Copying* and the measurement turns green). After Ctrl, **Tab** types the distance of the copy: the
   original guide stays where it was and the parallel is born at the requested distance.
5. **Esc** in the middle of the drag returns the guide to where it was. Releasing still, without
   dragging, does nothing.

The handle only appears when no command is on and when the cursor is not over a **grip** or a **blue
measurement** — what is selected keeps the preference.

**Copying by a distance, without dragging:** rest the mouse over a guide and **start typing the
number**. The distance box opens by itself:

- **Enter** creates a **parallel** at that distance, **on the side the mouse is on** — move the mouse
  to the other side of the guide before typing and the parallel goes there;
- **Shift+Enter** **moves the guide itself** that distance, instead of copying;
- **Esc** gives up.

With the **┄ Guide line** tool on it is the same, with one difference: there the **click** on a guide
**deletes** it (it is the way to clean up), and dragging still moves.

That is how the axes of an alignment are marked: put the first guide on a face, type `300` and Enter,
and the parallel is born 30 cm away. The distance follows the **unit** at the top (cm, m or mm).

**Showing, hiding and deleting:**

- **👁** shows or hides the guides. Hidden, they **do not attract** the cursor. The choice is kept.
- With the **┄ Guide line** tool on, hover the mouse over a guide (it turns red) and **click to delete
  it**.
- **✕** deletes **all** the guides of the view. **Ctrl+Z** undoes any of these.

Each story has its own guides and each sheet its own; they are saved with the project and **do not
come out** in the print, the PDF or the SVG.

### Unit

The unit is chosen at the top (**cm**, **m** or **mm**) and applies to everything typed and everything
shown. Decimal comma works: `2,5` in meters becomes 2500 mm. Internally the program always keeps
millimeters.

### Project units (working and dimensions)

Like Archicad's *Working Units* and *Dimension Units*. On the **Project** panel, click **Units…**:

- **Working units** — for drawing and typing (the ruler, the cursor, the panel fields and the live measure):
  the **unit** (m, cm or mm — the same selector as on the top) and the **decimal places** (0 to 4; *automatic*
  is the old behavior: mm without decimals, cm with 1, m with 3, without trailing zeros). With a number chosen,
  values always come out with those decimals (285.350).
- **Dimension units** — the value written on the dimensions of the plan, sections and elevations, on screen, on
  the sheet, in the PDF and in the **DXF** (the AutoCAD dimension measures in the same unit, with the same
  decimals): the **unit** (m, cm or mm) and the **decimal places** (0 to 4). The default is **meter with 2
  decimals** (2.85).

**Step by step — dimensions in centimeters with one decimal:** Project → **Units…** → under *Dimension units*,
Unit **centimeter** and Decimal places **1**. The 2.8535 m dimension becomes **285.4**. **Back to the default**
undoes it; so does **Ctrl+Z**. The choice stays **in the project** (it goes with the file).

### Measuring distance

**⇧M** (or the **Measure** button, in Documentation) measures the distance between two points —
without leaving anything in the project.
1. Click the **first point** and the **second**. **Osnap** attracts to corners, middles and edges of
   walls, slabs, lines, the section drawing... With **Alt** pressed, the point is where the mouse is
   (no osnap). Ortho does not lock the ruler.
2. The ruler stays on screen, with the **distance**, the **ΔX** and the **ΔY** (in a view, the **ΔZ**,
   the height difference) and the **angle**. The notice below repeats the numbers.
3. The next click starts a new measurement. **Esc** erases the ruler.

It works on the plan, in the section, the elevation and the sheet. In the **3D view**, it is the
**Measure distance** button on the panel (see 3D view).

## Editing

Move, copy, rotate, mirror, stretch and trim — by the grips and with the Shift alignment.

### Move

- **Wall**: the walls touching it follow — the room grows or shrinks instead of the wall coming loose. To move **only** the
  wall, use the **Move (✥)** of its grip palette (below).
- **Door and window**: slide along the wall. Dragged with the mouse over another wall, they **change
  wall**. With a typed distance, they only slide.
- **Section**: the whole line moves.
- **Image**: moves whole, on the plan and on the sheet (the title block logo too); the **level mark**, the **free railing** and the **lot**, likewise.

### Align with Shift (as in Archicad)

To line something up with something else without measuring: hold **Shift** while moving, copying, pulling a
grip or drawing — it works for any element, 2D or 3D.

1. Start the movement as usual: **M** (or Copy, or take a **grip**), click the **base point** and move the
   mouse in the **direction** the object should go (to the right, for example).
2. **Hold Shift.** The direction locks — a **dashed orange line** appears through the origin — and the object
   only moves along that line (an *ortho* in the chosen direction; it snaps to the nearest polar angle, or to
   the wall direction on a grip).
3. Still holding Shift, **move the mouse to a point of another element** — the end of a wall, the corner of a
   slab, the midpoint of a line (the osnap marks it). The destination is the **projection of that point on the
   locked line**: a dotted line joins the point to the destination. The object ends up **aligned** with it.
4. **Click** (still with Shift) to confirm. Release Shift before that and the lock goes away.

Example: move a wall to the right until it lines up with the end of another wall further up — M, base point,
mouse to the right, Shift, mouse on the end of the other wall, click. The bottom bar shows *aligned (Shift)*
while the lock is on.
### Grips

![A selected wall: the blue grips on the drawing and its properties in the right panel.](manual/parede-selecionada.jpg?v=590f8240)

Select a wall and three small blue squares appear: the two **ends** and the **middle** — on its **reference line** (the axis, or the face it was drawn by; see *Wall by the face*). Hovering the
mouse over one of them it turns pink; taking it, it turns red.

- **End grip** — stretches the wall. Drag and release, or click, release and click the destination.
  Osnap, ortho and polar work from the end that stays still.
  - Near the **direction in which the wall was drawn**, the end sticks to it (the ray "wall
    direction" appears). This applies **even with ortho on**, so as not to bend an inclined wall.
  - Holding **Ctrl**, the end stays locked in that direction, wherever the mouse is.
  - **Typing** a number gives the **new length** of the wall. With **+50** or **-50**, it adds to or
    subtracts from the current length, keeping the direction.
- **Middle grip** — moves the whole wall (and the others that are selected).

The wall sharing the dragged end goes along and the corner stays closed — which may tilt that other wall. Doors and
windows keep the same distance from the end that does not move.

**On the palette of the wall's middle grip:** **Offset edge** takes the connected walls along (the corner stays closed); **Move (✥)**
takes only the wall (and whatever is selected), and the connected ones stay where they were. That is why the old checkbox *When
moving or stretching a wall, take along the walls connected to it* left the panel (11/11): the choice is on the palette.

### Move and copy by any grip — as in Archicad

Every selected element (wall, slab, roof, beam, stair, section, dimension, text, line, circle...) can be
**moved** — and **copied** — by its grip, without changing tools.

**Step by step:**
1. Select the element (or several) and click one of its **grips**: the **small palette** opens beside it.
2. Click the **Move** button (the four arrows). On grips that had no palette before (the wall end, the line
   corner, the circle centre, the text, the dimension...), the first button, **Edit**, is the usual action
   (stretch the end, move the corner...) and comes selected.
3. Move the cursor: the whole element (the whole selection) goes along, with osnap, ortho and guides.
4. To **copy**, **tap Ctrl once**: a **+** appears beside the cursor. Another Ctrl tap (or **Esc**) turns the
   copy off and goes back to moving.
5. Click the spot: it moves (or leaves the copy there, with the original in place). A second **Esc** gives up;
   **Ctrl+Z** undoes.

On the **stair**, the Move button it already had does the same (and the copy takes its guardrails).

### Deleting a corner (slab, roof, mesh, zone, hatch, lot, polyline)

As in Archicad, there is no delete-corner button: **drag the corner onto the neighbouring corner**.

1. Select the slab (or the roof, mesh, drawn zone, hatch, lot, polyline).
2. Take the **corner hotspot** that will go (click it, or hold and drag).
3. Bring it to the **next corner** (the one before or after it on the outline): osnap holds it there, even
   with Orthogonal or Polar on, and the preview already shows the outline without the corner.
4. Click (or release): the dragged corner **disappears**, and its two edges become one.

The remaining edge keeps its settings (on the roof: the eave and the gable). An outline with **3 corners**
does not lose a corner (it would have no area), and an open polyline keeps at least 2 points. Dropped
anywhere else, the corner just moves, as before. **Ctrl+Z** brings the corner back.

**The smallest outline** (17 Dec 2026): slabs, fills, zones, roofs and the other outlines accept down to **0.01 m²** (10 × 10 cm) when dragging
the corners or closing the drawing; below that the message *The outline would have no area.* appears (the limit used to be 0.1 m²).

### The edge palette (create vertex, curve) — as in Archicad

On the **slab** and the **roof**, the small palette also opens on the **corner** grip, with the **hole**
button (see Slabs and Roofs).

Take the **grip in the middle of a side** — of a line, a polyline, a wall, a slab, a roof or a zone —
and a **small palette with three buttons** appears beside it:

| Button | What it does |
|---|---|
| **↑ Move the edge** | the usual: the whole side moves, taking both corners (on the wall, it moves the wall) |
| **∧ Insert vertex** | the edge becomes **two**: the new vertex goes where you click. The line becomes a polyline; the **wall becomes two walls**, joined at the point |
| **⌒ Curve the edge** | the edge becomes an **arc** passing through both ends and the point you click |

The mode starts in **Move** — whoever does not open the palette keeps drawing as before — and the
**last chosen is kept** for next time, as in Archicad. The preview shows the V or the arc while you
move the mouse; **Esc** gives up.

**On the wall, inserting a vertex splits the wall in two.** The new wall inherits thickness, height,
hatch, priority and finishes, and each **door or window** stays on the piece where its **center** fell
(those that no longer fit are removed, with a notice). If the wall was **curved** and you drop the
vertex **on the arc**, both pieces stay curved; moving the vertex off the arc, both come out straight.

**Curving also works on the slab and the zone.** A slab with a curved edge comes out curved on the plan,
the section and the elevation, and the panel **area** already counts the belly of the arc. On the
**roof** the button is off: the eave, the gable and the fall of each slope are measured side by side,
on the straight polygon.

**Hatch and zone follow the arc.** Applying a hatch or a zone inside a rectangle (or a polyline, or a
slab) with a **curved edge**, the fill and the area go **up to the arc** — they do not stop at the chord.

### Copy, rotate and mirror

They apply to **anything**: wall, door, window, section line and 2D object, together in the same
selection. There are two ways to choose what will be transformed:

- **Select first** and call the command: it goes straight to the points.
- **Call the command with nothing selected** (this also applies to **Move**): click the objects, one by
  one — each click **adds** to the selection, **Shift**+click removes, and the window also adds. When
  you are done, click the **right button** (or press **Enter**). Right button with nothing selected
  ends the command; **Esc** gives up.

Then:

- **Copy** (V) — click the **base point** and the **destination**. The command **stays active**: each
  new click leaves one more copy, as in AutoCAD. The distance can be typed. **Esc** ends.
- **Rotate** (R) — as in Archicad, in **three points**: the **rotation center** (1), the **reference
  arm** (2) and **where the arm goes** (3). The **protractor** appears at the center; the reference arm is
  solid, the new one dashed, and the **angle** shows beside the cursor.

  **Step by step — rotate 30°:**
  1. Select what will rotate (or press **R**, click the objects and **Enter**).
  2. Click the **center** (1) — a corner of the object, for example (osnap catches it).
  3. Click the **second point** (2) — the opposite corner, the end of a line, any point: it is the arm.
  4. Type **30** and **Enter** — the rotation is from the arm (positive = counterclockwise). Or click the destination (3).

  **Step by step — align a side with a line (or with a slab edge, a wall face):**
  1. Bring a corner of the object to the end of the line (Move).
  2. **Rotate**: click that corner (1), then the **other corner of the same side** (2).
  3. Click **any point of the line** (3) — its end or its middle, osnap catches it: the side is aligned.

  **Esc** goes back one step (from the destination to the arm). With **ortho** on, the destination moves in
  steps of 90°; turn it off (**O**) to align with a sloped line.
- **Mirror** (L) — click the **two points of the axis**. The axis appears dashed across the screen,
  and ortho and the guide lines help to make it exactly vertical or horizontal. By default the
  original **stays in place** and the mirrored image is born; the box *When mirroring, keep the
  original in place* turns this off.

Copying a **wall takes its doors and windows along**, in the same position. Mirroring **flips the
opening side** of the doors and the side the section looks to — otherwise the mirrored door would open
to the wrong side. An opening selected **without** its wall looks for a new wall under the
destination; if it finds none, the program warns.

### Copying from the plan to the section (Ctrl+C and Ctrl+V)

The **2D drawing**, the **text** and the **hatch** are the same on any screen of the program, so they
can travel between them: from the plan to a section, from one section to another, from the plan to the
sheet.

1. Select what you want to take (on the plan, in the section or on the sheet) and press **Ctrl+C**.
   The strip confirms how many drawings were copied and from where.
2. Open the other view — the tab of the section, the elevation or the sheet.
3. **Ctrl+V**. The drawing comes in **already selected**: use **Move (M)** to take it to the exact place.

The copy stays kept while the program is open, and can be pasted **as many times** as you want, in as
many views as you want. When crossing between the model (plan and sections) and the **sheet**, the
drawing is **flipped automatically**, because the sheet measures from top to bottom and the model from
bottom to top — so it arrives on the sheet the same way it was on the plan. The strip warns when this
happens.

**Wall, opening and dimension do not travel**: they belong to the building model (they have height,
story, a host wall) and make no sense loose inside a section. For these, use the normal **Move** and
**Copy**, inside the same view, or *take to another story*.

### Fillet, Trim and Extend

They work as in AutoCAD, on the **axis** of the walls, and **also apply to 2D lines and polylines** —
in Trim and Extend, what cuts (or what bounds) is anything of the drawing: another line, a circle, an
arc or the axis of a wall.

- **Fillet** closes an open corner or cleans a crossing. On each wall the stretch you clicked stays;
  the other end goes up to the meeting of the axes. Both start sharing the same end and the corner
  comes out as a finished L. Parallel walls are refused. With a **radius**, the corner becomes a
  **curve** (see *Fillet with radius: round and chamfer*, just below).
  - **Two beams** (2 Dec 2026): **F**, click one beam and then the other (or select both first and press **F**: the corner is made at once, without the radius window): the axes
    go to the crossing, the clicked stretch of each stays and the **corner is filled** (each beam advances half the other's
    width, as when both are drawn to the same corner). On beams the corner is always sharp. Over a wall, the click takes the
    wall; the beam wins when the first click was already on a beam, when it is selected or outside the wall.
  - **In 3D**, the hotspot of the selected beam sits at the height marked in **Held by the cursor** (top, middle or bottom).
- **Extend** extends the end nearest to the click, in the wall's own direction, up to the first wall
  in front, forming a T — **or up to the first 2D drawing line** in the way (the lot boundary, an
  axis, the facade alignment): the wall stops exactly on it. If the other wall has the **same hatch**,
  the end goes up to its axis and the two merge; if it has a **different hatch** (a fence reaching the
  masonry), the end **stops at the face** of the other. **A wall wider than the rest of the other one** (since 04/12/2026: its end would pass the other wall's end, like a 70 cm wall next to a corner) **stops at the face**, even with the same hatch: at the axis it would go into the neighbor's corner. A wall ending on another's face is not extended to the axis in this case either, in plan and in 3D. If the end already touches a wall, the
  extension passes it and goes to the next one. The preview appears dashed in green.
- **Trim** removes the clicked stretch up to the nearest crossing on each side. If the stretch is in
  the **middle**, the wall (or the line) becomes two. On a **closed outline** the cut opens the
  outline: it becomes a path going around the other side. Hovering the mouse, the stretch that will
  go appears dashed in red before the click.

Openings that would end up outside the wall are removed, and the program says how many.

**Trim with the guide line (cutting the wall as in Archicad)**: the **guide lines** also cut walls.
1. Put a guide line where the wall should end (**Guide line** button, or dragging from the edge tab).
2. **T** (Trim) and click the stretch of the wall that should **go**: it goes up to the guide (or up to
   the other wall crossing it, whichever is closer).
3. **Shift+click** removes nothing: it **splits** the wall in two exactly at the guide (or wall)
   nearest to the click — each piece keeps the openings that are in it.

### Split (⇧D): dividing a wall, a slab or a 2D line in two pieces

**What it is for.** A wall, a slab or a drawing line that has to become **two**, without losing anything. For example:
- a slab that will have two floor finishes;
- the cantilevered part of a slab that will have another thickness;
- a wall that changes height or hatch in the middle;
- a wall of which only one side will be deleted.

It is Archicad's *Split* command.

**Where it is.** The **Split** (*Dividir*) button, in the **Editing** group (on the left column), or the
**⇧D** key (Shift + D). It works on the **plan** and also on the **sheet** and the **master layout** (there, on the
sheet's 2D lines: see *Split, Offset and Stretch on the sheet*).

**A 2D line can be split too** (line, polyline and rectangle): click it, then the line that crosses it. It becomes
two pieces at the crossing (a closed polyline and a rectangle become two open polylines). Arcs and the curved
stretch of a polyline cannot be split yet.

**What cuts.** A **line crossing the element**:
- a **guide line** — the dashed orange one, from the *┄ Guide line* button (see *Guide lines*); or
- a **2D line** — line, polyline or a side of a rectangle (arc and circle do not work).

The line counts as its **whole straight line**: it only has to be in the right place and direction; it need
not cross the slab from edge to edge.

**Step by step — splitting a slab in two:**
1. Draw the line where the slab will split: **⇧L**, two clicks (with osnap, for example on the middles of
   two edges) and **Esc**. Or put a guide line there.
2. Press **⇧D**. The top strip says: *Split: click the wall or slab to be split*.
3. Click **inside the slab** (for a wall, on its body). It turns blue, and the strip now says: *click the
   guide line or the 2D line crossing the element*.
4. Take the mouse to the line: it appears **dashed in orange**, across the screen — that is where the
   element will split.
5. **Click the line.** The notice confirms: *Split in two by the line.* Now there are two slabs.
6. The command stays on, ready for the next one; **Esc** leaves.

To check, press **Esc** and click each side: each piece is selected by itself, with its own panel.

**Several at once.** Select first (Shift+click, or the selection window) all the walls and slabs the same line
crosses and press **⇧D**. The command skips step 3, the strip says *the N elements*, and one click on the line
splits all of them.

**What happens to each thing:**

| Element | After splitting |
|---|---|
| Wall | becomes two, exactly where the line crosses its **axis**; both stay joined at the point. Thickness, height, hatch, layer, finishes and priority are the same on both |
| Doors and windows | stay on the piece they are on |
| Wall holes | each goes to the piece it is on |
| Slab | becomes two pieces (or more, if the line crosses an L or U slab more than once), with the same thickness, position, hatch, finishes and surface hatch |
| Live edges and slab edges | stay on the sides that already had them; the new side (the cut one) is born dashed — click its dot to make it live |
| Slab holes and cuts | each goes to the piece it touches |
| Dimensions and zones | those tied to walls remake themselves |

**Undo.** One **Ctrl+Z** undoes the whole split (all elements at once).

**When it does not work — and what to do:**
- *"This line does not cross the chosen element."* — the straight line does not cross that wall or slab. On
  a wall, the line has to **cross its axis**, not run beside it.
- *"Click a guide line or a 2D line crossing the element."* — the click did not take any line: bring the
  mouse closer until the line turns orange and click.
- The guide line is not taken? It has to be **visible** (the 👁 button on).
- **Curved walls** and **roofs** cannot be split yet.

**Split × Trim.** **Trim** (T) **deletes** the clicked stretch up to what cuts it; **Split** deletes nothing.
To split a **wall** at the crossing with another wall or with a guide line, **Shift+click in Trim** (above)
also works. Split does that and more: with a **2D line** too, and on the **slab** too.

### Stretch: stretching by window (and raising a whole facade)

**⇧S** key (or the **Stretch** button, in Editing). It is AutoCAD's *stretch*: a **window** says which
**ends** move. What is outside the window does not move — and that is why the wall **stretches**
instead of moving whole.

1. On the panel, choose the **window reach**: *thin* (only this story) or *thick* (**all stories**,
   below and above). The thick window appears on screen with a **doubled stroke**, so you see the reach.
2. Click the **two corners of the window**, around the ends that should move. The top strip says how
   many elements it took.
3. Click the **base point** — usually the corner you are pushing.
4. Click **where** it goes, or **type the distance** (ortho and osnap apply here). While you move the
   mouse, the drawing already appears stretched.

**Esc** goes back one step at a time (from the destination to the base point, from the base point to
the window); **Ctrl+Z** undoes everything at once, including on the upper stories.

**What stretches:**

| Element | How |
|---|---|
| **Wall** | each end inside the window moves; with both inside, it moves whole. **Doors and windows stay in place** (their measurement is remeasured by itself); if the wall becomes too short, the opening goes and the program warns |
| **Connected walls** | the corner joining them is a single point: both go along. The neighbor that has **one** end inside **tilts** — which is what AutoCAD does |
| **2D drawing** | vertex by vertex on the line, the polyline and the rectangle; **circle, ellipse, arc and block** move whole when the **center** is inside |
| **Slab, roof and drawn zone** | the vertices inside (the roof is remade from the new perimeter) |
| **Section line, text and zone stamp** | the point, when it is inside |
| **Dimensions** | the ones tied to walls and openings remake themselves; the loose point moves if it is inside |
| **Image** | moves whole when it is **entirely inside** the window (the title block logo, on the sheet and on the master layout) |
| **Hatch** | the drawn one: vertex by vertex (outline and holes), like the slab; entirely inside, it moves whole with its pattern. The room hatch and the one tied to an outline follow what was stretched |
| **Slab and roof holes, level mark, free railing and lot** | the vertices (or the point) inside |
| **View on the sheet** | moves whole when its frame is **entirely inside** the window |

**What the thick window is for:** you drew a three-story building and need to pull the rear facade
40 cm back. Put the thick window around that wall, push 40 cm — and the three stories go together, in
a single command. **It does not matter which story you are on**: the thick window reaches the ones
below and above, because the vertical line is the same wall. With the thin window, only the story you
are on moves.

### Offset: the parallel at a distance

**⇧O** key (or the **Offset** button, in Editing). It is AutoCAD's *offset* and Archicad's
*offset*: it creates a **parallel** at an exact distance.

1. On the right panel, type the **Distance** (it is kept for next time).
2. **Click the element** that will get the parallel — a wall or any 2D drawing.
3. **Click the side** it goes to. It need not be close: what matters is the side. While you move the
   mouse, the parallel appears in **dashed green**, with the measurement beside it.

The command stays active for the next element; **Esc** releases what was chosen and another **Esc**
leaves. To **change the distance without leaving the command**, just **type the number** and press Enter.

**What comes out of each thing:**

| Element | The parallel |
|---|---|
| **Wall** | another wall, with the **same thickness, height and hatch** — without the doors and windows, which belong to the original |
| **Line and polyline** | the same path offset; the corners meet at the extension of the sides, as in AutoCAD |
| **Rectangle and closed polyline** | **all sides together**: inward it shrinks, outward it grows |
| **Circle and arc** | the same center, with a larger radius (outside) or smaller (inside); the arc keeps the angles |
| **Ellipse** | both semi-axes grow or shrink |
| **Stretch with a rounded corner** | comes out **concentric**: the arc keeps the center and changes the radius |

The box **Keep the original in place (copy)** comes checked, as in AutoCAD. Unchecked, the command
**moves** the element instead of copying.

If the distance is so large that the parallel would close on itself — a 3.00 m rectangle shrunk
3.00 m, for example —, the program **warns and does nothing**, instead of leaving a crooked drawing.
**Ctrl+Z** undoes any parallel.

### Split, Offset and Stretch on the sheet (and on the master layout)

On a sheet and on a master layout, **Split**, **Offset** and **Stretch** work on the **sheet's drawing lines** (the frame,
the title block, the lines you drew on it). Before, choosing one of them took you back to the Floor plan. A sheet has no
stories: Stretch moves only the sheet drawing (the thick window does not apply here), and no wall or slab of the project
is touched.

**Step by step — lengthening a title block line on the master layout:**

1. In the Navigator, **Layout Book** tab, **double-click** the master layout.
2. Choose **Edit ▸ Stretch** (or **⇧S**).
3. Click the **two corners of the window** around the **end** of the line that will move (the other end stays outside).
4. Click the **base point** (the end) and **where** it goes, or type the distance. The line stretches; the ends
   outside the window stay.

**Splitting a sheet line:** **Edit ▸ Split** (⇧D), click the line, then the line that crosses it.
**Parallel to a sheet line:** **Edit ▸ Offset** (⇧O), type the distance (in paper millimeters, since the sheet is the
paper), click the line and the side it goes to. **Ctrl+Z** undoes each one.

### Fillet with radius: round and chamfer

Like Archicad's **Fillet/Chamfer**, it applies to **walls** and to **2D lines**.

**By the tool (F)**

1. Press **F** (or the *Fillet* button). On the right panel choose **Round (curve)** or **Chamfer
   (straight)** and type the **radius** (or the chamfer **distance**), for example `300` for 3 m.
   **Radius 0** closes the sharp corner, as always.
2. Click the **first** wall and then the **second**, each one **on the stretch that should stay**. With
   the mouse over the second, the preview already shows the result.

**By the selection (as in Archicad)**

1. Select the **two walls** of the corner (click and **Shift**+click).
2. Press **F**: the **Fillet / Chamfer** window opens. Choose *Round* or *Chamfer*, type the radius and
   **OK** (or Enter). **Esc** or *Cancel* close without changing anything. On each wall the longest
   stretch from the corner stays.

**What happens to the walls**: both are trimmed at the tangent points and between them a **new wall**
is born with the properties of the first (thickness, height, hatch, layer) — **curved** in the round,
straight in the chamfer. The radius is measured on the wall **axis**: with 15 cm of thickness and a
radius of 3 m, the inner face gets 2.925 m and the outer 3.075 m. The room stays closed, so the zone,
the room hatch and the slab by outline follow the curve. If the radius does not fit (the curve would
go past the end of one of the walls), the notice says the **largest radius that fits** there. Doors
and windows on the trimmed stretch go, with a notice.

**2D lines**

- **Two lines** meeting: the ends go to the tangent point and an **arc** comes in (or a line, in the
  chamfer) — like AutoCAD's FILLET. It also applies to the end of an open polyline.
- **Corner of a polyline or rectangle**: click the **two sides of the corner**. The rectangle stays
  **one closed object**, now with the curved corner in it (hatch and zone by outline keep working).
- **All corners at once**: check *Polyline and rectangle: all corners in one click* and click once on
  the polyline. By the selection: select the polyline and press **F** — the window rounds all the
  corners. A corner where the radius does not fit stays as it was, and the notice counts how many.
- The **middle grip** of a curved stretch changes the curvature; mirroring keeps the curves on the
  right side.

### The eyedropper and the syringe replace the Brush

The Brush is gone. The eyedropper and the syringe do its job: see *Pick Up and Inject Parameters*.

## Walls and openings

Straight and curved walls, junctions, height and base; doors and windows.

### Composite walls (layers, like Archicad's Composites)

A **composite** wall is made of **layers** (skins) — for example *plaster 3 cm + brick 9 cm + plaster 3 cm*. On the
**plan** and in the **section**, each layer comes out with its **hatch** and the **line** between them; the wall
thickness is the **sum** of the layers. A **basic** wall (the usual one) has a single hatch.

The program comes with four composites: **Masonry 15** (plaster, brick 9 cm, plaster), **Masonry 20** (plaster, block
14 cm, plaster), **Concrete 15** (plaster, concrete 10 cm, plaster) and **Drywall 10** (gypsum, 75 mm stud, gypsum).

**Step by step — drawing composite walls:**
1. Choose the **Wall** tool (P).
2. In the panel (or the **Info Box**), under **Structure of new walls**, choose the composite. The **thickness** is
   locked to the sum of the layers.
3. Draw the walls as usual. The **reference line** (axis, outer face, inner face) works as always, and the **first
   layer** goes on the **outer face**.
4. To go back to simple walls, choose **Basic (one hatch)**.

**Step by step — changing an existing wall:**
1. Select the wall (or several).
2. In the panel, under **Structure**, choose the composite (or **Basic**). The thickness changes to the sum of the
   layers, keeping the wall's reference line.
3. **⇄ Flip the layers** moves the first layer to the other face.

**The Composites window** (**Options ▸ Composites…**, or the **Composites…** button in the wall panel):
1. On the left, **Project composites**: the **All / Walls / Slabs / Roofs** buttons filter the list. Each item shows
   the **strip** with the layer colors, the **name** in bold, the description below and the line *3 layers · 15 cm ·
   Walls*. Click an item to edit it; **＋ New** (already in the filter's use), **Duplicate** and **Delete** are below.
2. On the right, panel **1 Composite**: the **name**, **Use in** (Walls, Slabs, Roofs — which Structure list it
   appears in) and **where it is used** in the project (e.g. *4 walls, 1 slab*).
3. Panel **2 Layers**: the **composite's section** drawn with each layer's **real hatch**, in proportion (side by side
   for walls, *outer face* on the left; stacked for slabs and roofs, the *top* one at the top), the **total
   thickness** and the **table**: number, layer name, **thickness**, **hatch** (with its sample) and **color**.
   **↑ ↓** reorder, **✕** removes the layer, **＋ Layer** adds one. *How it works* explains the rules.
4. **OK** saves — and **all walls** with that composite, on every story, change together (the thickness too).
   **Cancel** (or **Esc**) discards the changes. Deleting a composite turns its walls back into basic walls.

Composites are saved in the project file. The **syringe** (Ctrl + Alt + click) passes the composite from one wall to another together
with the thickness. Layers with the same hatch merge where two walls meet; different hatches stay separated by the
line.

### Composite wall junctions (as in Archicad)

When a composite wall meets another (the **T** — an interior wall reaching an exterior one), the program resolves the
junction **layer by layer**, by each layer's **priority** — the same idea as Archicad's building material *intersection
priority*:
- the **core** (brick, block, concrete) of the arriving wall **passes through the plaster** of the other and **touches
  its core**; brick with brick becomes one piece, **with no line** at the junction;
- the **plaster** (finish) of the arriving wall **stops at the plaster** of the other and joins it;
- in **drywall**, the stud layer passes through the plaster and stops at the brick; the gypsum stops at the plaster;
- with **equal priorities** and different materials, the wall that **ends inside** the other one loses.

**Each layer's priority** is in the **Composites** window, in the **Priority** column: *Automatic* (the thickest layer
is the core — masonry, or structural concrete if its hatch is concrete; the others are finishes) or one of the levels:
**Structural concrete (800)**, **Masonry (400)**, **Timber and tile (300)**, **Finish (100)**. The higher, the more the
layer "passes" at the junction.

Junctions between two **basic** walls stay as always. It applies on screen, on the sheet, in the PDF and in the DXF.

### Composite slabs and roofs

**Slabs** and **roofs** can also be **composite**, like walls: a slab with *flooring + screed + concrete + plaster*, a
roof with *tiles + timber framing* or a *sandwich panel*. In the **section**, each layer shows its own **hatch** and the
**line** between them, **parallel to the top face** (on a sloped roof plane the layers follow the slope). The **first**
layer is the **top** one. The thickness is the **sum** of the layers.

Ready-made: **Slab 12** (flooring, screed, 8 cm concrete, plaster), **Slab 15** (screed, 12 cm concrete, plaster),
**Roof — ceramic tile and timber** and **Roof — 50 mm sandwich panel**.

**Step by step — an existing slab (or roof):**
1. Select the slab (or the roof).
2. In the **Info Box** or in **⚙ Settings…**, under **Structure**, choose the composite. The **thickness** is locked to
   the sum of the layers; **Basic (one hatch)** goes back to the usual.
3. Open a **section** that cuts it: the layers appear, the first one on top.

**Step by step — new slabs and roofs:** choose the **Slab** (J) or **Roof** (K) tool and, in the tool settings (Info
Box or double-click its icon), choose the **Structure**. Everything you draw comes out composite.

**The Composites window** is the same as for walls. Each composite has **Use in**: **Walls**, **Slabs** and/or
**Roofs** — each element's Structure list shows only the composites for that use. On **OK**, the slabs and roofs on
**all stories** with that composite change together.

### Curved wall

The curved wall is born from the **round** and is **a single wall**: one click selects the whole curve.

- **Panel**: *Radius on the axis* (type another radius; the ends stay where they are) and the
  **Straighten** button, which removes the curve. The length shown is the arc's.
- **Middle grip**: it is on the belly of the arc. Click it and click another point — the arc starts
  going from one end to the other **passing there**. To move the whole wall, use **Move (M)**. The end
  grips stretch, as on the straight wall, and take the connected walls along.
- **Osnap**: end, **middle of the arc**, perpendicular and nearest follow the curve; drawing on top
  (2D, slab, zone), the middle of the curved **faces** also attracts. And the **center of the arc** —
  the point the radius comes from, **outside the wall** — enters osnap as *Center*: it is from there
  that you start a **radial** wall or line, pointing to the middle of the curve, and it is where the
  axis line of a curved terrace rests. As this point is far from the drawing, **hover the mouse over the
  curve**: an **orange cross at the center** and the dashed radius up to it appear, showing where it
  is. Then just take the cursor there — the center attracts from farther than the other points — and
  click.
- **Section and elevation**: the curved wall comes out cut and seen without vertical lines scratching
  the surface — only the real outline appears.
- **Openings**: doors and windows go into the curved wall as into the straight one (see *Openings*).
- Trim and Extend do **not** touch a curved wall: adjust the ends by the grips.

### Wall junctions

The finish is automatic in any situation:

- **corner** (two walls by the end) — miter
- **T at any angle** — the wall goes into the other and the outline follows its face
- **crossing** (one crosses the other) — the outline becomes the cross, with no line inside
- **node with three or more walls** — the same treatment as the crossing

Internally, the walls **overlap** at the junction, and the drawn outline is their **union**. This also
applies to sections: a plane passing through a crossing shows a single cut block.

**Between different materials** the rule changes, as in Archicad. Two walls with the **same hatch** are
the same material and merge, with no line. With **different hatches** — the gray fence touching the
hatched wall, for example — the arriving wall **stops at the face** of the other, the hatches do not
mix and **the line between them** stays, on the plan and in the section. It applies both to the wall
drawn up to the face and to the one drawn up to the axis. For now, the rule applies to the T junction;
on the L corner and the crossing of different materials, only the line stays.

### Wall by the face — reference line

With the **Wall** tool, the right panel has the **reference line**: the line you click can be the wall
**axis** (as always), the **outer face** or the **inner face**.

- **Outer face**: click the outside corners of the house, **clockwise**, and the wall grows **inward**
  — the outer faces fall exactly where you clicked.
- **Inner face**: the clicked line is the inner face; clockwise, the wall grows outward.
- Drawing counterclockwise, press **I** (or **⇄ Flip side**) to change the side.

While drawing, a blue strip shows on which side the wall will be. The corners close by themselves,
including the last one, when clicking back on the first point. In face mode, osnap takes the corners
and the faces of existing walls. Once finished, the wall is still stored by the axis — changing its
thickness on the panel moves both faces.

**The thickness grows to the far side.** When changing the **Thickness** on the panel, the wall drawn by the
**face** keeps the reference face (the grips' one) still and grows to the **opposite side**; the one drawn by
the **axis** grows to **both sides**. Walls connected by the end follow, and the corner stays closed.

**The grips stay on the reference line — as in Archicad.** The wall remembers how it was drawn:
- drawn by the **outer face** (or **inner**), the three grips — both ends and the middle — stay **on the
  face you clicked**. Stretching by an end takes **that face** exactly to the clicked point (with osnap, to
  the corner or face of another wall), and the other axis end stays still: the junction with the
  neighboring wall stays closed;
- drawn by the **axis**, the grips stay in the middle of the thickness, as always.

**Changing the reference later:** select the wall (or several) and, on the panel, **Reference line**:
*Axis*, *Outer face* or *Inner face*. The wall **does not move** — only the grips change line. The outer face
is the one looking out of the house (by the wall outline, or by the face it was drawn with). **Ctrl+Z**
undoes. On a curved wall the grips always stay on the axis. **⇄ Flip side** (key **I**) still works while
drawing.

### Wall height and base

Select the wall: the right panel brings, besides the thickness,

- **Top of the wall** (as in Archicad):
  - **Home + 1** — the normal: the wall goes from the floor to the ceiling of its story;
  - **Home + 2**, **+ 3**... — it rises through the stories above (the stair, the double height, the water tank wall). Next to each option
    is the name of the story where it ends;
  - **Not linked (own height)** — you type how tall it is.
  - Linked to a story, it **follows** when story heights change.
  - **Top offset** (linked only): raises (positive) or lowers (negative) the top relative to the linked story.
  - The rising wall appears **cut in the plan of the upper stories** it crosses (1.20 m above their floor), joined with the walls there, with the
    door and window the cut plane catches. To edit it, select it on its own story. 3D, section, elevation and quantities use the full height.
    Where, down below, it made a corner with a wall that does not rise, on the upper plan its end goes to the **outer face** of that wall
    (as in 3D, where it ends square above the other one).
  - Step by step: select the wall, **Settings…**, **Wall** section, **Top of the wall** ▸ **Home + 2**, **OK**. Go to the upper story in the Navigator: it is there.
- **Home Story** (2 Dec 2026, Archicad's *Linked Stories*) — right below the Top of the wall, the field tells **which story the wall belongs to**,
  numbered as in the Navigator (**0. Ground Floor**, **1. ...**). It also shows in the **Infobox**, next to the Top, when you click the element in
  the plan or in 3D. The same goes for the **slab** (floor or ceiling), the **roof**, the **column** and the **beam**.
  - **Changing the Home Story moves the element** to the other story, as in Archicad: its heights are measured from the floor, so it goes up or
    down with it (door and window go with the wall; the Top stays *Home + N* from the new floor).
  - In the **plan**, the element leaves the open story (a message says where it went). In **3D**, it stays selected and the working story becomes
    its own. **Ctrl+Z** undoes it.
  - Step by step: click the slab (in the plan or in 3D); in the Infobox, **Home Story** ▸ **1. Upper Floor**. It moves up to that story.
  - On a narrow screen, the Infobox **compacts** itself (shorter labels and lists; the full name shows when the mouse rests on it) so all fields
    stay in it, the Layer included.
- **Corner of walls with different heights** (1 Dec 2026, as in Archicad) — at an L corner, the plan shows the miter; in 3D, section and
  elevation, above the top of the lower wall the taller one ends **square** (its end covers the corner). It is automatic: just give the
  two walls different heights. The program reads the joint from the drawing, as Archicad does:
  - **Fillet (both ends at the same point, miter in plan):** above the lower wall, the taller one ends **square**, covering the corner.
  - **The taller wall taken to the face of the lower one** (with **Extend** or the hotspot, the lower one passing): the taller **stops at
    the face**. In plan the joint stays filled; in 3D, above the lower wall, the taller does not enter it. The same at a T and with the
    taller's end on the lower's axis.
  - **The taller's end at the lower's outer face:** above the lower wall, the taller passes over it up to its end.
  - **The lower wall trimmed to the roof** (Trim Elements to Roof, with its top on the roof plane): the same applies. The taller wall at the
    corner (with a flat top, like the parapet with the flashing) ends **square** above the roof, up to the outer face of the trimmed one, with
    no miter showing; below the trimmed wall's top, the corner stays its own. If the trimmed wall is taller than the other at the corner, nothing changes.
  - **A low wall arriving at the corner of two taller walls:** their corner stays whole; the low wall just butts.
  - **The lower wall butting into the taller:** the taller is already whole, nothing changes. Nor at crossings or where three or more walls meet.
  - **In plan, every L corner comes out as the fillet**, however the ends were brought together (one at the inner face and the other at the
    outer, both on the axis, both at the outer face): the miter and, on composite walls, each layer an L, with the outer finish wrapping the
    corner. 3D follows the drawing, as above. At a real T (the other wall passes beyond the corner), the arriving wall's core meets the passing
    wall's core and the plaster stops at the core. No layer lies on top of another.
  - **Two basic walls of different materials** (the black-hatched wall and the white parapet): the corner belongs to one of them, as in Archicad.
    The one with the higher **priority** keeps it; on a tie, the **taller** one, which runs square to the outer face of the other, and the other just butts against it.
    With the same height and the same priority, the miter.
- **Brick or block** (25 Nov 2026) — so the **quantities** count the wall's bricks. Step by step:
  1. Select the wall (or several) and open **Settings…**; in the **Wall** section, choose the **Brick or block** in the list: solid brick
     5 × 10 × 20; ceramic 6-hole 9 × 14 × 19 and 9 × 14 × 24; 8-hole 9 × 19 × 19, 9 × 19 × 24 and 9 × 19 × 29; ceramic block 14 × 19 × 29
     and 14 × 19 × 39; concrete block 9, 14 and 19 × 19 × 39 cm (width × height × length). **Don't calculate** is the default.
  2. **Laying**: **Standing** (the brick width in the wall thickness, the usual) or **Lying** (the height in the thickness: a thicker
     wall). **Laying mortar**: **1.5 cm** (default) or **2 cm**.
  3. Below, the units per m² and the thickness the laid brick gives (and the wall's, if different). Click **OK**.
  4. In **Quantities…**, the **Bricks and blocks** table: the masonry area, units per m² and total units (without waste).
  - The math: units per m² = 1 ÷ ((length + joint) × (height + joint)); the 9 × 14 × 19 standing with 1.5 cm gives 31.47 per m².
  - The area is the masonry **without openings, columns, beams, slabs, lintels and sill beams**. Since 25 Nov 2026 the concrete lintel and
    sill beam also leave the **masonry volume** and go into the "Structure discounted" column.
  - The Eyedropper (Alt + click) carries the brick from one wall to another. Sand, cement and lime for the mortar come later, with the mixes.
- **Flashing on top (wall, parapet)** (13 Nov 2026) — the metal sheet on top of the wall: 1 cm high and **1 cm drip edge on each
  side** of the face (on a 15 cm wall the sheet is 17 cm; opened, with the two flaps, 19 cm; at corners the flashings of the two walls meet on the miter line, with no overlap or gap; at an end where the other wall is lower, the flashing ends square, where the wall ends up there). Step by step:
  1. Select the wall or the parapet (more than one is fine) and open **Settings…**.
  2. In the **Wall** section, check **Flashing on top (wall, parapet)** and click **OK**.
  3. The flashing shows in **3D**, in the **section** (with the sheet hatch, the same as the gutter) and in the **elevation**, along
     the whole length, also on curved walls. On a parapet it sits on its top, above the roof. A **door**, **gate** or **window** that reaches
     the top of the wall, or goes above it (the 2.40 m gate in a 1.80 m wall), **interrupts the flashing**: there is no masonry over it, and the
     sheet stops at the edge of the opening, in 3D and in the quantities.
  4. In the **quantities** it goes in meters, by sheet width: *Flashing on top of wall and parapet (17.0 cm sheet, 19.0 cm developed)*.
  - A wall under a roof pitch (the gable) gets no flashing: its top is not flat. Uncheck the box to remove it.
- **Finish at the ends** (17 Dec 2026) — on a **composite** wall with a free end (no other wall touching it), the outer plaster wraps around
  and closes the end, as on site. Step by step:
  1. Select the wall (or several) and open **Settings…**; in the **Wall** section, under **Finish at the ends**, choose **At the start**,
     **At the end** or **At both ends** (start and end follow the direction the wall was drawn). Click **OK**.
  2. In the plan, the inner layers (the brick) stop before the end and the outer layer closes it, with its own thickness.
  - An end touching another wall gets no finish (there is nothing to plaster there). On a basic wall, the end gets 2 cm of plaster.
  - In the **quantities**, the area of the ends goes into **Scratch coat and plaster** (*Wall ends*), with the plaster volume.
- **Baseboard** (12 Dec 2026) — the baseboard strip on the wall face, from the floor up to its height. Step by step:
  1. Select the wall (or several) and open **Settings…**; in the **Wall** section, check **Baseboard**.
  2. **Baseboard type**: Polystyrene (white), White MDF, Solid wood, Ceramic (from the floor), Porcelain tile or Granite or marble. Each
     type brings the market dimensions (polystyrene 10 × 1.3 cm; granite 7 × 2 cm); change the **Height** and **Thickness** if needed
     (changing the type brings back its dimensions).
  3. **Embedded in the plaster**: flush with the wall; unchecked, it projects, with the thickness outward.
  4. **Baseboard side**: Both sides, Left side face or Right side face (the same sides as the Surface Override).
  5. **Baseboard material**: a finish, one of the program's or an image hatch (empty: the type's color). Click **OK**.
  - It **stops by itself** at doors, gates and openings that reach the floor (a window, with a sill above the baseboard, does not cut it).
    At corners, the baseboards of two walls meet on the miter line.
  - It shows in **3D**, in the **section** and in the **elevation**. In the **quantities**, in meters, by type, height and material; the
    count is the wall length minus the openings that reach the floor, on each side.
- **Base elevation** — how much the base rises or drops relative to the story floor. **Negative** drops
  (the grade beam starting below the floor, as in your section); **positive** raises (low wall, balcony
  parapet, wall born on a mezzanine slab).

The panel shows the result in absolute levels — *base at level -0.40 m, top at +2.80 m* — to check
before generating the section. With **own** height, it is measured **from the base**: base 0.90 and
height 1.10 give a low wall from 0.90 to 2.00.

Doors and windows are still measured **from the story floor**: lowering the base does not move the
window, it only makes the masonry under it go down further.

### Openings

**On the curved wall** everything works the same: the position is measured **along the arc** and the
opening makes the gap in the curve — in the section the sill and lintel appear cut. The door leaf and
the window lines are drawn straight, between the jambs. Move (M) takes the opening **along the curve**.
The difference: the blue measurements to the wall do not appear — type the distance in the *To the
left* / *To the right* fields.

When inserting a **swing door** (70, 80 or 90), the first click sets the door on the wall and the
second confirms **which side it opens to**: move the mouse before clicking and the preview follows.
The side of the wall the mouse is on defines where the leaf swings, and the half of the opening defines
where the hinge is — the four combinations come from the same movement. **Esc** cancels the insertion.
Windows and sliding doors go in with a single click.

**Where the cursor holds the opening** — on the Opening tool panel: by the **center** (as always), by
the **left corner** or by the **right corner**. Left and right are those of the wall as it appears on
screen (on a vertical wall, bottom and top), whatever the direction it was drawn in. Before the click,
the opening already appears placed under the cursor; with osnap, you can put its corner exactly on a
wall corner.

Select a door or window and change the **type** on the properties panel — the center stays where it
was and the measurements become those of the new type. Swing doors also have **flip side** and **flip
hinge**. Each type has its own symbol on the plan: leaf and arc (swing), two overlapping leaves
(sliding), one leaf sliding outside the opening (**1-leaf sliding door, 90**), single glass (fixed).

On the **elevation** and in the **section** they also appear drawn, with jamb, leaves and glass — and
can be selected and edited right there. See *Doors and windows on the elevation and in the section*.

**1-leaf sliding door**: the leaf slides **outside the wall**, against one of the faces. As with the
swing door, the first click sets the door and the second confirms: the **side of the wall** the mouse
is on is the face the leaf slides on, and the **half of the opening** it is on is where it opens to. On
the plan appear the closed leaf, the dashed open leaf and an arrow of the direction. Afterwards, on the
panel, **Change the face** and **Flip the direction**.

**Measurement to the nearest wall**: with a door or window selected two blue measurements appear, from
the nearest wall on each side to the jamb — the face of the wall arriving there, or the end of the
wall; other doors and windows on the way do not count. The measurements have the same size at any
zoom. To adjust, **click the number** and type the new distance (Enter); if the number is too small to
hit, rest the mouse over it and press **Tab** — same result. Or type in the *To the left* and *To the
right* fields of the panel. If the opening does not fit, it rests against the end of the wall and a
notice explains.

**Tag**: check *Show the tag* on the opening panel and two lines aligned with the wall appear, outside
the leaf — the **name** on top and **width x height** below (`J1` / `1,50 x 1,20`), as in Archicad. The
automatic name is P1, P2... for doors and J1, J2... for windows; type another one in *Name on the tag*.
The text has the height of the Standard dimension style and comes out on paper like the dimensions.
Clicking the tag selects the opening. For new openings to come in already with a tag, check the same
option on the Opening tool panel.

**The size and color of the tag text** (since 04/12/2026, like the opening Marker in Archicad):

1. Select the opening (or several: Shift + click, or Find & Select) and open the **Settings** (Ctrl+T).
2. In the **Tag** section, with *Show the tag* checked: **Text size (mm on paper)** (empty = the dimension one) and **Text color**.
3. **As the opening** goes back to the opening color. **OK**. It applies on screen, sheet, PDF, SVG and DXF; selected, the opening stays blue.

For the next ones to come out the same, pick one up with the eyedropper (Alt + click).

**Door handle and pull** (12/09/2026): select the door (or several), open the **Settings** (Ctrl+T) and, in the **Door handle and pull** section, choose the **Type** (lever handle, knob, 60 cm tubular pull, 30 cm bar pull, recessed flush pull, panic bar inside, or none) and the **Finish** (chrome, brushed stainless steel, matte black, gold). The piece goes on the side opposite the hinge (on a sliding door, at the end you pull), 1.00 m above the floor, on both sides of the leaf, and appears in **3D**, in **elevations** and in **sections**. It works for the Editor doors and for the older ones (swing and sliding).

**Wooden door on the plan**: the swing door (the wooden ones 60, 70, 80, 90 and the double one) shows
the two **jambs** in the opening and the **open leaf with its thickness**, against the hinge jamb, with
the dashed arc up to the opposite jamb. On the door panel:
- **Jamb**: the jamb width (the same as on the elevation).
- **Leaf thickness** (default 3.5 cm).
- **On the plan: jambs and leaf thickness**: uncheck to go back to the simple symbol (one line).

**Tilting garage gate** (Doors > *Tilting gate 3,00 x 2,40*): on the plan, the line of the closed gate
and the **dashed projection** of the leaf open inward (half the height); on the elevation, the sheet
slats with the V pointing up; in 3D, the sheet. *Flip the side it tilts to* changes the side.

**Negative sill (doors and gates):** doors and gates accept a **negative sill** — type, for example, **-0,30**
in *Sill*: the opening goes 30 cm below the story floor, down to the ground of a lowered wall or a ramp.
Windows still take a sill from zero up.

**Open span** (Doors > *Open passage span* and Windows > *Open window span*): the opening in the wall
**with no frame, leaf or glass**. On the elevation and in the section only the hole appears; in 3D, the
empty opening.

**Passing the properties from one window to another (and from one door to another)**: with the window
selected, **Pass to other windows ⟶** turns on the **syringe** already with its properties. Click the
other windows: each one receives the type, the measurements, the leaves, the material, the jamb, the
trim, the finishes and the tag — and stays in its place. A door passes only to doors, a window only to
windows. **Esc** ends.

**The tag** of the selected opening has two **grips**: the **middle** one moves the text (it stays tied
to the opening and moves with it) and the **end** one rotates it. On the panel: **Tag angle (°)** and
**Tag back in place**.

### Material priority (who passes through whom)

At the junction of two cut elements — the concrete slab with the masonry, for example — **the one with
the higher priority passes whole and cuts the other**, as in Archicad. That is why the slab strip
crosses the section without a gap, and it is the wall that stops at its face.

The values that come ready:

| Element | Material | Priority |
| --- | --- | --- |
| Slab | Structural concrete | 800 |
| Wall | Masonry | 400 |
| Roof | Wood and tile | 300 |

To change it on an element: select it, and on the right panel use **Priority at the intersection**. It
also serves the opposite case — a concrete wall that should pass through the slab just needs 800 for
it and 400 for the slab.

It applies both to the floor slab (offset 0, which stays inside the walls below) and to the offset
ceiling slab (which would be inside the walls of the story above): in both cases the slab rules the
junction.

### Doors and windows on the elevation and in the section

Doors and windows come out drawn:

- **On the elevation**: the **jamb** around the opening, each **leaf** with its **frame** and the
  **glass** (or the panel, on the wooden door) inside. On a **swing** opening, a **dashed V** with the
  tip at the **hinge** — it is how the sheet says where it opens. On the **awning** window, the V points
  up, because it is hinged at the top. An opening on the rear facade does not appear on the front one:
  what is in front hides what is behind.
- **In the section**: the opening crossed by the plane appears as the **leaf seen edge-on** — the glass
  line seen in profile, from sill to lintel.

**To change the drawing**, select the opening (on the plan, the elevation or the section) and use
*Leaves and frames*, on the panel:

| Field | What it does |
|---|---|
| **Leaves** | from 1 to 6. The sliding window is born with 2, the balcony door with 4. It applies **on the plan too**: four sliding leaves come out as four strokes, and the double door opens from both jambs, with a half-width arc each |
| **Jamb** | the thickness of the frame around the opening (default 5 cm) |
| **Leaf frame** | the thickness of the sash of each leaf, around the glass (default 4 cm) |

**The glass is not transparent.** On the elevation and in the section, the opening **covers** what is
behind — otherwise you could see the whole house through the window and the drawing came out
cluttered. If you want to see through one of them (a balcony door showing the back of the lot, for
example), check **Transparent glass** on the panel of *that* opening. It is per opening, not per section
as in Archicad: you can leave one transparent and the others not.

**The library** has doors of 60, 70, 80 and 90, a 1.60 double door, glass sliding door, 1-leaf sliding
door, 4-leaf balcony door, tilting garage gate, open spans, fixed bathroom window, awning 0.80 x 0.60,
2- and 4-leaf sliding windows and a 2.00 x 1.20 fixed window.

**The frame material and the leaf material** are chosen in the **Door/Window Editor** (since 13 Nov 2026, for doors, windows
and gates):
1. Select the opening and open **Settings…**.
2. Click the **Door/Window Editor** tab and the **Frame and Sash** page.
3. In **Frame Material**, choose one of the **Woods** (Wood, Ipe, Cumaru, Jatoba, Angelim, Itauba, Cedar, Freijo, Tauari, Imbuia,
   Mahogany, Peroba rosa, Oak, Walnut, Pine, Eucalyptus and wood painted white or black) or aluminum, iron or PVC (a frame is never glass): **only the frame** changes color in the
   Editor's view and perspective. Each wood has **its own grain** (its own rings, pores and streaks: Angelim with wide contrasting bands, Freijo with fine straight lines...), and in 3D the grain **runs along each piece**: up the stiles and the door leaf, across the rails (since 17 Nov 2026).
4. For the leaf, click the **Sash Type** page and a leaf in the Editor drawing. In **Material**, choose wood, aluminum, iron, PVC
   or **Glass** (a glass leaf, like a tempered glass door). The sash around the leaf follows its material; on a glass leaf it keeps
   the opening's material. On a part with Glass infill, the Material is that of the sash around the glass.
5. **OK**: the opening (or every one of the type, unless you check *Only this one*) gets those materials in 3D, section,
   elevation and quantities (a glass leaf counts as glass).

The opening Settings no longer have **Material / Frame** (it only changed the mullion, and had Glass on the list) nor
**Finishes** (porcelain tile, paint, hatch in sections and views): finish and hatch belong to walls, slabs, beams, columns and
roofs. Only an opening the Editor does not draw keeps the **Material** there.

## Stories and structure

Stories, slabs, columns, beams, stairs, ramps, guardrails and roofs.

### Stories

A **new project** already comes with two stories, **Ground Floor** and **Roof Plan**, each with a 3.15 m floor height, and, below them, the **Foundation** (from −0.30 m up to the Ground Floor), where the grade beams go. To change them, use the **Stories** button. An opened file or a template brings its own stories.

The project can have **several stories** — ground floor, upper floors, basements — up to 20. You always
draw on **one story at a time**, the one shown on the top list (next to the unit).

**Changing story:** choose on the top list, or use **PageUp** (up) and **PageDown** (down). The
selection is cleared and the command in progress is canceled.

**Creating a story** — step by step, for a two-story house:

1. Open the **Story Settings** window (as in Archicad): in the Navigator, **right-click** **Stories** ▸ **Story
   Settings…** — or the **Stories** button at the top. The list has the highest on top (as in the building): **No.**
   (0 is the ground floor), **Name**, **Elevation** (the level), **Height to next**, **Section** and **Items**.
2. Click the **number** of the reference story (e.g. the ground floor) and **Insert Above**. The new story goes **right
   above** it, with the same height, and the ones above **move up** by that height (with everything on them); you
   **already start drawing on it**. **Insert Below** puts the new story right below the chosen one (it and the ones
   above move up; below the lowest, nothing moves).
3. **OK** (or the **✕**) closes the window keeping the changes. **Cancel** undoes **everything** changed in it.
4. The ground floor appears **in gray** underneath, only as reference: you cannot select it or change it
   from here. The ends and corners of the walls below **attract osnap** — use them to draw the upper
   walls exactly on top of the lower ones.
5. Draw the walls of the story normally. They do not "join" with those of the ground floor, even
   passing in the same place.

To **reuse ground floor walls**, instead of redrawing: on the ground floor, select the walls (and
whatever else you want: lines, dimensions, texts), and on the right panel, in **Other story**, choose
the destination and click **Copy** (leaves them here and puts a copy there, in the same place) or
**Take** (removes them from here and puts them there). Doors and windows go along with the wall.

**In the Story Settings window:**

- **Name** — click and type (for example "Upper", "Technical roof").
- **Elevation** (the floor level) and **Height to next** (floor to floor) — both in the **project unit** (cm, if the project is in cm), and both typed on
  **any story**, as in Archicad's Story Settings dialog:
  - changing the **height** raises or lowers **all the stories above** (the whole building grows or shrinks);
  - changing the **level** moves **only that story**: the height of the one below and its own change, and the others stay where they are.
    On the lowest one, only its height changes.
  - Example: Roof Plan at 315 and a Living Room plan 1.20 m above. Type **435** in the Living Room level (or **120** in the Roof Plan height):
    the Living Room goes to +4.35.
  - The level always stays between the story below and the one above; the minimum height is 1 cm.
- **Delete Story** deletes the chosen story (click its number) **and everything on it** (asks for confirmation;
  it can be undone with Ctrl+Z); the upper ones come down. To go to a story, use the Navigator (double-click) or the list at the top.
- **Insert Below** on the lowest one creates a basement.
- *Show the story below in gray* — uncheck to draw without the reference. The story below's **doors and
  windows** appear in gray along with the walls.

**Slabs** and **roofs** are drawn with their own tools (see below), each on its story. **Sections and
elevations** show the whole building, with all stories stacked. The section line, marked on any story,
applies to all.

The height of each story is changed **only here**, in the **Story Settings** window (*Height to next* column) — the field
that was on the Project panel was removed (08/10).

### Show on stories (the element on other plans)

Like Archicad's *Show on Stories*. Each **wall**, **slab**, **roof**, **column** and **beam** chooses on which
**plans** it appears besides its own story's, and **how** it appears on the others. It is what puts the ground
floor fences and sidewalks on the **roof plan**, in light gray, or shows the upper story slab dashed.

What comes from another story **attracts osnap** (the corners, the midpoint and the side — and the perpendicular)
and the **guide line** snaps to its sides, as if it were here: you can align a ground floor wall with the edge of
the projected upper story slab.

**Step by step — the ground floor fences on the roof plan:**
1. On the **ground floor**, select the fences and sidewalks (click and **Shift**+click, or the selection
   window).
2. On the panel, in **Show on stories**, choose **Appears on the plan: On its own and the one above**.
3. In **On the other stories**, choose how they appear there: **Light gray** (only the edges in light gray,
   no hatch or fill), **Dashed** or **Outline only (full line)**.
4. Go to the **roof plan** (or open the sheet): they are there, in the chosen style.

The **Appears on the plan** choices:

| Option | On which plans it appears |
|---|---|
| Only on its own story (the default) | only on its own story's plan |
| On its own and the one above | also on the plan of the story just above |
| On its own and the one below | also on the plan of the story just below |
| On its own, above and below | on both neighbors |
| On its own and all above | on all plans above it (the roof plan of a two-story house, for example) |
| On all stories | on all plans |

Details:
- On the other stories the element **only appears**: it is not selected, not edited and does not attract
  osnap there. To change it, go to its story.
- It applies on **screen**, on the **sheet** and in the **PDF/SVG/DXF** — and the plan frame on the sheet grows
  to fit what came from another story.
- The wall's **door, gate and window** go along, in the same style (the boundary wall's gate shows on the roof
  plan, in gray like the wall).
- The **layer** still rules: on a hidden layer, it appears nowhere.
- With several elements selected, the choice goes to all. **Ctrl+Z** undoes.
- This is different from *Show the story below in gray* (**Stories** window), which puts the **whole** story
  below in gray, **on screen only**, as a drawing reference.

### Trace & Reference (another story tinted underneath)

Like Archicad's *Trace & Reference*: **another story** appears **underneath** the one you are drawing,
**tinted in a color** (orange at first), so you can draw one story on top of another — the roof plan over the
ground floor, the upper floor over the ground floor, the basement under it.

**Step by step — drawing the roof over the ground floor:**
1. Go to the **roof plan** (list at the top, or **PageUp**).
2. Click **Trace** on the **bottom bar**. The *Trace & Reference* window opens.
3. Check **Show the reference**. The story below (the ground floor) appears whole — walls, doors, windows,
   zones, hatches, dimensions — **in orange**, beneath the roof drawing.
4. In **Reference**, choose **which** story is the reference (any one, above or below).
5. In **Reference color**, click a little square (orange, blue, green, magenta, gray) or pick **any color**
   in the last one, the color picker.
6. **Reference intensity** — drag: stronger or fainter (10% to 100%).
7. **Active story intensity** — drag to **fade the story you are on a little** and see the reference better
   (20% to 100%; back to 100% for normal).
8. Draw: **everything in the reference attracts the osnap** — the ends, middles and faces of the walls, the
   stair, the beam, the column, the slab, the roof, the hatch and the 2D drawing (line, polyline, rectangle,
   circle, ellipse, arc, block). New elements land exactly on the reference ones.
9. **⇄ Swap reference and active** — goes to the reference story, and the current one becomes the reference
   (to check from both sides).

The control is **only on the Trace button of the footer** (the Stories window no longer has a Reference button).

Details:
- The reference **only shows**: it cannot be selected or edited. To change it, go to its story.
- It applies **only on the plan, on screen**: it does not go to the sheet, PDF, SVG or DXF.
- While tracing is on, it replaces the *story below in gray*.
- The choice (on, story, color and intensities) is saved on the computer.
- To turn it off: uncheck **Show the reference** (the **Trace** button on the bottom bar stays lit while it is
  on).


### Worksheets (the sketch as a reference)

![Trace & Reference: the Foundation appears in orange under the ground floor plan. The worksheet appears the same way.](manual/folha-referencia.jpg?v=d160edc3)

The **worksheet** is an **independent** drawing canvas, like Archicad's: it is not a story nor a view of the
model. It holds the **sketch** — the survey plan in DWG/DXF, the scanned image, the 2D drawing — and it can
appear **under the plan**, as a reference to draw over.

1. In the Navigator (Project Map), click the **＋** next to **Worksheets** (or the **＋ Worksheet** button below). The worksheet opens (its tab name is in italics). Change the **name** in the
   panel (for example *REF PLAN DWG*).
2. **Insert DXF / DWG…** puts the AutoCAD/ZWCAD drawing on the worksheet (lines, texts, hatches, blocks). **Insert image…** uses the Image tool. You can also draw, dimension and
   write on it.
3. **Show as Trace & Reference**: back to the plan, with the worksheet drawing **underneath**, in the reference
   color (orange). The ends and lines of the sketch **attract the osnap** — draw the walls over it.
4. Changed the worksheet drawing? The reference changes along. To turn it off: the **Trace** button on the
   bottom bar (the window also picks another worksheet or a story as the reference, the color and the
   intensity).

> [!NOTE]
> The worksheet is in world mm, like the plan: what you draw on it matches the project. It can go on the sheet
> like any view. **Delete the worksheet** (in the panel) removes it and what is on it.

### Slabs

**Reference Plane Location (as in Archicad).** The plane that sets the slab's height: the **Offset** is measured
from it. On a basic slab, **Top** (the default, as always) or **Bottom**; on a composite with a core (the concrete
or masonry layers between the finishes), also **Core Top** and **Core Bottom**.

1. Select the slab and open the **Settings** (or use the Infobox): **Reference Plane Location**.
2. Pick the plane. As in Archicad, the offset stays and **the slab is repositioned**: with Bottom, the slab's bottom
   goes to the offset (a ceiling slab on Bottom has its bottom at the ceiling). The field becomes **Reference plane
   offset**, and the panel shows the top elevation and the plane's.
3. In the **3D view**, the selected slab shows its reference plane as a **thick blue line**, in the shape of its top.
4. For new slabs, the **Slab** tool has the **Reference Plane** field.

**Joint between elements on the same plane (as in Archicad).** In elevations and 3D, the line between two elements
whose faces lie on the **same plane** disappears: the wall rising to the top of the slab, the slab edge and the
parapet above, all flush on the outside, form a single face (since 30 Nov 2026 also when the faces overlap, like the
slab against the wall). Real corners and edges with nothing on the other side remain.

**The edge (the face of the thickness), as in Archicad's "Edge settings".** Each side of the slab has
the finish of its side face:

- **Automatic** (the default): where the slab rests on the outer wall, in 3D it is **set back into the
  wall** (up to the axis), as on site — the facade passes smooth outside, without the strip or the
  thickness lines. Where the slab goes beyond the wall (balcony, slab eave), the edge appears with the
  wall paint.
- **Side by side, on the panel:** select the slab; in **Edges**, each side appears with its bearing and
  length (*Side 1 — south, 815 cm*) and its finish list. The side you are choosing is **highlighted in
  orange** on the plan.
- **On the plan:** select the slab and click the **small blue square** in the middle of the side (not
  the hollow dot a little outside — that one turns the live edge on and off). On the small palette that
  appears, the last button is the **finish** one. In the window, choose the finish from the list (or
  *Exposed concrete*) and **Apply to**: *Clicked edge* or *All edges of the slab*. OK.
- **All at once:** on the slab panel, **Finish of all edges**.
- Choosing a finish for a side (including *Exposed concrete*), that edge **appears** in 3D, with it.

The edge appears in the 3D view (and in Render with AI). Each edge can have a different finish.

1. Go to the slab's story (top list) and press **J** (or the **Slab** button, in Construction).
2. On the right panel, choose the **thickness**, the **position** and the **section hatch**:
   - **Floor** — the top of the slab is at the story floor level (the floor slab);
   - **Ceiling** — the top is at the story ceiling (the roof slab, under the roof);
   - **Slab hatch in the section** — the fill the cut slab shows in sections (reinforced concrete, for
     example), with color, background, scale and angle, like the wall hatch.
3. Click the slab corners. The wall corners attract the cursor. To close, click the **first corner**,
   or use the **right button**, **Enter** or the **C** key. **Esc** deletes the last corner.

**Typing the measurements, as with the wall:** with the first corner already clicked, **move the mouse
in the direction of the side** and **type the measurement** — the box opens by itself, **Enter** puts
the corner exactly at that distance. **Tab** switches to the angle field, and `400<30` also works. That
is how you draw a 3.00 × 2.50 balcony slab with no wall at all to rest on.

**The last side closes aligned:** the corners you already clicked start **projecting alignment** (the
dashed guides of the **G** key). Getting close to the vertical or horizontal of the first corner, the
cursor sticks to it and the dashed line appears — so the outline closes right, with nothing over or
missing. It also applies to the **Zone by polygon**, the **roof perimeter** and the **point-by-point
Hatch**.

Besides, whenever the current point is **aligned with an already clicked corner**, a **blue dashed line
comes from that corner to the point**, with a small dot at the origin — it is the confirmation that the
outline will close in the right place. It appears **even when the side measurement was typed**, which
is precisely when the cursor is not on the alignment.

**Slab by rectangle, with the X and Y measurements:** on the tool panel, **How to draw: Rectangle — two
corners or X and Y**.
1. Click the **first corner** (wall corners and faces attract the cursor).
2. Click the **opposite corner** — or **start typing** the measurement: the box opens with **X** and **Y**;
   **Tab** goes from one to the other, **Enter** confirms. The side the slab grows to comes from the mouse
   (move it to the right side before typing).
3. The slab is born with the thickness, position and hatch of the panel.

To go back to drawing by the corners, **How to draw: Polygon — click the corners**.

**Shortcuts so you do not trace by hand:**

- **Space bar** (Archicad's magic wand): take the cursor **inside** a room closed by walls — or a
  rectangle, circle, ellipse or closed polyline — and press **space**. The slab comes out ready with
  that outline. It is the quick way to make the ground floor slabs, room by room.
- **Slab in the clicked room** (on the panel): arms the next click. Click inside the room and the slab
  is born there — the same as the space bar, for those who prefer the mouse.

The space bar only becomes a wand in the **Zone**, **Slab** and **Roof** tools, and only before the
first corner. After you start tracing — and in any other tool — it stays the **screen drag**. An
outline with holes comes in only by the outside: the slab is not hollowed.

Afterwards, select the slab (click inside it) to change thickness, position, **section hatch** and an
**offset** of the top (to lower the slab of a bathroom, for example, type −5). The corners and the
middle of each side have grips. On the plan, the floor slab appears with short dashes and the ceiling
slab with long dashes.

**Live edges (the visible edge of the floor):** the slab of a terrace, a balcony or a laundry area has
sides that **really appear** in the drawing — the edge of the floor, where it ends — and sides hidden
behind the wall. With the slab selected, a **small dot appears right beside the middle of each side**,
a little outside the slab:

- **click the dot** and that side becomes **live**: it comes out as a **full line**, a bit thicker, as
  in architectural drawing; click again and it goes back to dashed;
- the dot is **filled blue** on live sides and **white** on dashed ones;
- it is **outside** the side on purpose: in the **middle** of the side lives the **grip that stretches
  that side** (the small blue square). Before, both were on the same point and the dot stole the click;
- on the slab panel, the buttons **All live** and **All dashed** solve the whole slab at once.

What is live also comes out full in the sheet section, the PDF and the SVG. And the slab outline —
live or dashed — is used by the **Zone** and the **Hatch** to close a room that has no wall on all
sides.

**Surface hatch (on the plan)**: with the slab selected, **Show the surface hatch** draws the floor
seen from above inside it — the tile layout, the garden grass —, on the plan and on the sheet,
underneath the walls (like Archicad's "cover fill"). Choose the pattern in the editor or in **Copy the
hatch from** a library finish (Ceramic 30 x 30, Porcelain tile 60 x 60, Grass, Earth...). The **scale**
on the **model** gives the piece size (3 = 30 cm).

**Holes in the slab** (shaft, stair, double-height void) — like Archicad's *Subtract from polygon*:
1. Draw the hole outline with the 2D tools: **circle**, **rectangle**, **ellipse** or **closed polyline**.
2. Select the slab and choose **cut hole**: through the **Cut a hole with a 2D outline…** button on the
   panel, or by clicking a slab **grip** (a corner or the middle of a side) — the **small palette** opens
   with the hole button.
3. Take the cursor **inside** the outline and **click** (or press **Space**).

The hole comes out in the shape of the drawing. **Inner hole × edge cut**: the outline that is **entirely
inside** the slab is a hole — on the plan it gets the **thin X** of "void". The one that **goes past the
edge** (or touches it) is not a hole: it is a **cut** — the slab edge goes around the notch, **without X**,
and the part of the drawing outside the slab appears only as a thin dashed line, with the slab selected
(as in Archicad). In 3D and in the section the slab comes out cut, with no hole wall outside it. The hole appears on the plan (the outline with a thin X), in the section, the elevation
and the 3D, and is **deducted** from the slab area and volume in the quantities. The 2D drawing can be
deleted: the hole stays. **Remove the last one** undoes; the **wand** (the space bar in the Slab tool)
already brings the outlines inside the room as holes. Moving, copying, rotating and mirroring the slab
take the holes along. In 3D, in the section and on the elevation the holed slab comes out with **smooth**
faces: only the edges of the border and the holes, without seams or dots, however many holes and cuts it has.

**Composites in the quantities: layer by layer** (11/26/2026) — walls, slabs and roofs made with a **composite** (the **Composites**
window) enter the quantities by their layers, not by the whole thickness:
- Each layer has a **role**, taken from its name and hatch: **Concrete**, **Masonry** (brick, block), **Mortar** (plaster, render, scratch
  coat, screed), **Finish** (floor, tile, gypsum) or **Other** (timber, roof tile, studs).
- **Composite slab:** the concrete is only the concrete layer ("Laje 12": 8 cm, 1.00 × 1.00 × 0.08 = 0.080 m³, not 0.120); the mortar on
  top is the **screed**, the one below is the **plaster**, the finish on top is the floor finish. On the ground floor, the layers below do not count.
- **Composite wall:** the **masonry** is only the core (the 9 cm brick of "Alvenaria 15"), already without openings, structure and lintels;
  the mortar on each side is that face's **plaster** (the face area × the thickness); a concrete layer goes to **Concrete walls**.
- **Simple wall** (no composite): the masonry is the whole thickness and the **plaster is 2 cm** on each face.
- **Composite roof:** each layer by the **sloped area** × the thickness.
- In **Quantities…**: the **Composite layers** table (each layer with its area and volume) and, in **Scratch coat and plaster**, the
  **Plaster (m³)** column. The ceiling plaster is in the slabs table.

**The slab in the quantities: the System** (11/25/2026) — step by step:
1. Select the slab and open **Settings…**. The **Position** says whether it is a **Floor** or a **Ceiling**.
2. **System**: **Solid concrete** or **Precast (joists)**. For precast, choose the **Type** (H8, H12, H16, H20 or H25) and the **Infill**
   (Ceramic block or EPS); the slab thickness becomes the infill height plus the topping (H12 on a floor: 16 cm).
3. A **Floor slab on the ground floor** is the **subfloor**: the System shows **Concrete subfloor** and precast is disabled (not used on the ground).
4. In **Quantities…**, the **Slabs** table, slab by slab:
   - **Floor on the ground:** the subfloor concrete (in the thickness), the **2 cm screed** and the **area to finish**; nothing underneath.
   - **Floor above the ground floor:** the concrete (solid) or the **4 cm topping** (precast), the 2 cm screed and the area to finish on
     top; the **2 cm plaster** and the **paint** underneath.
   - **Ceiling:** the concrete (solid) or the **5 cm topping** (precast); the 2 cm plaster and the paint underneath.
   - The **Precast slabs** table adds up the area by type and infill (as it is bought), and the **Concrete** table separates Slabs,
     Precast slab topping and Subfloors.
   - Sand, gravel and cement: when the mixes are defined.

**Edge inset (the plaster)** — step by step, for the slab resting on the walls:
1. Draw the slab perimeter along the **outer faces** of the walls (osnap catches the corners).
2. Select the slab and, on the panel, click **Inset 2 cm (plaster)** — or type another value in **Edge
   inset** (1.5 to 3 cm is the plaster; 0 removes the inset).
3. The slab then sits that much **inward on every side**, on the bare structure: in the **elevation** and in
   **3D** its edge disappears behind the wall face, and in the **section** the plaster strip of the wall shows
   beside the slab. On the **plan** the slab also shows inset (and the panel area already counts the inset);
   the drawn perimeter, where the grips are, shows thin and dashed with the slab selected.

Even without an inset, the **flush joint** no longer marks the drawing: an edge lying **inside** another face of
the same plane (the slab in the plane of the wall face) does not show in the elevation or in 3D, and in the
section the wall face rising behind no longer crosses the cut slab.

### Columns and beams (the structure)

They are the **concrete** elements: key **⇧I** (or the **Column** button) and **⇧V** (or **Beam**), in
the Construction group. Both are born on the **Structure** layer and have **priority over masonry** —
the wall deducts their volume in the section, the elevation and the quantities.

**The column**

1. On the right panel, choose the **section**: *rectangular or square* (width × depth, with its own
   angle) or **circular** (diameter).
2. In **Held by the cursor**, click one of the **nine points of the small square** — it is the same
   drawing as in Archicad: the border is the column section and the points are the axis, the four
   corners and the middle of the four sides (on the circular section, the center and the four
   quadrants). The chosen point turns blue and its name appears beside it.
   - **Offset in X** and **Offset in Y** (1 Dec 2026): the cursor stays away from the point, **outside** the
     column. E.g. the lower left corner with **1.5** and **1.5 cm** — click the corner of the finished wall (with
     plaster) and the column goes into the brick, with the plaster already deducted. At a corner both apply; at the
     middle of a face, only that face's; at the axis, none. Negative: inward. It is only for placing (the placed
     column does not keep it).
3. Click where it goes. **The wall corners and faces attract the cursor** — that is how you fit the
   column in the wall corner — and the preview shows the section already where it will fall.

**How far the column goes:** it is born on the story **floor** and goes up to the **ceiling**. On the
panel there are two independent adjustments:

- **Raise the top** — takes the top beyond the ceiling (so it enters the next story);
- **Raise or lower the base** — lowers the base (foundation block, grade beam) or raises it.

Those who prefer to give the measurement directly change **Top** to *Not linked (own height)* and type the height.

**Top linked to a story** (2 Dec 2026, like the wall's and Archicad's): **Home + 1** is the ceiling of the column's story (as always);
**Home + 2**, **+ 3**... take the column up to the ceiling of the story above, through the floors (a two-story column, the water tank). Next to
each option is the story name. **Raise the top** still applies from there (negative to stop under the beam). The rising column appears **cut in
the plan of the upper stories** it crosses; to edit it, select it on its own story. 3D, section, elevation, IFC and quantities (concrete and
rebar) use the full height. Right below the Top, the **Home Story** (see Walls) tells which story the column belongs to, and changing it moves it.

**The beam**

1. On the panel, the **section** (width × height) and where it is attached: **story ceiling** (the
   normal — the beam hangs from the slab) or **story floor** (grade beam). **Raise or lower** moves it.
2. In **Held by the cursor**, the same nine-point square — here it is the **beam section**:
   - **horizontally**, the line you draw is the **left face**, the **axis** or the **right face** (left
     and right in the direction you draw);
   - **vertically**, the reference level touches the **top** of the beam (the normal, it hangs), its
     **middle**, or the **base** (the beam sits on top, like a floor beam).
   - **Offset in X** and **Offset in Y** (1 Dec 2026; there is none in Z: use **Raise or lower**): **X** moves the
     beam **ends** away from the clicked points, inward (1.5 cm = the plaster of the walls at the ends); **Y** moves
     the drawn line away from the chosen **face**, outside the beam (with the axis in the grid, it does not apply).
     Negative: the opposite. On a selected beam, in the Settings, changing the offset keeps the drawn line and moves
     the body.
3. Click the **two ends**. The wall corners and faces attract the cursor, and the preview shows the
   width and the measurement.

**Stretching the beam:** select it and pull one of the **end grips**. They are at the corner the beam
was inserted by — if you drew it by the face, the grip is on the face. Pulling, the beam gets longer or
shorter, and the reference face stays in place.

**On the plan, the beam does not spoil the wall drawing.** On the panel, the **On plan** field:

| Option | How it appears |
|---|---|
| **dashed edges** (default) | both edges as a dashed line and **without fill** — the beam is above the cut plane, and the wall hatch below stays readable |
| **continuous edges** | full line, for the **exposed beam**, outside the wall |
| **does not appear on the plan** | for the embedded beam, when you want no stroke on the masonry |

This applies **only on the plan**: in the **section** and the **elevation** the beam is drawn like any
**cut** element, with its hatch (reinforced concrete by default).

**Embedded structure does not scratch the drawing.** When the column or beam is **entirely inside the
wall**, it draws no edge in the views — before, some strokes escaped from the piece in the back wall,
because they were surfaces glued to each other. Where the section crosses the piece, it still appears
cut, with its hatch; and a column **larger than the wall** still shows its outline, because there it
really appears.

**Selecting what is inside the wall:** rest the mouse on top and press **Tab** — the highlight goes
through the column, the beam and the wall, one at a time, and the click takes what is highlighted. It
is the same Tab as for the slab and the roof.

**Copying to another story:** select the columns and beams and use *take* or *copy to another story*,
on the selected panel — the copied piece is born on the floor of the destination story.

**Structure layer turned off:** columns and beams **disappear from the drawing**, but keep **deducting
the volume** of the wall, slab and roof they cross. Hiding the layer is a drawing decision, not a
construction one: concrete does not become masonry.

**Volume:** the panel of each piece shows the section, the base and top levels, the height (or length)
and the **volume in m³** — it is what feeds the concrete quantities.

### Reinforcement and grade beams

Columns, beams and grade beams keep their reinforcement for the **quantities and the budget**. It is **not drawn**.

**The reinforcement of a column or a beam:**
1. Select the column or the beam and click **Settings…**. For the pieces you are still going to draw, use the Column or Beam tool panel.
2. Open the **Reinforcement (for the quantities)** section.
3. Fill in:
   - **Longitudinal bars:** the number and the **Gauge (CA-50)**: 8.0 mm (5/16"), 10.0 mm (3/8") or 12.5 mm (1/2").
   - **Cover.**
   - **Stirrup (CA-60):** 5.0 mm (3/16") or 6.3 mm (1/4"), and the **Stirrup spacing**.
   - **Stirrup hook, at each end.** The default is 5 cm, the NBR 6118 minimum. With 0, the stirrup is just the rectangle.
   - **Extra on each bar:** the lap or the anchorage, if you want to count it.
4. Below, the piece summary: the length of the longitudinal bars and how many 12 m bars, the size of **one stirrup**, how many stirrups and how many 12 m bars, and the steel weight.

**The calculations:**
- **Stirrup** = section perimeter − 8 × cover + the 2 hooks. On a 20 × 30 column with 3 cm cover: 100 − 24 = 76 cm, plus 10 cm of hooks = 86 cm. On a round column, π × (D − 2 × cover) + hooks.
- **Number of stirrups** = the span ÷ the spacing, rounded up, + 1. On a column, the span is its height; on a beam, the length minus the cover at both ends.
- **Longitudinal** = the number × (the column height, or the beam length minus the end covers, + the extra).
- **12 m bars** = the total length ÷ 12 m, rounded up.
- **Weight** = the length × the NBR 7480 nominal mass: 5.0 mm: 0.154 kg/m; 6.3 mm: 0.245; 8.0 mm: 0.395; 10.0 mm: 0.617; 12.5 mm: 0.963.

**Grade beams:**
- A new document already has the **Foundation** story, from −0.30 m up to the Ground floor. Change its height in **Stories** if needed.
- Grade beams are the beams on that story, with the top at the **base of the wall** above them (with Base 0, at the Ground floor).

1. **Modeling ▸ Grade Beams…**
2. Type the **Section** (width and height) and the **Reinforcement**.
3. Choose **where**: **Under all the walls of the story** (the Ground floor) or **Under the selected walls**.
4. Click **Create under the walls**. Each wall gets a beam along its axis; a curved wall becomes straight pieces. Asking again does not duplicate the beams.

**The corner:** when two beams end at the same point without being in line (the L corner), each one extends half the width of the other, and the corner is filled. This also applies to a beam drawn with the **Beam** tool. Existing grade beams get the corner when you **Create under the walls** again. At a T, the arriving beam already sits inside the other. In the concrete, the piece where two beams meet counts **only once**. On the plan, the outline has no line of one beam inside the other.
5. Or click **Draw one by one**: the program goes to the Foundation story with the **Beam** tool, which there already uses the grade beam section and reinforcement. Click the two ends of each beam.

In a project without a Foundation, it is created 0.30 m below the lowest story, and the other stories do not move.

**The grade beam follows the wall:** each beam created under a wall stays linked to it. Change the wall **Base** (in the Settings or the Infobox, for example −30 cm) and the beam goes down with it, with its top always at the wall base, in 3D, sections, elevations and quantities. A beam drawn one by one on a wall axis also links by itself, and grade beams of older projects start following the wall when the file is opened. The top of a linked beam is **always** at the wall base: in the beam **Settings**, **Raise or lower** is locked (to change the height, change the wall Base). **Follow the wall base** shows the link; only by unchecking it is the beam freed, at the height you type.

### Complex profiles and coves

![The Profile Manager: the list of profiles, the preview and where each one is used.](manual/gestor-de-perfil.jpg?v=88bfdb00)

**Complex profile** (like Archicad's: Options ▸ Complex Profiles): the drawn section (one or more hatches), used on the **wall**, the **beam**,
the **column** and the **cove**. A new project brings some ready ones (coves, shadow gap, ceiling molding, L and T columns, T beam, low wall with coping).

**Create or edit a profile:**
1. **Options ▸ Complex Profiles ▸ Profile Manager…** On the left, the list: **New**, **Duplicate**, **Capture** and **Delete**. In the middle,
   the **preview** of the picked profile (the **red cross is the origin**: wall, the axis at the base; beam, the axis at the reference level;
   column, the center; cove, the wall/ceiling corner). On the right, the **Name** and **Use with** (Walls, Beams, Columns, Coves and ceiling
   moldings). The window **stretches by the bottom-right corner** (the preview grows with it); the **⛶ Fit** button, at the top corner next to ✕ (or a double click on the title bar), makes it fill the screen, and again restores it. In the preview, the **mouse wheel** zooms in and out around the cursor, **dragging** moves the view, and the **−**, **+** and **Fit** (the whole profile) buttons sit next to Edit…. **OK** saves; **Cancel** gives up.
2. **Edit…** (or double-click the name or the preview). In the editor, the **snap catches the origin** (the red cross), like the drawing endpoints opens the profile in the **Profile Editor**, in the **drawing area** (the *Profile: name*
   tab), as in Archicad: a real 2D drawing area, as big as the window, with zoom, snaps, Orthogonal, typed distances and **all the 2D tools**:
   Line, Polyline, Rectangle, Circle, Ellipse, Arc, Dimension, Text, and **Move, Copy, Rotate, Mirror, Fillet, Trim, Extend, Split, Offset,
   Stretch**. Modeling tools (Wall, Slab...) are not available there (a notice says so).
3. **Only HATCHES go into the profile** (as in Archicad): draw the section with lines and, with the **Hatch** tool, **click inside** each closed
   area (or draw the outline point by point). A hatch inside another becomes a **hole** (a tube, a hollow molding, a **hollow column**: the circular profile with the inner circle, applied to a column, comes out hollow in plan, 3D, section and concrete). Lines, dimensions and texts
   stay as drawing **aids** and are kept with the profile.
4. **Select a hatch** to pick the **Hatch** and **Color** (sections and plan) and, under *In the profile*, the **Material (name)** and the
   **3D material**.
5. **Save Profile** (in the right panel) passes the hatches to the profile, and the walls, beams, columns and coves using it get the new shape.
   **Close the editor** goes back to the plan (unsaved, the drawing stays in the editor and a notice reminds you). **Profile Manager…** goes
   back to the list.

**A plan drawing as a profile:** draw the section in the plan (lines, polylines, rectangles, circles or hatches), select it and choose
**Options ▸ Complex Profiles ▸ Capture Profile from Selection** (or **Capture** in the Manager): the areas the drawing closes become the hatches
of a new *Custom* profile, opened in the Profile Editor with the drawing (the origin at the bottom-left corner: bring the drawing to the cross
with **Move**). With a wall, beam or column selected, its section. Copying in the plan (**Ctrl+C**) and pasting in the editor (**Ctrl+V**) also
works.

**Using a profile:** select the element, open **Settings…** and choose: on the **wall**, the **Complex profile** (height and thickness come
from the profile; doors and windows cut the profile; corners mitered); on the **beam**, the **Section** (Rectangular or a profile); on the
**column**, the **Section** (Rectangular, Circular or a profile). It shows in **3D**, **section**, **elevation** and the **quantities** (concrete
by the section area). In plan, a profiled wall shows with the profile's total width.

**Cove and ceiling molding** (Archicad does it with a complex-profile beam; here the command places it by itself):
1. **Modeling ▸ Cove and ceiling molding**. In the panel: the **Profile** (those with Use with Coves), **Draw**: **By room** or **Free**, and
   **Raise or lower from the ceiling**.
2. **By room:** move the cursor into the room (the outline shows dashed) and click: the cove runs along the whole perimeter, on the inner
   face of the walls. **Free:** click the corners; click the first corner to close, or **Enter** to finish open.
3. Height: the **ceiling** is the bottom of the slab over the room (no slab: the story ceiling), plus the Raise or lower.
4. Each run is a beam with the profile: change the profile, height and material in its **Settings**; corners are mitered. In the
   **quantities**, in meters, by profile (*Coves and ceiling moldings*); they do not count as concrete.

### Brise-soleils and panels

Wooden slats, aluminium louvers and metal slat panels, as Archicad's Curtain Wall does with its fins; here it is a single element, placed
along a line. Step by step:
1. **Modeling ▸ Brise-soleils and panels**. In the tool panel, the **Model** (vertical wooden slats 5 × 2.5 cm, wide vertical slats, vertical
   aluminium louver at 45°, vertical fins, horizontal aluminium louver, horizontal wooden louver, black metal slat panel) or **Custom**.
2. **Slats**: **Upright (vertical)** or **Lying (horizontal)**. The **Slat section**: **Rectangular** (the **Width** and **Thickness**) or a
   project **complex profile** (Options ▸ Complex Profiles: a T, a tube, a curved fin); with a profile, the sizes come from it.
3. The **Spacing, axis to axis**, the **Slat angle** (0° = the face in the panel plane; 90° = fins facing out), the **Height** (of upright slats,
   or of the lying panel), the **Base above the floor**, the **Material (3D)** and the **Color in plan and section**.
4. Click the **start** and the **end** of the panel line: the slats are centered on it; the first and last at the ends, and the spacing adjusts
   to fit. The preview shows the slats before the second click. **Ortho**, **Polar** (0°, 15°, 30°, 45°... as for walls), the **guide lines**
   and the osnap work from the first click; type a number for the exact **length** (Enter).
5. When selected, the **hotspots** are those of a polyline: the ones at the ends and corners **move** (stretch or shorten); the one in the **middle
   of each segment** opens the pet palette: **move the segment**, **new point** (the brise becomes a polyline, L- or V-shaped) or **curve** (the
   segment as an arc). The slats follow the path: upright ones one by one, turned along the curve; lying ones run along the path, mitered.
- When selected, the panel's **Settings** show the brise editor (Model, sizes, spacing, length); changing them rebuilds the slats. Hotspots,
  **Move**, **Rotate** and **Ctrl+Z** work as usual.
- It appears in **plan**, **3D**, **section** and **elevation**. In the **quantities**, it leaves the structure and goes to **Doors and windows**,
  in meters of slat: *Brises e painéis: Ripado vertical de madeira (lâmina de 5,0 × 2,5 cm)*.

### Corner Window

Like Archicad's Corner Window tool: the same window on both walls of a corner, with no wall at the corner. Step by step:
1. **Modeling ▸ Corner Window**. In the panel, the **Window** (the windows in the list), the **Width on each wall**, the **Height** and the **Sill**.
2. Click a straight wall **near the corner**: the program finds the nearest corner and places the window on both walls, each reaching the end.
   The preview shows both openings.
3. The corner is open in **3D**, **section** and **plan**; in the plan, the two drawings meet at the miter.
- One Corner Window per corner, only at the corner of **two** straight walls (not in line, not curved, no complex profile).
- Each one stretches by itself from the hotspot of its outer end. Moved away from the corner, it becomes an ordinary window (the pair
  becomes a corner window again if it goes back to the end).
- A **Width** typed in (Info Box or Settings) always grows toward the wall: the corner end stays at the corner, whatever direction the wall
  was drawn in.

**Bond beams** (the beam on top of the walls, made by itself; Archicad has no such command):
1. Open the story of the walls (for example **0. Ground floor**) and choose **Modeling ▸ Bond Beams…**
2. The **Section**: by default, the **width is the wall thickness minus the plaster on both sides** (1.5 cm on each side: a 15 cm
   wall gets a 12 cm beam; a 20 cm one, 17 cm; the composite by the sum of its layers) and the **height is 30 cm**. Untick the box to
   type a single width. What you type is kept for next time.
3. Choose **where**: **On top of all the walls of the story** (the open one) or **On top of the selected walls**.
4. Click **Create on the walls**: each wall gets a beam along its axis, with the **top at the top of the wall**, from the top down
   (the fixed-height wall, at its top). The corners are filled; asking again does not duplicate; **Ctrl+Z** removes them.
5. The beams are the same as the **Beam** tool's (the same Settings: reinforcement, hatch, plan, anchor): change the section, the
   height and the rest in each one's **Settings**. Or click **Draw one by one**: the **Beam** tool already with this section.

**The spreadsheets** (**Documentation ▸ Quantities…**, also in the CSV, the XLSX and on the sheet):
- **Grade beams — concrete and reinforcement**, **Columns — concrete and reinforcement** and **Beams — concrete and reinforcement**. One row per piece (VB1, P1, V1…, or its name) with: the story, the section, the height or the length, the concrete, the longitudinal bars (number, gauge, the length of each and the total, the 12 m bars), the stirrups (gauge, spacing, one stirrup, the number, the total, the 12 m bars) and the steel in kg. There is a total row.
- **Steel — summary by gauge**: what to buy, by steel (CA-50 and CA-60) and gauge. It has the length, the 12 m bars (from the total, reusing one piece's leftovers in another), the mass per meter and the weight.
- In the **Concrete** table, grade beams have their own row.
- The spreadsheets add no waste: add the budget margin.

### Pile caps, bored piles and each opening's lintel

![The foundation plan: the pile caps, the bored piles, the columns and the grade beams, with the grid.](manual/planta-fundacao.jpg?v=ed74c961)

Pile caps and bored piles are created on the **Foundation** layer (columns and beams stay on Structure). An older project gets that layer
when opened, and the caps and piles that were on Structure move to it, visible or hidden as they were in each combination.

**Pile cap:**
1. **Modeling ▸ Pile Cap.**
2. Move the cursor to a column. It lights up, with the cap that will go in. On the Foundation, the columns of the story above show dashed.
3. Click. The cap goes on the column axis, on the **Foundation** story. Its top is at the grade beam top, which is the column base.

**Dimensioning the foundation plan:** with the **Dimension** tool, on the Foundation story, the cursor snaps to the **axis** of each pile and bored pile, the cap center, its corners and the middle of its sides.

**Bored pile:** **Modeling ▸ Bored Pile** and click the column. The pile goes on its axis with the top at the **bottom of the grade beam** over the column (since 12/09/2026: the grade beam is cast on the piles); with no grade beam there, at the column base. Each column gets only one foundation.

**The boundary cap preview** (since 12/09/2026): with the Lot drawn and the **Boundary cap** set to *Automatic (by the lot)*, the cap shown at the cursor is already the one that goes in, inside the lot.

**Columns on the Foundation plan** (since 12/09/2026): a Ground floor column with its **Base** below the floor (−30 cm, touching the top of the grade beam) appears cut on the Foundation plan, as a column going up appears on the plan above. It is only drawn there: to change it, go to the Ground floor.

**The sizes** (select it and click **Settings…**):
- **Cap:**
  - the number of piles (1 to 4), the height, the width and the length;
  - the distance between piles (center to center; default 3 diameters) and from the pile to the cap face (default 15 cm);
  - **Turn the cap 90°**.
  - With 2 piles, they follow the longer side of the column. With 3, the cap is the triangle with cut corners.
- **Boundary cap:** when the column is on the lot line, the cap can't be centered. Choose the side: the cap face touches the column face, and the piles go inward. The column ends up off the center of the piles, so a boundary cap needs a **strap beam** (balance beam) to the cap of an inner column. Draw it with the **Beam** tool on the Foundation.
- **Piles and bored pile:** diameter and depth.
- **The top:** **Raise or lower the top** changes the level of the cap or the pile. The grade beam, the column and the Foundation also change in their own fields.
- **Pile reinforcement:** the reinforcement length (it may be shorter than the pile), the longitudinal bars and gauge, and the stirrups with gauge and spacing. It is the same calculation as a round column.
- The **cap** reinforcement is not in the quantities, because it needs the structural design. The cap concrete is.

**The Lot, the site boundary (since 11/20/2026):** it is how the program knows where the boundary is and places the boundary cap by itself.

1. **Modeling ▸ Lot (Site Boundary)** (or the **Lot** button in the toolbox, in the Documentation group).
2. In the panel, **How to draw**: **Perimeter** (click the corners of the site; click the first corner again, or Enter, to close) or
   **Rectangle** (click two opposite corners, or the first corner and type the front and the depth, with Tab between the fields).
3. The lot is **dashed in orange on screen only**: it does not go to the sheet, PDF, SVG, DXF or the humanized plan image. It applies to
   every story; a new lot replaces the previous one.
   **Osnap snaps to the lot:** its corners, the middle of each side and any point on its edge attract (walls start right on the boundary).
4. With the lot selected, the panel shows the **area**, the **perimeter** and each side's type: **Front (street)**, **Side boundary** or
   **Rear boundary** (the lowest side of the plan starts as the front). Corners move by the **hotspots**; Delete removes it.
5. The area goes to the **Área do Terreno** (site area) field of the Project Info (if it is empty or was written by the lot; a value you
   typed there stays).
6. **The boundary cap by itself:** with the lot drawn, a **Pile Cap** that, centered on the column, would cross the lot line comes in as a
   **boundary cap** on the boundary side (the message says so). In the cap's Settings, **Boundary cap**: **Automatic (by the lot)** is the
   default; choosing a side (or "No") is your choice, and the program no longer changes it.
   **At the lot corner** the cap crosses both lines: it touches both boundaries (the corner boundary: right and top, left and bottom...),
   with 1, 2 or 4 piles. The **3-pile** cap turns by itself so the triangle's straight face touches the boundary; at a corner it does not
   fit with the column inside (the triangle has no square corner), and the message asks for 1, 2 or 4 piles.
7. **Modeling ▸ Review Pile Cap Boundaries** redoes the boundary of the automatic caps (including the ones from before the lot) and tells
   how many elements (columns, caps, walls) cross the lot line.
8. **Modeling ▸ Convert Polyline to Lot:** the surveyor's DWG/DXF: select the site's closed polyline (or rectangle) and it becomes the lot.

The automatic strap beam and the setbacks and indexes (occupancy rate, floor area ratio) are not done by the lot yet.

**Lintel and sill beam** (opening Settings, **Lintel/Sill beam** section):
1. Check **Lintel** and **Sill beam** (windows only), or uncheck the one that won't exist.
2. **Type:**
   - **Reinforced concrete.**
   - **Reinforced joint (brick course):** instead of the concrete piece, a single bar along the whole wall, at the lintel height and at the sill beam height. Choose the bar gauge; it goes into the steel. The bar **does not pass** through the openings it would cross (the door crossing the sill beam line) nor inside a **concrete lintel** at the same height: with the joint on the window and the concrete lintel turned on for the door next to it, the stretch of the door lintel leaves the bar, in 3D, in the panel and in the quantities.
3. **Up to:**
   - **Overlap on each side.** The default is 30 cm; type another if you wish.
   - **Up to the nearest column, on that wall.** The overlap field is greyed out: the piece goes to the column. If one side has no column yet, that side keeps the overlap and the summary says so. When the column goes in, the lintel reaches it by itself.
   - **The next opening:** the piece never crosses another opening of the same wall at its height. With a door next to the window, with the same top, the lintel passes over the door up to the column; the window's sill beam, at the height of the door, stops at its edge. It also applies to the overlap.
   - **The next lintel:** two lintels of the same wall, at the same height, never take the same stretch. Those going up to the column come first, then the longer ones. If the window goes from column to column over the door and the opening, their lintel is **covered** (the door summary says so) and is not counted again in concrete or steel. Two close windows, with overlap, meet: the shortened side shows as "next lintel".
4. **Width:**
   - Empty, it is automatic: going to the column with conventional reinforcement, it is the column face turned to the lintel (the smaller of both sides); otherwise, the wall thickness.
   - Typed, the number applies.
   - It never exceeds the wall thickness.
5. **Heights** of the lintel and the sill beam: 10 cm, the project default.
- The fields always show the value in force: the typed one or the default (the project overlap and heights, the automatic width). Clear the field to go back to the default.
6. **Reinforcement:**
   - **Conventional:** bars and stirrups, like a beam.
   - **Lattice girder:** choose the model; only its length counts.
7. Below, the summary: the length, how far it goes on each side, the section and the concrete.

**Seeing the lintels in 3D:** they are modeled automatically, inside the wall, with the same calculation as the spreadsheets.
1. Open **3D**.
2. Click **Layers** and check **Wireframe** on the walls' layer. Close.
3. The walls keep only their edges, and inside them appear, in concrete, the lintel and sill beam of each opening; the reinforced joint appears as the steel bar, broken where it crosses an opening.
4. Change the opening, the column or the wall (move, widen, switch the overlap to "up to the column", turn off the sill beam) and the 3D is rebuilt with the lintels in the new place.
- With a solid wall they stay hidden and are not even added to the 3D: the program does not get heavier.
- Clicking a lintel selects its opening, to open the Settings.
- The lintels follow the structure layer (the columns' one): hidden, they disappear; in Wireframe, only their edges.
- Sections and elevations do not change.

**Selecting and editing in 3D:** clicking the **cap**, the **piles** or the **bored pile** selects the foundation (and the story becomes the Foundation). Then **Settings…** for the sizes, and the 3D **Move**, as with the column.

**The spreadsheets:**
- **Pile caps and bored piles — concrete and pile reinforcement:** piece by piece, with the cap and pile concrete and the pile reinforcement.
- **Lintels and sill beams — concrete and reinforcement:** piece by piece, with the side that goes to the column.
- **Lintel and sill beam lattice girders:** by model, with the length and the 12 m bars.
- **Reinforced joint:** the bar per wall and per line.
- All of it also goes into the **steel summary** and the **Concrete** table. Where the grade beam passes over the cap, the common piece counts only once.

### Stairs

![A U-shaped stair and ramp on the plan, with their guardrails.](manual/escadas-planta.jpg?v=d080da5b)

The **Stair** tool (key **U**, under Construction) makes a **straight**, **L-shaped** or **U-shaped** stair,
already calculated by **Blondel's formula** (63 cm ≤ 2r + t ≤ 64 cm, r = riser, t = tread). You do not type
the number of steps: the program measures the **rise between the stories** and divides it into equal risers
of at most 18 cm; the tread comes from the formula. **If the story height changes, the stair redoes itself**
— more or fewer steps, the new riser and tread, a longer or shorter flight.

Example: 2.80 m floor to floor → **16 risers of 17.5 cm** and a **tread of 28.5 cm** (2 × 17.5 + 28.5 = 63.5 cm ✓).

**Step by step — an L-shaped stair going up to the story above:**
1. Stay on the story the stair **leaves from** (the ground floor, for example).
2. Click **Stair** (or press **U**). The right panel shows the options and the **calculation**.
3. In **Shape**, choose **L-shaped**. In **Direction**, **Up** (to the story above) or **Down** (to the one
   below — only available when there is a story below).
4. In **Turn**, say which way it turns (**to the left** or **to the right**) and, in **Steps on the
   landing**, **1** (flat landing) or **2** (the landing split on the diagonal, as winders).
5. Check the **Width** (1.20 m at first) and the calculation box: rise, risers, tread, 2r + t and whether it
   is within Blondel. Anything outside the code shows **in red**.
6. On the plan, click the **middle of the first step** and then click where the **first flight** goes:
   **ortho**, **polar** and **osnap** apply from the first click (with ortho on, the stair comes out exactly
   horizontal or vertical). For an **exact angle**, after the first click **type the angle** in degrees and
   **Enter** (0 = to the right, 90 = up, 180 = to the left, 270 = down). Done: the stair is created whole,
   with the landing and the second flight. Later, the **Direction of the 1st flight (°)** field, on the
   selected stair's panel, turns the stair to the typed angle.

**The options (on the tool panel and on the selected stair's panel):**

| Option | What it does |
|---|---|
| **Shape** | Straight, L-shaped, U-shaped, Three flights or Spiral. |
| **Direction** | Up to the story above or down to the one below. |
| **Turn** (L and U) | The side it turns to. |
| **Steps on the landing** | L: 1 (flat) or 2 (diagonal winders). U: 1, 2 or 3 (winders from the middle of the landing). |
| **Treads in the 1st flight** (L and U) | Empty = half; type to put more steps in one flight than in the other. |
| **Gap between flights** (U) | The space between the two flights (10 cm at first). |
| **Width** | The width of the stair. |
| **Maximum riser** | 18 cm at first: the program uses the smallest number of risers below it. |
| **Tread** | Empty = by Blondel's formula; typed, it is **checked** (warning outside 28 to 32 cm or outside Blondel). |
| **Structure** | **Monolithic** (sloped slab underneath), **Cascade** (folded plate — the riser sits under the tread plate; at the top, the slab), **Floating** (treads only, cantilevered) or **With central stringer** (fishbone). Each with its thickness (and the stringer with width and height). |
| **Materials** | The finish of the **tread** and of the **riser**, from the project library (granite, wood...). They go to 3D and to the quantities. |
| **Number the steps** | Turns the numbers on and off (1 on the first step at the bottom). |
| **Walking line** | The line on the stair axis, with the **circle** where you start walking and the **arrow** where you arrive, and the letter **S** (up) or **D** (down). |
| **Show on stories** | Only on the current one, the current one and the one above, the current one and the one below, or on all. At first, on the current one and on the story it reaches. |

**Osnap and guide lines:** the corners, the middle and the edge of every step, landing and winder attract the
cursor (also the stair of another story shown on the plan) — to draw, dimension and place the guide line on the
stair.

**On the plan:** on the story it goes **up** from, the steps below the **cut plane** (1.50 m) are drawn solid
and the ones above **dashed**, with the **break line** — and the walking line with **S**. On the story it goes
**down** from (the upper one, for a stair going up), it appears whole, seen from above, with **D**.

**The flight grips** — with the stair selected, each flight has a grip at the **start**, the **middle** and the
**end** (the start of the 1st flight is the origin). The start and end are the flight's ends: they stay put when
you move the middle.

**Landings — in the middle of a flight and pushed by the grips** (as in Archicad):

- **Landing in the middle of a flight** (straight, L or U): select the stair and, on the panel, under
  **Landings**, click **Landing in the middle of flight 1** (or 2). The landing goes into the middle of the
  flight, as long as the stair is wide, and **counts as one step**: the 15-step stair becomes 7 + landing + 7
  (the numbering skips the landing). **Remove the landing of flight** undoes it.
- **Pushing** — the grips at the ends and on the landings open the **little palette** with two modes:
  - **Stretch** (the tread stretches or shortens): the number of steps of each stretch stays; the tread on one
    side shortens and on the other stretches (the panel warns if it leaves Blondel).
  - **Redistribute** (the tread stays Blondel's): the steps **move from one stretch to the other**, one tread at
    a time; the total stays the same and the numbering redoes itself.

**Step by step — moving the middle landing of a straight stair up:** select the stair → grab the **landing**
grip → on the palette, **Redistribute** → move it up two treads and click: the lower stretch gets 9 and the
upper 5 (it was 7 and 7), the tread stays 28.5 cm and the arrival does not move. With **Stretch**, both stretches
keep 7 and the lower treads stretch while the upper ones shorten.

**The edges, the length, the bend and the curve of the middle landing** (on straight, L and U stairs):
- The middle landing has a grip at **each edge** (the lower and the upper one). Pulling an edge outward **grows**
  the landing (inward, shrinks it): in **Stretch**, the treads on that side shorten (or stretch); in
  **Redistribute**, the tread stays Blondel's and the steps on that side move to the other.
- The **landing length** (1.20 m by default — the stair width) can also be typed on the panel, in *Length of the
  landing of flight N*.
- On the landing's **center** grip, the palette also has **Bend** (the stair bends at the landing, which becomes
  the corner piece) and **Curve** (the whole flight curves, with the landing inside) — the start and the arrival
  stay put.

**Landing at the start and at the end** (straight, L and U): on the panel, under *Landings*, check **Landing at
the start** (the first step becomes a landing — the "big first step") and/or **Landing at the end** (the last step
becomes the arrival landing). Each takes the place of one step (the total stays the same) and has its length
(1.20 m by default) in the field right below. It works together with the middle and the turn landings.

**The walking line circle and arrow:** under *Drawing on the plan*, **Circle** (the diameter of the circle where the
stair starts) and **Arrow** (the length of the arrow where it arrives), in **mm on paper** — 2.4 and 3 by default;
they print the same size at any scale.

**On L and U stairs** (with a flat turn landing):

| Grip | Stretch | Redistribute |
|---|---|---|
| **1** — the start | the start moves and the treads of the 1st flight stretch or shorten | the 1st flight loses (or gains) steps and the 2nd gains (or loses); the landing stays |
| **2** — the landing entry (end of the 1st flight) | pulled back: the landing grows and the 1st flight's treads shorten | the landing grows and steps move from the 1st to the 2nd flight |
| **3** — the landing exit (start of the 2nd flight) | pulled forward: the landing grows and the 2nd flight's treads shorten | the landing grows and steps move from the 2nd to the 1st flight |
| **4** — the arrival | the 2nd flight stretches or shortens | the 2nd flight gains (or loses) steps and the 1st loses (or gains); the landing stays |

On the **U**, the landing grows only on the pulled side. **Turn landing at the standard size**, on the panel,
goes back to the square; **Ctrl+Z** undoes each push. At the origin and at the start of the 2nd flight the palette
also has **move** (takes the whole stair).

**Curving a flight** — step by step:
1. Select the stair (click a step).
2. Grab the grip in the **middle of the flight** and, on the **little palette**, choose **Curve** (the right button).
3. Move the cursor sideways and click: the flight becomes the **arc through both ends** and the point — the start
   and the end **stay put**, the steps spread along the arc (they become trapezoids) and the rest of the stair
   does not move.

**Bend in the flight** (the middle button of the palette, as on walls and lines): grab the middle grip, choose
**Bend** and click: the walking line goes from the start to the **bend point** and from it to the end, in two
straight stretches — the flight "pushed" to one side, with its ends put.

**Moving by any grip:** with the stair selected, **every grip** of it (the start, middle and end of each flight,
the landing and its edges — on straight, L and U stairs) has **Move** on the small palette (the first button):
the whole stair moves, without changing shape. On the **middle landing edges** the palette also has **Curve**
(the flight curves with the landing inside), and on the **arrival of a straight stair with a landing**,
**Redistribute** (steps pass from the lower stretch to the upper one and the landing stays in place — like the
start grip).

**Stretching a flight:** pull the **end** grip along the flight (or back): the flight gets longer or shorter, and
the landing and the 2nd flight follow.

As in Archicad, every step sits **square to the walking line** where it falls (radial on the curve — the first and the last too); on a **bend**, the steps of each stretch stay square to it and only those at the **fold** become corner pieces, fanning from the inner corner. It works for the four structures.

**Monolithic with a landing:** the flight's inclined slab meets the landing underneath with a concrete **wedge**
— the slab no longer detaches from the landing when the riser is taller than the landing thickness. On a
**curved** stair (and curved L and U) the slab underside is a continuous (helical) surface, with no gaps between
steps, and the wedge also joins the flight to the landing.

**Numbering:** the landing (start, middle, turn or end) also shows the number of the tread it takes.

**Edit a step** (free shape, as in Archicad) — step by step:
1. Select the stair and, on the panel, under **Edit a step**, choose the step number (the **landing** is in
   the list too, by its number).
2. The step turns orange and **only its grips** appear (the stair's grips hide while you edit).
3. A **corner** grip moves only that corner; drag and click where it goes (osnap helps to touch the slab
   edge or the wall).
4. The grip at the **middle of a side** moves the **whole side**, parallel to itself (both corners together) —
   pulling the top side enlarges only that step's tread. On that grip's **small palette**, **new corner**
   adds a corner there (for a notch or a chamfer).
5. The shape is stored by the step's **two edges** (the lower and the upper one): if the stair changes (move,
   rotate, curve, stretch), the edited step **goes along** — on a curve it deforms with the stair and stays
   attached to the step below and the step above (the landing too). **Steps in the normal shape** undoes it all; choose **— none —**
   to leave editing.

**The rules on Monolithic and Cascade (folded) stairs:** a step cannot invade its neighbour.
- On a **middle** step (and on the landing), the edges that touch the step below and the step above **do not
  move**: they have no middle grip, and their corners only **slide along the edge, outward** from the stair
  width. The sides (left and right) only go **outward**.
- On the **first** step, the front edge is free: its corners and middle go outward and backward (diagonally
  too); the edge touching step 2 follows the rule above.
- On the **last** step, the back edge is free: its corners and middle go outward and forward (diagonally too);
  the edge touching the one before follows the rule above.
- Nothing goes into the step: pulled inward, the corner stops at the edge.

On **Floating (cantilever)** and **Central stringer (fishbone)** stairs, editing is free. The rules also apply on
curved, L and U stairs (the turn landing included).

On a **monolithic** stair, the part of the edited step within the stair width stays a full step, joined to the
flight slab; what goes past the width (the **wings**) comes out as a plate with the tread and the slab thickness.

**The arrival of a curved stair** (slab parallel to the wall): with a curved flight, the last step arrives
skewed to the slab edge. On the panel, under **Edit a step**:
- **Square arrival** — the last step reaches the slab edge and the corner that fell short becomes a
  **right angle** (situation 1);
- **Chamfered arrival** — the last step reaches the slab edge with a **diagonal** side (situation 2).

A corner that went past the edge is cut on it. The slab edge is the line through the arrival, square to the flight.

**Guardrail and handrail** — an element of its own, attached to one **side** of the stair (left or right of
whoever goes **up**). It follows the stair: curved, bent, stretched, landing added — the guardrail is rebuilt;
straight again, it goes back straight. Six models: **Guardrail (balusters)**, **With double handrail (NBR 9050)**
(handrails at 70 and 92 cm), **Classic guardrail**, **Glass (balcony)**, **Glass with posts** and **Glass with handrail**.

Step by step — add the guardrail:
1. **On a new stair:** on the Stair tool panel, under **Guardrail / handrail**, choose the **Side**
   (left, right or both) and the **Model** — every stair drawn comes out with it.
2. **On an existing stair:** select the stair, choose the **Model** and click **Left side**, **Right side**
   or **Both sides**. Clicking again on a side that already has one just changes the model.

Step by step — edit the guardrail:
1. Click the **guardrail line** on the plan (the two thin lines by the stair edge; **Tab** toggles between it
   and the stair) — or click it **in the 3D view**: the panel is the same, and **Del** deletes it too.
2. On the panel: **Model**, **Side**, **Height** (from the step nosing; 1.10 m by default), **Setback from the
   edge** (5 cm) and, for the baluster ones, the **Baluster spacing** (11 cm).
3. **Guardrail posts** (models with posts): the **Maximum span between posts** and the **Post foot**. Posts
   always sit in the **middle of the tread** (never on the step edge) and at the turn corners, with the foot
   **on the floor** below them. The foot adjustment lowers (negative, embedded in the step) or raises only the
   foot — the top stays at the handrail. On the **double handrail (NBR 9050)**, the **Handrail extension at
   the ends** (30 cm).

On the landing the handrail has no step: it reaches the landing and rises on a ramp to the next flight. The
glass of **glass with posts** and **glass with handrail** steps down to the treads (it does not float).
4. **Del** removes only the guardrail; deleting the stair removes its guardrails. Copying the stair copies the
   guardrails; mirroring swaps the side (it stays on the same side of the drawing). In 3D the glass is
   transparent and the metal is iron; in section and elevation it shows with the stair. It is on the **Stairs** layer.

On a curved, bent or stretched flight the steps split the **walking line** in equal parts; if the tread there
leaves 28–32 cm or Blondel, the panel warns in red (*Flight 1: tread of ... on the walking line*). To **undo**: on
the stair panel, **Flight 1 straight again** (removes the curve or bend) and **Flight 1 at Blondel's length**
(removes the stretch) — or **Ctrl+Z**.

**In the rest of the program:** the stair goes into the **section** (with the concrete hatch), the
**elevation**, **3D** (with the tread and riser material), the **sheet**, the **PDF** and the **DXF**, and the
**quantities** (the **Stairs** table: risers, riser, tread, 2r + t, tread and riser areas, concrete). It sits on
the **Stairs** layer, and Move, Copy, Rotate, Mirror, Stretch, Del, Ctrl+A and Move/Copy to another story work
on it.

### Ramps

The **Ramp** tool (key **⇧U**, under **Construction**) makes the ramp from one story to the next with everything
the stair has: **straight, L or U** shape, flights that **curve** and **bend** by the grips, **landings** (in the
middle, at the start, at the end and at the turn), the **guardrail** and the same drawing on plan, in section
and in 3D. The length comes from the **height difference** between the stories and the **slope** (NBR 9050: at
most **8.33 %**); change the story height and the ramp rebuilds itself.

1. Choose **Ramp** (⇧U). On the panel: shape, direction (up/down), width (NBR 9050: at least 1.20 m),
   **Slope (%)**, the structure (**Sloped slab** or **Solid**, filled down to the floor), the floor material and
   the **guardrail** — by default the **double handrail** on both sides (NBR asks for handrails at 70 and 92 cm on
   both sides of the ramp); choose *no guardrail* if you don't want it.
2. Choose the **Mode**:
   - **Up to a story** (by the slope — NBR 9050): in *Up to the story*, the one above (the default) or another
     higher up (or lower, going down); the length comes from the height difference and the **Slope (%)**.
   - **Free**: the ramp has the **Ramp length** (on plan, only the sloped part) and the **Height difference** you
     want (empty = up to the next story) — the slope comes from them. Above 8.33 % the ramp is made all the same;
     the panel only warns. On a straight ramp, the **second click** already gives the length.
3. Click the **middle of the start of the ramp** and then the **direction** (or type the angle) — on a free
   straight ramp, its **end**.
4. The **guardrail** follows the ramp by itself: change the length, the slope, the mode, the arrival story, curve,
   bend or add a landing — it rebuilds itself.
5. Selected, the panel shows the height difference, the real slope, the plan length and **warns per NBR 9050**:
   slope above 8.33 %, width below 1.20 m and the missing **landing** (with 8.33 %, one every 0.80 m of rise; up to
   6.25 %, every 1.00 m; up to 5 %, every 1.50 m). Use **Landing in the middle of flight**, or the L or U shape.
6. The grips are the stair's: the flight middle **curves** or **bends** (the palette), the end **stretches** (the
   slope changes: the panel warns above 8.33 %), the landing grips push the landing.
7. **In 3D, section and elevation** the ramp comes out **smooth** (also curved or bent): only the creases — the edge, the sides, the start and the end —, without the lines of the pieces or of the curve triangles.
   **On plan:** the ramp outline (without the divisions), the line with the **arrow** and **S/D** (up/down), and
   the **slope** (i = 8.33 %) beside it; above the cut plane, dashed, like the stair.
8. **In the quantities:** the **Ramps** table (shape, structure, slope, length, width, floor and concrete),
   separate from the stairs table.

### Free guardrail and the thicknesses

![In 3D: the ramp with a double handrail, the stair with classic and glass guardrails, and the free guardrail on the slab edge.](manual/escadas-3d.jpg?v=bc3699d3)

**The FREE guardrail** — outside the stair: on a balcony, at the edge of a mezzanine, on any path. **Guardrail**
tool (key **⇧H**, under **Construction**):
1. On the panel: the **model**, the **height** and the **elevation** (the foot above the floor).
2. **Draw:** click the path points; **Enter** finishes; clicking the **first point** closes it; **Esc** steps
   back one point.
3. **On the slab outline:** in *How*, choose *On the slab outline* and click the slab — the guardrail follows its
   outline, at the slab **top**, set back from the edge (*Setback from the slab edge*). The sides **against a
   wall** are skipped (the balcony: only the free sides); uncheck *Skip the sides against walls* for the whole
   outline. With the slab selected, the **Guardrail on the outline** button does the same.
4. **Curve and bend:** selected, the grips are the polyline's — the **vertex** moves; the **middle of a side**
   opens the palette: **move** the side, add a **vertex** (a change of direction) or **curve** it (the arc passes
   through the point). Move, Copy, Rotate and Mirror work on it.
5. At the corners the bars meet in a **miter**; a closed path has no ends.
6. **Axis offset:** in the tool panel (before drawing) or in the panel of the selected guardrail, type the
   distance and choose **To the left** or **right** (of whoever draws, walking from the first point to the
   last). The whole guardrail runs **parallel** to the clicked points, away from them — the clicks on the slab
   edge and the guardrail, say, 5 cm inside. On the slab outline, the same field is the edge inset (left = into
   the slab).

**The offset on the stair and ramp guardrail:** select the guardrail; besides the **Edge inset**, the **Axis
offset** pushes the whole guardrail to the **left** or **right** of whoever goes up — and it keeps following
the stair or ramp when it changes.

**Clean ends** (every guardrail — stair, ramp or free): the handrail, the rails, the bars and the glass stop at
the face of the **first and the last post** — nothing sticks out. The **balusters** sit only between the posts,
spread evenly in each bay. The **double handrail** extends 30 cm at the ends (NBR 9050) and ends with the
**return**: the two handrails joined at the end, with no loose end.

**The thickness of the parts:** select the guardrail; under **Thickness of the parts**, only the ones of its model
— **post** (section), **handrail** (width and height), **bottom rail**, **baluster**, **intermediate bars** and the
duplo's **hand rail**, **glass**, the glass **base profile**. **Model default thicknesses** resets them.

### Roofs: which story it sits on (as in Archicad)

The roof sits **on the story where you draw it**, and its elevation is the **Support** (the offset from the story; in Archicad, *Pivot Line Offset*), shown in the Infobox and in Settings, along with the **Support elevation**. If the story is redefined in Stories, the roof moves with it. Story names are free: **"Roof" does not have to be a specific story**, and you can have as many roofs as you like, each on its story.

**Step by step: a partial upper story, with two roofs**
1. In **Modeling ▸ Stories…**, keep Ground Floor, 1st Floor and Roof (rename the Roof Plan and create one more story).
2. Draw the Ground Floor walls and, on the 1st Floor, only the part that exists upstairs.
3. Go to the **1st Floor**, activate **Roof** (K) and draw the ground floor roof. It starts at 0 from the story, at elevation 3.15 m, and does not trim the 1st Floor walls.
4. Go to **Roof** and draw the 1st Floor roof: it starts at elevation 6.30 m.
5. To raise a gable, use **Trim Elements to Roof** (below).

**Where a new roof starts:** on the story where it is drawn (Support 0). Only on the **first** and the **last** story, if they already have walls, does it start on top of them: on the first there is nothing below to cover, and on the last there is no story above yet. To change it, type the **Support** or the **Support elevation**. A roof with Support above 0 still makes the walls of its own story rise by themselves, as before.

#### Trim Elements to Roof (the wall goes up to the roof)

Walls go up to the roof only when you ask. The wall rises if the roof is above, or is trimmed if it is below. It stays connected: change the slope and the wall follows.

1. Select the walls (**Shift** for more than one), even if the roof is on another story.
2. **Modeling ▸ Connect ▸ Trim Elements to Roof…** (or the **Trim to Roof…** button in the wall Settings).
3. In the window, the roofs above the walls are already checked. Review them and click **Trim**.
4. To undo: select the wall and use **Modeling ▸ Connect ▸ Remove Trim to Roof**. It returns to its own height, and no roof trims it.

A wall that extends past the roof rises only along the covered stretch. At a corner with a taller wall (a parapet, for instance), the taller one ends square above the roof, with no miter showing (see *Corner of walls with different heights*). With a parapet, the wall under the marked side rises by itself, even with the roof on the story above. **Difference from Archicad:** there you click the roof with the cursor; here it is a list, because the plan does not show a roof on another story. For now the command applies to walls, not to columns and beams.

### Roofs

> The old **automatic 4-slope roof** (a box on the Project panel) **no longer exists**. Roofs are made
> by the tool below. An old project saved with it on still opens the same.

The roof is drawn **on the story it rests on** — usually the last story with walls: it touches their
top. **Only the walls of that same story rise as gables** up to the roof; those of the stories below
keep stopping at their ceiling, under the slab. If you draw the roof on an empty roof story, created
above, no wall rises by itself: use **Trim Elements to Roof** (above).

**Step by step** — an L-shaped house with two slopes:

1. Press **K** (or the **Roof** button). On the panel, choose the **tile** (its usual slope comes
   filled in), check the slope and thickness, and choose the **roof hatch in the section**.
2. **Trace the perimeter** where the roof will be: click the corners by the outer face of the walls
   (the corners attract the cursor) and close by clicking the first corner — or use **Perimeter = wall
   outline**, on the panel, which does it by itself.
3. **Click the sides that will have an eave.** Each marked side gets a green arrow pointing out;
   clicking again unmarks it. Finish with the **right button** (or Enter).
4. Type the **eave** (for example 60) and **Enter**.
5. Type how many **slopes** — **1**, **2** or **4** — and **Enter**.
6. With **2 slopes**, move the mouse: **above or below** the center of the roof, it drains to the
   **front and back** (lying ridge); **to the sides**, it drains to the **sides** (standing ridge). The
   preview appears in orange. **Click** to confirm. With **1 slope**, the mouse indicates the **lowest**
   side. With 4 slopes there is nothing to choose.

The roof appears on the plan with the slope lines (eave, ridge, hips and valleys) and a **fall arrow
with the slope** on each plane. A notice shows the **ridge level** and the **roof area**. **Esc** goes
back one step at any time.

**Adjusting afterwards** — click inside the roof to select it. On the panel:

- **Tile** and **Slope (%)**: changing the tile sets its usual slope. Below the reference minimum slope
  the panel warns (always check the one given by the manufacturer).
- **Slopes**: 1, 2 or 4. **Fall** (2 slopes) or **Lowest side** (1 slope).
- **Shape**:
  - **Single ridge** — whole planes with a single ridge crossing the roof, even on an L plan (the eaves
    of narrower wings are higher);
  - **Each side is a slope or a gable** — the roof follows the plan: each wing has its slopes, with hips
    on the outer corners and **valleys** on the inner corners, all eaves at the same height (like
    Revit's roof by footprint). It is what the 4-slope uses.
- **Slopes and gables** (button): click the sides that are **gables** (they do not drain) — the others
  become slopes — and apply with the right button. That is how you make, for example, a two-slope roof
  following an L plan, or a three-slope one.
- **Sides with eave** (button): mark again the sides with eave and apply with the right button. The mark is kept even with the
  eave at 0; the value typed in **Eave on the marked sides** then goes **only to the marked sides** (with no side marked, to all).
- **Eave**: the measurement on the marked sides.
- **Water runs**:
  - **Outward — ridge in the middle** (the normal): water runs down to the edges.
  - **Inward — gutter in the middle (butterfly)**: the slopes invert and run down to the middle, where
    a central gutter is. The edges next to the walls are high.
- **Support**: from the story floor to the **underside of the roof at the lowest part**. For the
  outward slope, it is the height next to the wall. For the butterfly, it is the height at the middle
  gutter.
- **Parapet**: how much the parapet walls go **above the ridge** (the highest part of the roof). With
  0, they end at the ridge height.
- **Edge Angle** (as in Archicad, in the Roof Settings): how the end of the slope is cut.
  - **Vertical (plumb)**, the default: the edge is a vertical cut.
  - **Perpendicular (square to the slope)**: the edge is at 90° to the slope. At the eave, the underside moves back; at the
    high edge, it moves out. It applies to the section, elevation, 3D, IFC and quantities.
  - Step by step: select the roof ▸ **Settings** ▸ **Edge Angle** ▸ choose ▸ OK.
  - At a **parapet** the roof meets the wall and is always plumb; at a **gable** both forms are the same. A slope with a hole
    (skylight) stays plumb. Archicad's custom angle and per-edge angle do not exist yet.
- **In the section**, the layers of the structure (tile, battens and rafters) follow the slope along its whole length, also where a
  slab or a story line passes through it (11/11: before, the tile came out lying flat at those points).
- Information: **ridge level**, plan area and **inclined area** (the tiled one).

#### Eave or parapet, side by side (like Archicad's "trim to roof")

With **one** roof selected, the panel lists its sides: number, where the side faces (north, south,
east or west), length and whether it is a gable. Each side has two options:

- **Eave**: the roof passes over the wall, and the wall is **trimmed** under it (on a gable side, it
  rises inclined up to the slope). The field beside it is the **eave measurement** of this side. With
  **0**, the roof stops flush with the outer face of the wall, with no eave.
- **Parapet**: the wall on this side **rises** up to the parapet height. The roof stops at its **inner
  face**, with no eave, with a gutter against the wall when water runs down there.

When clicking a side on the list, it turns **orange** on the plan. The buttons **All with eave** and
**All as parapet** change all sides at once.

Sides can be mixed. An example: parapet at the front and back and eave on the sides. In that case, the
side walls (the gables) rise up to the roof, including the piece inside the thickness of the parapet.

**Inner walls**: appears when some side is a parapet.
- **Keep their height** (the default): the roof passes over the inner walls.
- **Rise up to the roof**: the inner walls are trimmed by the underside of the roof.

Without a parapet, inner walls entirely under the roof always rise up to it.

**Gutters**: this option comes on. The gutter is a U-shaped sheet with the chosen **width** and
**height** (default 25 × 15 cm) and sits just below the low edge of the roof:
- **next to the parapets**, on the sides where water arrives;
- **in the middle**, on the butterfly roof;
- **at the low end of a slope with no eave** (eave 0, no parapet), as on a two-slope roof draining outwards with both ends without
  eave (one gutter at each end). The gutter sits **inside the roof limit**, against it (not over the outer wall), and the roofing
  sets back to go into it, as at a parapet: there is no need to push the roof edge inwards.

**Roofing setback in the gutter** (in the roof Settings, next to the gutter width and height): the distance from the roof limit
(the outer face of the gutter) to the end of the roofing. The default is the width minus the 5 cm the roofing goes into the gutter:
20 cm in a 25 cm gutter. It ranges from 2 cm to the gutter width. A gutter asked for on a side **with** an eave (With gutter) still
hangs at the eave edge. The **roof area** (on plan and the sloped one, for the roofing, in the quantities) already comes **without the
strip the gutter takes**: a 4.30 × 10.90 m roof with gutters at both ends and a 20 cm setback gives (4.30 − 0.40) × 10.90 = 42.51 m² on plan. **Holes** that go
through the roof (skylight, chimney) are taken off too: a 1 × 1 m hole takes 1.00 m², one across both slopes counts once, and one past
the edge takes only the part inside. A **niche** (a recess that does not go through) takes nothing: the roofing continues.

On eave sides there is no gutter, because water falls freely. The panel shows how many gutters there
are and the total length.

The **roof tip goes 5 cm into the gutter**, passing over the inner flange, both on the outward slope and
on the butterfly. Increasing the gutter width, the roof gets shorter along and keeps going in only
5 cm. The flange sits just below the underside of the roof, without touching. Gutter stretches on the
same line become a single gutter.

**Gutter hatch in the section**: it is just below the roof hatch, on the panel. The gutter has its own
hatch (default: sheet-metal gray), separate from the roof's, so the two are told apart in the section.
Gutters appear in the section, the elevation and the 3D (in metal sheet), and on the plan with short
dashes.

**Recipe — 2 slopes with no eave, hidden behind the parapet** (the common case at city hall):
1. Draw the roof by the **wall outline** (the outer face).
2. Choose **2 slopes**, **All as parapet**, **Water runs: outward**.
3. **Support** = wall height at the point where the roof touches, for example 0.70 m.
4. **Parapet** = how much the wall passes the ridge, for example 1.00 m.

**Where gutters go, side by side.** On the side list, each side also has the gutter choice:
- **Gutter: automatic** (the default): the gutter goes on **every parapet side water drains to**,
  including the walls of the **recesses** of an L, U, T or Z roof, where the roof edge is at another
  height. Each gutter is at the height of its edge. The side where water **rises** (the high side of a
  slope) has no gutter, because there water runs away from the wall and the finish is a flashing;
- **With gutter**: puts the gutter anyway. On the high side, it goes against the wall, under the roof.
  On the **eave**, it **hangs from the tip**: the inner flange 5 cm under the roof and the rest outside;
- **No gutter**: removes the gutter from that side.

The gutter only goes on **level** sides, perpendicular to the fall; on inclined sides (the gables) the
choice has no effect.

**The slope arrow and text.** **Fall text (mm)** is the text height in printed mm (the default is 2).
The arrow follows: it is a paper measurement, like texts, and comes out the same size on the sheet at
any scale. With the roof selected, each slope has a **grip** on the arrow:
1. click the grip;
2. click the new place, inside the same slope.

Released outside the slope, the arrow does not move and the program warns. **Arrows in the middle**
returns all of them to automatic, in the middle of each slope. Moving, rotating and mirroring the roof
take the arrows along.

**Hole in the roof** (skylight, chimney — or the edge cut): the same as for the slab — the 2D outline, the **Cut a hole
with a 2D outline…** button on the roof panel (or the one on the grip palette) and the click inside it.
The slopes lose the piece and the roof area is deducted.

**Recipe — butterfly**: the same as the previous one, but with **Water runs: inward**. **Support**
becomes the height of the central gutter.
- **Section hatch**: the fill of the cut roof in sections. When the roof, slab and wall hatches are
  different, the section shows the line between them; equal, they merge.

The **corners** and the **middle of each side** of the perimeter have grips. Move, copy, rotate and
mirror work as with any object. In **sections and elevations** the roof appears with the walls rising as
**gables** up to it, or as a **parapet** above it, depending on the side.

**Floor plan or roof plan?** Next to the plan tabs there is a selector:

- **Automatic view** (the normal) — on the story that has a roof, the plan is seen **from above**, like
  the roof plan: the roof comes out with a full line and the **walls under it come out dashed**, without
  hatch and without the door and window symbols. On stories without a roof, floor plan.
- **Floor plan** — the horizontal cut passes below the roof: the walls come out full, with hatch, and
  the **roof comes out dashed**, because it is above the cut. Use it to work on the walls of that story.
- **Roof** — forces the view from above on any story.

The ceiling slab is under the roof, and a click inside the house takes the roof: to select the slab,
rest the mouse there and use **Tab**.

## 2D drawing and annotation

Lines and shapes, dimensions, hatches, texts, labels and the zones with the area table and the finish legend.

### 2D drawing

Hold **Shift** and press the initial of the shape — ⇧L line, ⇧P polyline, ⇧R rectangle, ⇧C circle,
⇧E ellipse, ⇧A arc, ⇧B block — or use the buttons of the **2D drawing** group, on the left.

| Tool | How it is drawn |
|---|---|
| **Line** | two clicks; it keeps **chaining** from the last end until you press **Enter** |
| **Polyline** | one click per vertex; **Enter** or double click ends, and clicking back on the **first point** closes the outline |
| **Rectangle** | two opposite corners — or **type X and Y** (Tab switches fields); it comes out as a closed 4-point polyline, as in AutoCAD |
| **Circle** | center and then the radius — which can be **typed** |
| **Ellipse** | center, the end of one axis (which also gives the tilt) and the width of the other |
| **Arc** | start, end and a point **the arc passes through** |

**Closing the outline with the C key** (AutoCAD's *Close*): drawing with chained **Line** or with
**Polyline**, press **C** and the program joins the last point to the first and ends the command —
without aiming at the starting point. The same key closes the outline of the **Slab**, of the drawn
**Zone** and of the point-by-point **Hatch**. With fewer than three points there is nothing to close,
and the program says so.

**Line color**: on the tool panel there is the **Color** field, which applies to the next drawings
(it is kept in the browser; the **Theme color** button goes back to normal). To change what is already
drawn, select it and use the **Color** field of the properties panel. With no color chosen, the drawing
comes out in the **layer** color, as always — and that is how it keeps coming out on the sheet and in
the PDF.

Everything that already existed applies here: **osnap**, **ortho**, **polar**, **guide lines** and
**typed length**. The objects also take part in osnap — the ends and vertices as *endpoint*, the middle
of each segment as *midpoint*, and the center of circle, ellipse and arc through the new **Center**.

**On walls, the 2D drawing osnap takes the FACE**, not the axis: the small corners of the drawing —
corner, T junction, door and window jamb — as *endpoint*, the **middle of each drawn segment of the
face** as *midpoint*, and the whole face as *nearest* and *perpendicular*. It is the same behavior as
the Slab, the Roof and the drawn Zone. The ones that keep working by the **axis** are the **Wall** tool
(walls meet by the axis) and the **Dimension**, which ties the measurement to the middle of the wall
axis.

The **Line Type** (solid, dashed, dash-dot, symbol: see *Line Types*) is chosen on the right panel before drawing, and can
be changed afterwards on the properties panel. When selected, each object shows its **grips**: the
vertices on the line and polyline; center and radius on the circle; center and the two semi-axes on
the ellipse; the two ends and the belly on the arc — pulling the belly remakes the arc through the
three points. On the line, the rectangle and the polyline there is also a grip **in the middle of each
side**: it takes the whole side (its two vertices). On the line, this moves the whole line; on the
**rectangle**, the side moves only outward or inward, and the rectangle stays a rectangle.

These objects are **plan annotation**: they do not become volume and do not appear in sections or
elevations. They are for what the wall does not solve — furniture, projections, lot boundary, details.

### Dimensions

**A single tool**: **Dimension** button or the `D` key. It finds out from the click what you want, and
the **direction comes from the wall** — horizontal, vertical or inclined — without choosing anything:

| You click | You get |
|---|---|
| on the **body of a wall**, and then where the line goes | the **whole wall**: the thickness of the walls that reach its ends, the partitions touching it and the **jambs of each door and window**. E.g.: `0,15 · 2,93 · 0,90 · 1,60 · 1,50 · 2,55 · 0,15`. Just resting the mouse over the wall, the preview already shows the dimension |
| on **points**, one after the other — as many as you want —, then the **right button** (or Enter), and then where the line goes | the chain between the points, **straight**, as in Archicad: corners, ends, jambs or anywhere; they can be on both sides of the thickness, at different heights, and are all projected on the wall direction. It serves to dimension only a stretch (the wall and the opening) or several elements on a single line (the wall and the fence that continues). With only one point, the right button cancels |
| on a **free line** (two clicks away from the walls) crossing walls | the thickness of each crossed wall and each clear span |

**The vertical dimension always reads from bottom to top** (12/09/2026), with the text on the same side of the line, as in the plan: also the one drawn from top to bottom and the almost vertical one (the clicked points up to 2° out of plumb, as in a section with the slab face and the floor face not aligned). Before, it came out with the text upside down and on the other side of the line.

The wall dimension is **remade by itself**: new door or window, moved opening, new or deleted
partition — the dimension changes along. When the clicked corners belong to more than one wall (the
two sides of a corner, for example), the direction in which the mouse stays **beside** the points wins.

**Adding or removing a dimension point** (since 10 Dec 2026, as in Archicad): select the dimension and, holding **Ctrl**, click **a point** (a wall corner, an end, a jamb): it enters the chain and the segment becomes two (the intermediate dimension). **Ctrl + click on the extension line** of a dimension point removes that point (the two segments become one). The dimension line stays where it was. It works for horizontal, vertical and inclined dimensions, on the plan and in sections and elevations. A dimension needs at least two points. On Mac, Cmd + click.

**Esc** goes back one step (undoes the last click).

**The dimension stays tied to the walls.** With the dimension tool, the **visible corners** — corners,
T junctions, **door and window jambs** — attract as *endpoint*, and the faces as *nearest* and
*perpendicular*. The clicked corner stays **tied** to what forms it: stretch, move or rotate the wall,
or move the door, and the dimension follows by itself.

If the wall the dimension is tied to is **deleted**, the dimension **does not disappear**: it freezes
at the last value and appears in **red**, and the panel warns that it is **orphan**. Undoing the
deletion restores the link.

**Dimension styles** — as in AutoCAD and Archicad. The **style** keeps the text size, the tick size and
whether the dimension has **extension lines** and a **dimension line**. Change the style and **all
dimensions using it change** at once (Ctrl+Z undoes). Two come ready: **Standard** (with the lines)
and **Text only** (the number, with no line at all, where the line would be).

- **Before dimensioning**: with the Dimension tool active, the right panel shows the style of new
  dimensions — choose, edit, or create one with **New style**.
- **Afterwards**: select the dimension; the panel shows its style. Changing it in the menu moves only
  this dimension to another style; editing the fields changes the style (and all its dimensions); **New
  style** copies the current one and moves the dimension to the new one, which you edit without
  touching the others; **Delete style** moves its dimensions to the first style of the list.

The style also keeps the **Line color** (dimension line, extension lines and ticks) and the **Text
color**, in two separate fields: you can leave the extension line light gray and the number black, or
mark the dimensions of a revision in red. Both fields are just below the text size, apply to all
dimensions of the style, and the **Back to theme color** button undoes the choice.

Text and tick are in **printed mm** — they do not change with the cm/m unit at the top, from 0.5 to
20 mm, with a comma (`2,5`). A file made before styles opens the same: each different size becomes a
style.

**The text follows the Brazilian standard**: meters with two decimals and a comma (`3,85`), above the
line. Paper measurements become drawing measurements through the **plan scale** (on the bottom bar, 1:50
at first) — so the text grows and shrinks with the zoom, as in Archicad, and disappears when it gets
too small to read. When the text does not fit beside its neighbor, it changes row (below the line,
then above again) instead of overlapping.

**Aligned dimensions**: when placing the line, if it passes near the line of **another parallel
dimension**, it sticks to the alignment of the other, and the strip says "aligned with the other
dimension". So dimensions made in parts come out on the same line. The line grip does the same: to
align two finished dimensions, drag the line of one close to the other.

**Editing**: select the dimension by clicking the line or the text. The panel shows the values, the
total (sum of the values **already rounded**, which is what the reviewer checks), the typeable **line
offset** and the style. The grips: the one in the **middle of the line** moves the dimension line away
or closer; on the dimension by corners, the one on **each measured point** ties the dimension to
another corner.

**Move, copy, rotate and mirror** apply to the dimension. Selected together with the walls, it stays
tied (on a copy, tied to the copied walls). Moved **alone**, it comes loose and measures the new place
— like AutoCAD's associative dimension.

### Radius and diameter dimension

![The radius dimension on the curved wall: from the center to the arc, with the arrow on the arc and the radius text.](manual/cota-raio.jpg?v=a9b5df89)

For the curved wall, the circle and the arc: **R 2.50** (from the center to the arc) or **Ø 5.00** (side to
side), with the arrow on the arc.

1. Key [[D]] (Dimension). In the panel, under **Dimension type**, choose **Radius (R)** or **Diameter (Ø)**.
2. Click the **curved wall** — on the **axis** or on one of the **faces** (the radius comes from the clicked
   line) —, a **circle** or an **arc** of the 2D drawing.
3. Click where the **line** and the **text** go: the line turns around the center and runs to the mouse.

The dimension is **associative**: change the curve of the wall or the radius of the circle and the value
changes. Its grip turns the line. Delete the wall and the dimension keeps the last value (in red, like the
orphan dimension). Set the **Dimension type** back to **Linear** to dimension walls and points again.

### Hatch

**H** key or **Hatch** button. On the panel, the **Boundary** field chooses how the region is defined:

| Boundary | How it is used |
|---|---|
| **automatic** (default) | Click **inside** a rectangle, closed polyline, circle, ellipse, a **room closed by walls** — or **any region closed by the drawing**, even made of loose lines and the slab outline: hovering the mouse, the region already appears filled |
| **draw point by point** | Click the corners of the outline, with **osnap**; **Enter**, **right button** or a click back on the first point closes and fills |
| **by rectangle** | Two clicks, on opposite corners |

What is **entirely inside** the region — a circle inside the rectangle, a column in the middle of the
room, the seats inside the outline of a sofa — stays out, as an **island**, in the three modes.

**It does not have to be a closed object.** Four **loose lines** drawn with the Line command, a wall on
one side and a line on the other, the **slab outline** closing the open laundry area — the program
builds the region from **all strokes of the drawing** (walls, lines, polylines, rectangles, circles,
ellipses, arcs, the drawings inside blocks and the slab outlines), cuts at the crossings and takes the
smallest closed loop around the click. If nothing really closes, it **warns** instead of inventing a
crooked outline. Closed outlines falling inside become islands.

In **point by point** mode **osnap works normally**: the corners, the middles and the wall faces
attract the cursor, and the **C** key closes the outline. It is the way for what **no outline closes
by itself**: the strip between the outline of a piece of furniture and the pieces inside it, part of a
room, an irregular area on the lot. In **automatic** mode the click stays free, without osnap — there
what matters is which region you clicked inside.

In a room, the hatch goes up to the inner face of the walls and closes on the wall line at door
openings. It **follows the walls**: move a wall of the room and the hatch is remade; if the room is no
longer closed, the hatch stays where it was, orphan.

**Patterns**: Solid, 45° lines, Crossed lines, Brick, Concrete, Reinforced concrete, Earth, Grass and
Sand. **Grass** (13 Nov 2026) is Archicad's: tufts of three blades from the same point, in staggered rows; the **scale** changes
the size of the tufts and the distance between them. For each hatch: **color** (the small squares are shortcuts; the field opens any color),
**background** (or no background, transparent), **scale**, **angle** and **size**:

- **on paper** — the printed drawing is the same at any scale: the 45° line is 1.8 mm from its
  neighbor on the plan at 1:100 and on the section at 1:25. It is the normal for representation
  hatching;
- **on the model** — real size: at a smaller scale the hatch gets denser. It is for what has a real
  measurement, like a floor tile layout.

Choose everything **before**, on the Hatch tool panel, or **afterwards**: select the hatch by clicking
inside it and change it on the panel. The panel also shows the **area** (the region minus the islands,
in m²).

**The hatch stays tied to the outline**: pull a vertex of the rectangle or change the radius of the
circle, and it follows. If the outline is deleted or opened, the hatch stays where it was and the panel
warns that it is **orphan**. Move, copy and rotate work as with dimensions: together with the outline,
it stays tied (the copy, tied to the copy); **alone**, it comes loose. When rotating, the pattern
rotates along.

**Drawn hatch (point by point or by rectangle)**:
- **Osnap** takes the corners, middles and edges of **slabs** and **roofs** (and of the other drawn
  hatches): the hatch is born exactly on the slab edge.
- **By rectangle with measurements**: click the first corner and **type** — the **X** and **Y** box
  opens (Tab goes from one to the other). The side the rectangle grows to comes from the mouse. It also
  works for the zone by rectangle.
- When selected, the drawn hatch has **grips** on the corners and in the middle of each side (pull to
  change the outline; the small palette of the middle grip inserts a vertex or curves the edge) and
  the **small dots** beside the middle of each side: click so the edge becomes **live** (the edge drawn
  as a full line, in the hatch color).
- **Copy the hatch from**: on the hatch panel, choose a finish from the library (Ceramic 30 x 30,
  Porcelain tile, Grass...) and the hatch copies its pattern, color and piece size.

### Line Types

As in Archicad, a line has a **Line Type**: solid, dashed (2:1, 3:1, 5:2, dotted, axis, HIDDEN...) or **symbol** (Circles,
Squares, X, Arrow, Zigzag, Wavy, Thermal Insulation, Earth, Cobble and others). It applies to line, polyline, rectangle,
circle, ellipse and arc, and comes out the same on screen, sheet, PDF, SVG and DXF.

**Choosing the type:**
1. Select the drawing (or pick the tool, for the next ones).
2. On the Infobox (or the right panel), click the **Line Type** button: it shows the name and the sample.
3. The list with samples opens. Type in **Search Line Types** to filter (e.g. *zig*) and click the type.

**Creating and editing types:** **Options ▸ Element Attributes ▸ Line Types…** (or the **Line Types…** button at the foot of the list).
1. On the left, the list with the sample, the **Name** and the **Type** (Solid, Dashed, Symbol). Click a column header to
   sort; **Search Line Types** filters.
2. Click a type: on the right, **Edit Selected Type**. The Solid Line cannot be edited.
3. **Dashed:** the **black flag** marks the end of the dash and the **white** one, the end of the gap. Drag the flags
   horizontally or type **Dash** and **Gap**. **◀ ▶** move from one dash to the next; **+ Dash** adds another dash and gap
   (dash-dot has two), **− Dash** removes one.
4. **Symbol:** the black flag is the end of the drawing (the **Dash**) and the white one, the space to the next (**Gap**).
   To draw your own symbol:
   - draw the stamp on the plan with lines, polylines, arcs and circles, select it and press **Ctrl+C**;
   - in **Line Types…**, click **New…**, choose **Symbol**, give it a name and **OK**;
   - click **Paste to Pattern**. The drawing's box is centered on the line and starts at 0; the Dash becomes its width.
     (With nothing copied, the current selection is used.)
   - **Copy from Pattern** does the opposite: takes the symbol to paste (**Ctrl+V**) on the plan, edit and paste back.
5. **Scale with plan (Model size)**: the values are model measurements, in the project unit, and the drawing grows and
   shrinks with the scale. **Scale independent (Paper size)**: the values are paper mm, and the drawing keeps its size at
   any scale. Switching converts the values by the plan scale, without changing what you see.
6. **New…** (Dashed or Symbol), **Duplicate**, **Rename** (or type in the **Name** field) and **Delete**. A drawing with a
   deleted line type is drawn solid.
7. **OK** saves the types **in the project** (the file opened on another computer draws the same); **Cancel** undoes
   everything changed in the window. **Ctrl+Z** undoes the OK.

Differences from Archicad: the list has no folders, and the line type applies only to 2D drawing (walls, dimensions and
the rest keep their own lines). The old dashes (*Tracejada* and *Traço e Ponto*, in Model size) stay on the list with the
same look. Factory names follow the Archicad Help; the drawings are ARKITETUS's own.

### Vectorial fills: create and edit (Options ▸ Element Attributes ▸ Fills…)

As in Archicad (*Edit Vectorial Fill* and *Symbol Fill*), a vectorial fill is a **unit** with lines inside that repeats in rows
and columns. The factory ones (Lines at 45°, Brick, Concrete, Grass...) can be changed in the project, and you can create your own.
They go into the pattern list of every fill (walls, slabs, composites, 2D fills, zones) and come out the same on screen, on the
sheet, in PDF, SVG and DXF (the AutoCAD HATCH).

**Create a fill:**
1. **Options ▸ Element Attributes ▸ Fills…**.
2. Click **New…**, type the name and **OK**. The new fill starts with one line in a 3 × 3 mm unit.
3. In **Edit Pattern (the unit)**, draw: **click and click** on the grid for each stroke (two clicks on the same point make a dot).
   The ends always go to the grid. The gray lines around are the neighbor units: they show whether the drawing joins.
4. Click a stroke to pick it (it turns red): drag the end squares to change it, or **Delete stroke** (or the **Delete** key).
   **Clear** removes all. **Esc** gives up the stroke being drawn.
5. **Grid**: from 2 × 2 to 24 × 24 divisions of the unit.
6. **Pattern Unit Size**: **Width** and **Height** in paper mm (the drawing follows). **Rotation**: turns the pattern.
7. The **Preview** shows the repeated fill; **Show Pattern Unit** highlights one unit; **−** and **+** zoom out and in.
8. **OK** saves in the project; **Cancel** undoes everything changed in the window; **Ctrl+Z** undoes the OK.

**Draw the fill on the plan (Paste to Pattern):**
1. Draw the motif on the plan with lines, polylines, arcs and circles. To mark the unit size, draw a **rectangle around
   everything** (it does not become a fill line).
2. Select everything and press **Ctrl+C**.
3. In **Fills…**, pick the fill (or **New…**) and click **Paste to Pattern**. The sizes go to paper by the plan scale, and the
   ends go to the 24-division grid.
4. **Copy from Pattern** does the opposite: it takes the unit (with the rectangle) to paste (**Ctrl+V**) on the plan, edit and
   paste back.

**Change a factory fill:** pick it in the list and edit as above. **Restore Factory** brings back the original drawing and name.
**Duplicate** makes a copy to edit; **Rename** (or the **Name** field) changes the name; **Delete** only works for project and
.pat fills: elements with the deleted fill change to **Lines at 45°**.

Differences from Archicad: solid fills cannot be edited; .pat fills (AutoCAD line families) can only be renamed or deleted; the
pasted motif is converted to lines (arcs and circles become straight pieces on the grid), so the fill comes out the same in the
DXF HATCH; there are no Drafting, Cut and Cover categories (every fill shows in every list).

### Display Order (what stays in front)

As in Archicad (**Edit ▸ Display Order**), overlapping elements are drawn in an order: by default, annotations (texts and
dimensions) in front, then 2D lines, library objects, structures (walls, slabs, columns), fills and zones, and images at the back.
There are 14 **levels**: level 1 is in front of all and 14 behind all; each type starts at its own level (annotation 5, lines 6,
objects 7, structures 8, fills and zones 9, images 10). At the same level, the type decides; for the same type, the order in which
they were drawn.

1. Select the elements (lines, polylines, circles, arcs, rectangles, objects, fills, zones, images, dimensions, texts).
2. **Edit ▸ Display Order** and choose:
   - **Bring to Front**: on top of all others (one level above the frontmost);
   - **Bring Forward**: one level forward;
   - **Send Backward**: one level back;
   - **Send to Back**: behind all others;
   - **Reset Display Order**: back to the type's level.
3. **Ctrl+Z** undoes.

It works on the plan, on the views (the documentation of sections and elevations), on worksheets and on the sheet, and comes out
the same in PDF, SVG and DXF. Example: a floor fill that must stay above an axis line, or an image that must go over a fill.

Difference from Archicad: only 2D elements change level. Walls, slabs, columns, beams and roofs stay together at level 8 (so the
junctions stay clean); to put something behind them, send that something back (level 9 or more). On the sheet, the views
(drawings) always stay at the back; on a section or elevation view, the generated drawing stays at the back.

### AutoCAD hatches (.pat)

AutoCAD hatch patterns (the **.pat** file — the *acadiso.pat* that comes with it, or a manufacturer's) come into
ARKITETUS as **hatch patterns**.

**Step by step:**
1. **Options ▸ AutoCAD hatches (.pat)…** opens the window.
2. Click **⇲ Import .pat…** and choose the file. The list beside it sets the **unit**: leave it on **automatic** (a
   file in inches, like *acad.pat*, is recognized and converted to mm) or choose **mm** or **inches**.
3. Each pattern appears in the window with its **sample**. From then on it is in the **Pattern** list of every hatch —
   wall, slab, roof, composite, 2D hatch — with **(.pat)** in its name (e.g. *ANSI31 (.pat)*). Hatch scale and angle
   work as with the other patterns.
4. **✕** next to a pattern removes it from the project; **⇱ Export .pat** writes the project's patterns to a .pat file.

The patterns are **saved in the project**: the file opened on another computer draws the same, on screen, in the PDF
and in the DXF. Importing a pattern with the same name again replaces the old one. **Ctrl+Z** undoes the import.

### Wall hatch — on the plan and in the section

Each wall has its own hatch, with the same patterns and colors. **It is the same hatch on the plan and
in the section**: change it on a wall, and the section crossing it already comes out with the new
hatch. Select the wall and change it in **Hatch — plan and section**, on the panel; for **new walls**,
the hatch is chosen on the Wall tool panel. With no choice, the wall is solid gray, as it always was.
Switching from Solid to a line pattern, the lines become black (light gray would vanish on white paper).

### Dimension marker: tick, dot or arrow

As in Archicad (the dimension *Marker*), the end of the dimension line, at each measured point, can be:
**Tick (45° stroke)** (the usual), **Filled dot**, **Hollow dot**, **Filled arrow** or **Open arrow**.

1. Select a dimension and open the **Settings** (the button on the Infobox).
2. In the dimension style, choose the **Marker**.
3. Set the size in the field next to it (**Tick**, **Dot** or **Arrow**, in printed mm): tick and arrow by the length, dot by
   the diameter. When you change the marker, the factory size of each comes along (1.2 mm for the dot, 2.5 mm for the arrow).
4. Like the whole style, it applies to every dimension that uses it. With arrows, each piece of the chain has its own (two at a
   middle point). It comes out the same on screen, on the sheet, in PDF, SVG and DXF.

### Text font (and the computer's fonts)

The drawing texts can use any font installed on the computer, and each system uses its own: on Windows, the Windows fonts;
on the Mac, the Mac fonts; on Linux, the Linux fonts. The first click on a **Font** field already brings the list of the
installed fonts (in Edge, Chrome and the installed program; the browser asks for permission once); in a browser that does not
give the list (Firefox, Safari), the common fonts of the system show, and any other installed one is typed by name.

- **The project font:** **Options ▸ Text font…**. Type the font name or pick from the list; the **⌕** button brings the
  **fonts installed on this computer** (in Edge, Chrome and the installed program; the browser asks for permission once).
  The sample shows the lettering. **OK** applies it to every drawing text: texts, dimensions, zone and opening stamps, labels,
  titles and the sheet title block. Empty: the program font (the usual).
- **The font of an element:** in the Settings of the **text**, the **zone** (the stamp), the **label** and the **dimension
  style**, the **Font** field (with the same ⌕). Empty: the project's.
- **Ctrl+Z** undoes.

Where it comes out: on screen, on the sheet, in printing and in SVG, the chosen font; in **DXF/DWG**, the text style with the
font file (for example *times.ttf*), which AutoCAD and ZWCAD find on Windows; in **PDF**, which uses the PDF standard fonts
(without embedding the font), the closest family: **Helvetica** for sans serif, **Times** for serif and **Courier** for
fixed width. A project opened on a computer without the font shows its closest one.

### Texts

1. **Shift+T** key (or the **Text** button, in Documentation).
2. On the right panel, choose the **height** (in printed mm — 2.5 is the normal; titles 5) and the
   **alignment**: left, center, right or **justified** (the four Archicad buttons).
3. Click on the drawing where the text starts. A box opens: type.
   - **Enter** confirms.
   - **Shift+Enter** changes line (multi-line text).
   - **Esc** gives up.
4. The command stays active: click elsewhere for the next text.

**Editing:** with no active command, **double-click** the text — the box opens with the text inside.
Or select it with one click and change it on the right panel: the text, the **height**, the **angle**
(in degrees; 90 stands the text up) and the alignment. Deleting all the content in the box deletes the
text.

**Aligned multi-line text:** left-aligned, every line starts at the same point; right-aligned, every line
ends at the same point — measured with the real letters, on screen, on the sheet, in PDF and SVG (text imported
from another program too).

**Fixed or flexible text block** (as in Archicad), for a long paragraph inside a frame:
1. Select the text and, on the panel, type the **Block width (mm)** (printed mm, like the height). E.g.: 180.
2. The text becomes a **fixed block**: a line longer than the width **wraps by itself at a word**. Empty, the
   block is **flexible**: only the line breaks you typed (Shift+Enter).
3. In **Alignment**, choose **justified**: each line stretches to the edge of the block, except the last one of
   the paragraph — the text becomes a rectangle, like the city hall title block. Without a block width, the
   lines stretch to the longest one.
4. In DXF, justified text comes out left-aligned (with the same lines).

**Moving:** pull the blue grip (the point where the text starts), or use Move, Copy, Rotate and Mirror
as with any object. **Rotating a group of texts** (also on the sheet): each text turns with the group, the
same way, around the point you chose; on the sheet, the typed angle is the screen angle (positive =
counterclockwise), as on the plan. The height is on paper: on the plan at 1:50 or 1:100, the text comes out printed at
the same size. Texts are on the **Texts** layer and on the story where they were written.

### Level dimension (as in Archicad)

The **Level** tool (key **⇧Q**, under **Documentation**) places the **level dimension**: the height of an
element measured from the **ground floor 0** (±0,00, +3,15, -0,45...). It is **recalculated on every
drawing**: if the slab, wall or roof changes, or a story height changes, the value updates by itself.

**On the plan** — the round marker (the circle with two filled quarters and the cross) with the value beside it:
1. Choose **Level** (⇧Q) and, on the panel, the **Text height** and the **Marker diameter** (mm on paper).
2. Click **on the slab**, **on the wall** or **on the roof**: the value is its **top** (on the roof, the top of
   the pitch at that point). Clicking **outside** them, the **story floor** applies. Examples: on the ground
   floor slab, **±0,00**; on the roof plan, on the slab at 3.15 m, **+3,15** — automatically.
3. Select it to change the text height and the diameter; the panel shows what it is attached to (top of the
   slab, wall, roof or the story floor).
   On the **mesh**, the value is that of the **surface at that point** (on a ramp, it changes with the place); the slab and the roof
   above it win the click.
4. The **grip** takes it elsewhere — and it becomes the value of the element there. On the grip palette,
   **Move** (with **Ctrl**, copy). **Del** deletes.

Level dimensions stay on the **Cota Nível** (level dimension) layer: turn it off to remove them all at once. An older project gains this layer
when opened, and its level dimensions (plans, sections and elevations) that were on the dimensions layer move to it.

**In section and elevation** — the triangle with the value above (on the **mesh**, it goes to its **top** on that vertical of the view):
1. Open the section (or elevation) and choose **Level** (⇧Q); on the panel, the **Text height** and the
   **Triangle size** (mm on paper).
2. Click **on the slab**, **on the roof** or **on the wall** cut: the triangle goes to its **top** and stays
   **attached**: if the element goes up or down (or the story height changes), the triangle **moves with it**.
   Near a story **level line**, it attaches to that story floor. In **empty space**, the clicked point's height
   applies.
3. It goes to the **sheet**, the **PDF** and the **SVG** with the section.

### Label and element ID (as in Archicad)

**The element ID** is the name an element carries in the documentation: *Brick Wall 15cm*, *Fiber
Cement Tile i=10%*, *Water Tank 500 liters*, *Ceramic Cladding*. Select the element and type in the
**Element ID** field, just below the Layer, on the right panel. It applies to **wall, door, window,
slab, roof, column, beam, hatch and 2D drawing / block** — with several selected, the ID goes to all of
them. The one of the **finish** (the tile, the texture) is in the **Finishes…** window, in the *Element
ID* field.

**The Label** (⇧N, in *Documentation*) shows this ID with an arrow:

1. **⇧N** (or the *Label* button). Hovering the mouse, the element to be labeled is **highlighted in
   orange**.
2. **Click the element** — the arrow tip is born there.
3. **Click where the text goes** — it is the *knee*: a horizontal stretch (the shoulder) comes out of
   it and the text comes after, on the side you clicked.

**The label follows the ID:** it does not keep the text, it keeps *who* it points to. Change the ID on
the element panel (or on the label's own panel), and all its labels change. An element **without ID**
shows a description: *Wall 15 cm*, *Slab 10 cm*, *Column 30x30*, *Fiber Cement Tile i=10%*, the window
family, the name of the block or finish.

**In the section and elevation** the Label works the same way, and also takes what exists only in the
generated drawing: the cut wall, the slab, the roof, the door and window, the column, the beam — and
the **finish band** (click the bathroom tile and the label shows *Ceramic Cladding*). The section label
stays in the documentation of that section and goes to the sheet along with it.

**Gutter and flashing** (8 Dec 2026): in the section and elevation, the Label clicked on the **gutter** shows the gutter's name, not
the roofing; clicked on the **flashing** (the metal sheet on top of a wall with *Flashing on top*), it shows the flashing's name, not the
wall's. On the plan, the Label clicked on a roof gutter does too. The name comes from the Settings: **Gutter name** (on the roof, next
to the gutter width) and **Flashing name** (on the wall, right below *Flashing on top*), for gutters and flashings of different
materials. Left blank: *Metal gutter* and *Galvanized metal flashing*. The same name goes to the **quantities**, one line per name.

**Text in several lines** (12/09/2026, as in Archicad):

1. With the Arrow, **double-click the label text**: the text box opens there, with its text.
2. **Shift + Enter** breaks the line at the cursor; **Enter** saves; **Esc** cancels.
3. Or, with the label selected, type in the **Label text** field of the panel (Shift + Enter breaks the line).

If you only break the lines of the automatic text, the label **keeps following the ID** (change the ID and the label changes, with the breaks at the same words). Typing another text, it keeps your text. Erase everything to go back to the automatic one. Ctrl+Z undoes.

**The style** (the tool's Info Box, for the next ones; the selected label's panel, for it): **text
height** and **arrow size** in paper mm (the same size at any scale), **text color**, **line and arrow
color**, and the tip: **filled arrow, open arrow, dot, tick or no arrow**. The default is black text
with red line and arrow, as in Archicad.

**Editing afterwards:** click the label text (or line) to select it. On the panel: **Points to** lists
everything at the arrow tip (in the section, the finish and the wall under it) — change it there if the
click took the neighbor; **Element ID** changes the ID of the pointed element. The **grips** move the
arrow tip and the knee; **Move, Copy, Rotate, Mirror** and **Stretch** take the label along; **Del**
deletes. Deleting the **element**, its labels go along (Ctrl+Z brings both back). The label is born on
the **Texts** layer.

### Zones (rooms)

The zone gives a **name and area** to each room, as in Archicad.

1. **Z** key (or the **Zone** button).
2. Click **inside a room** closed by walls — or **inside a rectangle, circle, ellipse or closed
   polyline** of the 2D drawing, or a region that **the drawing lines and the slab outline** close (see
   *Room open on one side*, below). The zone appears painted, with a **stamp** in the middle: the
   generic name ("Room 1") and the area in m². The **space bar** does the same at the cursor point.
3. Click inside the other rooms, one by one. The same outline does not receive two zones.
4. To give the name: press **Esc**, click the stamp (or anywhere inside the room) and type in **Room
   name**, on the right panel — "Living room", "Bedroom 1", "WC".

**Permeable area, garden, projection — zone without walls:** draw the outline with **Rectangle**,
**Circle**, **Ellipse** or **Closed polyline** (in 2D drawing) and apply the zone inside it. That is how
you set up the permeable area required by the city hall: the outline stays in the drawing and the zone
gives the name and m², which enter the area table. The zone stays **tied to that outline** — stretch or
move the rectangle and the area remakes itself.

**Room open on one side — the laundry area, the terrace, the balcony:** a room with walls on only two
or three sides is not a closed outline. The program closes what is missing with **any stroke that is
there**: the **lines, polylines and rectangles** of the 2D drawing — including four loose lines made
with the **Line** command — and the floor **slab outline**. The click just has to fall inside a region
that really closes. If nothing closes, the program **warns** instead of creating a zone cut diagonally:
draw a line on the open side (or make the slab) and click again.

**The slab rules, when it is the smallest.** Between the room of the walls, a 2D outline and what lines
and slabs close, the program always keeps the **smallest** area around the click. That is what makes
the **slab of a balcony** drawn in the middle of the lot become its zone: click inside the slab and the
zone is born with the slab area, not the whole lot. In normal rooms the three detections give the same
result, so nothing changes in what you already drew.

**Text size and color:** with the zone selected, the panel has **Text height (mm)** and **Text color**.
The height is measured **on paper**, like the dimension: 3 mm is the default, and the area line comes
out a bit smaller than the name. On a crowded plan, 2 mm lets the stamp fit in the hallway; on a site
plan sheet, 5 mm makes the room name readable from afar. For the **next** zones, the same fields are on
the Zone tool panel.

**The name on more than one line** (like the Archicad zone stamp):

1. Select the zone (click the stamp) and open **Settings…**.
2. In **Room name**, press **Enter** where the line should break: "Laundry" ↵ "Room". The stamp stays
   centered on the same point.
3. Or choose **Break the name: Automatic (by the room width)**: a name wider than the room breaks by
   itself at the words (a word is never split). New zones are born this way; older ones stay as they
   were until you choose. With the stamp moved outside the room, it does not break.
4. In the **Infobox** the name field is wide and the break shows as **↵**; to add a break while typing
   there, use **Shift+Enter** (Enter alone confirms).

In the area table, the quantities, the room names in sections and the IFC, the name goes on one line.

**Area height and showing the area:** in the zone Settings, **Name height (mm)** and **Area height (mm)**
are separate; with the area height empty it is 5/6 of the name, as always. Unchecking **Show the area**
takes the area off the stamp (the name stays centered); the area stays in the area table and quantities.

**The area follows the walls:** move, stretch or delete a wall and the area is remade. If the room is no
longer closed, or if the 2D outline is deleted, the zone becomes **orphan** — the stamp turns red and
the panel warns — and keeps the last area. The area is the **usable area**: measured by the inner face
of the walls, deducting columns and loose walls in the middle; at doors, the zone closes on the wall
line.

**Integrated room — separating the kitchen from the living room:** when a room has only one zone but
the city hall requires separate areas, use the other two modes of the tool panel, in **How to mark the
zone**:

- **Rectangle — two corners**: click one corner and the opposite one;
- **Polygon — click the corners**: click the corners and close on the first, with the **right button**
  or **Enter**; **Esc** deletes the last one.

In these two modes **osnap works normally** — the corners, middles and faces of the walls attract the
cursor, as with the Slab —, so the boundary between living room and kitchen touches exactly the wall
face. In **Automatic** mode the click stays free, without osnap: there what matters is which room you
clicked inside, and sticking to a wall would make the zone escape the room.

Drawing **inside** a room, the zone comes out **exactly as you drew it** — even in an open area,
without walls on all sides. You can draw across the walls: then the zone is **trimmed by the
surrounding room**. And that keeps the usual promise — **move the wall and the area is remade**,
because the polygon is cut again by the walls at every redraw. The corners of the drawn zone have
**grips**, to adjust the division later. In an L-shaped room, the zone applies to the leg where it was
drawn.

**Stamp:** pull the blue grip to take it out of the middle (in a furnished living room, for example);
the *Stamp back to center* button returns it. **Stamp angle:** on the zone panel — it solves the narrow
hallway, where name and area do not fit horizontally; type 90 and the stamp follows the corridor.
**Color:** on the zone panel, or for the next ones on the tool panel.

**Area table:** with the Zone tool active, the right panel shows all zones, **by story**, with the
subtotal of each story and the **project total**.

Zones are on the **Zones** layer — hide the layer to see the plan without colors and stamps.

### Zone finish legend

![The finish legend in the zone stamp and in the panel: ○ floor, △ wall, □ ceiling, ⬡ baseboard, ◇ threshold.](manual/legenda-acabamentos.jpg?v=b7b430a7)

As in Archicad: each room says what it has on the **floor**, the **wall**, the **ceiling**, the **baseboard**
and the **threshold** — in the zone stamp, below the area, each one is a **symbol with the finish code** inside:

| Symbol | Where |
|---|---|
| ○ circle | floor |
| △ triangle | wall |
| □ square | ceiling |
| ⬡ hexagon | baseboard |
| ◇ diamond | threshold |

1. Create the finishes in the library (**Project → Finishes…** panel). The **code** in the symbol is the
   finish's **Element ID** (for example *P-01*); without it, it is the finish's **number** in the library
   (1, 2, 3…).
2. Select the zone (click the stamp or inside the room). In the panel, under **Finish legend**, choose the
   finish of each part (*— none —* removes it).
3. The **in the legend** check on each line turns the symbol on or off in the stamp — off, it leaves the plan
   but stays in the tables.
4. **Symbol size (mm):** measured on paper, like the text height.
5. Several zones selected: what you choose applies to all of them (what differs between them shows as
   *(several)* and does not change).

**The tables:** **Quantities…** shows two new tables (also in the CSV and on the sheet):

- **Room finishes** — each zone with the area, the perimeter and the code of each part;
- **Finish legend** — what each code is and **how much** of it goes into the building: floor and ceiling in m²
  (the zone area), wall in m² (the perimeter times the story height, minus the door and window openings),
  baseboard in m (the perimeter minus the doors) and threshold in units (one per door on the boundary; a door
  between two rooms counts once), with the rooms where it is.

## Sections, elevations and 3D

The views generated from the model: documenting the section and the elevation, and moving around in 3D.

### Sections

![The section generated from the model — change the plan and the section redraws itself.](manual/corte.jpg?v=e9181844)

![The cross section, with the roof, the gutters and the room names.](manual/corte-transversal.jpg?v=db126b66)

After the two clicks of the line, the section asks where it looks:

- **horizontal** line: **↑** up or **↓** down
- **vertical** line: **←** left or **→** right
- or **click** on the desired side

The arrows of the mark on the plan show the chosen direction, and the generated section shows what is
seen in that direction. To change it later, select the section line: the panel has the two direction
buttons and the view depth. The selected line has **grips**: on the two **ends**, to stretch or shorten
the line in its direction, and in the **middle**, to move the whole line. A line shorter than 50 cm is
refused.

**Pulling the section head does not move the documentation.** The measure along the section starts from a
**fixed point** (where the line started when the section was born), not from the end of the line. So, when
stretching or shortening the line by the grips, the section drawing and everything documented on it
(dimensions, texts, hatches, 2D drawing, labels) stay where they are — only what enters or leaves the line
appears or disappears. *An old section whose documentation already got displaced:* put the head back where it
was when the documentation was made and, on the section panel, click **Align by the current head**.

**The section is the size of the line.** Only what is **between the two ends** of the line enters the
drawing and, behind it, up to the **view depth**. A wall passing beside the end, without crossing the
line, does not appear. To include something, stretch the line by the end grip until it passes over it;
to see farther behind the section, increase the depth on the panel.

**Aligning the head of a section with another one** (1 Dec 2026): select the section, click the end hotspot (the head,
where the marker is) and move the mouse near the vertical (or horizontal) of the other section's head: the **alignment
guide** shows dashed and the point sticks to it; click. The ends of the other sections and elevations also attract in the
osnap. This only applies while working on a section or an elevation (their hotspots, or the Section and Elevation tools):
in other commands, the section lines, which cross the whole project, do not get in the way.

**The section marker (as in Archicad's Section Settings)**: select the section line and choose on the
panel, under **Marker**:
- **Symbol**: *Simple arrow* (the old one), *Circle with the letter and triangle* (Archicad's: the
  filled triangle points where the section looks) or *Filled triangle with the letter*.
- **Head**: on both ends or in the middle.
- **Symbol size (mm)**: measured on paper, it comes out the same at any scale.
- **Line**: continuous or **segmented** (only a stretch at each end, with the length in mm).

What you choose becomes the default for the next sections.

**Room names in the section**: every **zone** the section line crosses shows its **name** in the middle
of the cut stretch, with the text base **resting on the floor** of the story, in bold, with the height
and **text color** of the zone. On the section view panel, **Show the names of cut rooms** turns it on
and off, only in that section.

**A zone that is not a room — the Permeable Area:** it is a zone (for the area table), but its name **does not
appear in sections**. Each zone has, on its panel, **Show the name in sections**: turn it off on those that
are not rooms (garden, projection, sidewalk). The zone named **Área Permeável** comes already off; turn it on
if you want. **The name never disappears** (since 12/09/2026): when the cut stretch is narrower than the text (at 1:100 the text doubles in model
size), the name **breaks at the words** (*Laundry / Area*) and, if the longest word still does not fit, **shrinks down to 60%**. The
lines go up from the floor. Before, the name that did not fit was not written.

**Hole in the wall through the section or the elevation**:
1. Open the section (or elevation) where the wall appears **from the front**.
2. Draw the hole with the 2D tools: **circle**, **rectangle**, **ellipse** or **closed polyline**.
3. Click the wall (it gets selected) and, on the panel, **Cut a hole with a 2D drawing of this view…**
4. Click **inside** the drawing (or press **Space**). The hole goes through the whole thickness of the
   wall, with the shape of the drawing — it appears in the section, the elevations, the 3D and is
   deducted from the masonry in the quantities.

The 2D drawing can be deleted afterwards: the hole stays. **Remove the last hole** (on the wall panel)
undoes it.

- **It also works on the curved wall**: the hole goes through the curve **in the direction you were
  looking** in the view (like a drill pushed from the front). Moving, rotating or mirroring the wall takes
  the hole along.
- The faces of the holed wall come out **smooth**, on the elevation, in the section and in 3D: without the
  top-to-bottom strokes that appeared at the ends of the circle, and without the "comb" of lines inside
  the round hole.

### Elevations, as in Archicad

An **Elevation** is a viewpoint with a **line** and a **marker** on the plan, like a section. The project already comes
with **four**: **South, North, East and West elevation**, with the markers around the building. You can **select, edit
and delete** them like any element, and create as many as you want. While nobody touches one of the four, its line
follows the building by itself and the view shows the whole building from outside.

**Step by step — creating an elevation:**
1. **Viewpoint ▸ Elevation** (key [[⇧F]]). In the tool settings, choose the **Horizontal range** (Infinite or Limited).
2. Click the **two ends** of the line on the plan.
3. The **Eye cursor** appears: click on the **side** the elevation looks at (or use the arrow keys). With a **Limited**
   range, this click also sets the **limit line**.
4. The elevation goes into **Elevations** in the Navigator. **Double-click** its name, or the marker on the plan, to open
   the view.

**The hotspots** — click the elevation (the marker or the line): the blue points appear. Click a point, then the
destination:
- the **ends of the line** stretch the line along its direction;
- the **middle of the line** moves the line;
- the point **behind the symbol** moves the **marker with its text**. It stays where you put it, even if the line changes
  later;
- the **text** point moves **only the text**; the symbol stays;
- with a Limited range, the **limit line** point changes how far the elevation sees.

**The settings** (**⚙ Settings…** or the bar at the top):
- **Reference ID** and **Name**: the number on the marker and the name in the Navigator and the view title (in the
  Navigator, **F2** also renames);
- **Show on stories**: all, or just one;
- **Looking at**: changes the side;
- **Horizontal range**: **Infinite** shows everything behind the line, as long as it isn't hidden; **Limited** shows only
  what is between the line and the limit line (the **Depth**);
- **Marker**: the top text, the size in paper mm, **Print the marker on sheets**, and the buttons that return the marker
  to the line and the text to the symbol.

**How the view is cropped:** it only goes as far as the **ends of the line**. If part of the building is missing, stretch
the line. If the line crosses the building, it appears **cut**, as in a section.

**Deleting:** select and press **Del** (or **Del** on the name in the Navigator). **Ctrl+Z** brings it back. The line and
the region are on screen only: they don't print on sheets. The marker prints if **Print the marker on sheets** is on: it
comes on in new elevations and off in the four factory ones, so the sheets you already have don't change. The marker, the
line and the region follow the sections' layer.

### Documenting the section and the elevation

![The elevation: the openings, the levels and any 2D drawing you add.](manual/fachada.jpg?v=de760275)

The tab of a **section** or an **elevation** opens the view **on the same canvas as the plan** — it is
no longer a locked drawing. The drawing generated from the model (cut walls with hatch, what is seen,
the level marks) is the **background**: it remakes itself when you change the plan. On top of it you
document, and what you draw stays kept **in that view**.

**What applies here:** **Dimension**, **Text**, **Hatch** and the **2D drawing** (line, polyline,
rectangle, circle, ellipse, arc), with **osnap** on the ends, middles and lines of the generated
drawing, **guide lines**, **zoom and pan**, **grips**, **Move/Copy/Rotate/Mirror**, **Del** and
**Ctrl+Z**. Choosing a design tool (Wall, Opening, Slab…) goes back to the plan, because that is where
the model is drawn.

**The dimension that follows the project:** when dimensioning, the cursor sticks to the **model
heights** — floor and ceiling of each story, **sill** and **lintel** of each opening, base and top of
wall, slab and ridge (the osnap mark is a stroke with a cross). The dimension tied to these heights
**remakes itself with the project**: change the ceiling height from 2.80 to 3.00 on the plan, and the
section dimension measures 3.00 by itself. **The same applies to openings**: the dimension tied to the
sill or lintel of a window follows **that** window — change its height, sill or width on the plan, or
change the type, and the section dimension already comes out with the new value, without dimensioning
again. Two equal windows on different walls are not confused: the one **under the point you clicked**
in the section wins. A freely clicked point stays where it was put.

**Where this appears:** on screen, in the **sheet viewport** (together with the level marks) and in
the **PDF** — it is the same drawing.

**The scale** of the view is the project's **section scale** (the **Scale** selector on the bottom bar, with the section open): it
defines the size of texts, dimensions and hatches on paper, and the pens get thinner by themselves from
1:25 to 1:200.

Each section and each elevation keeps its own documentation; it is saved with the project and does not
mix with the plan.

### Level lines in the section and elevation

Each story can mark its level in the section and elevation, as in Archicad: a **thin dashed line**
across the drawing and, on the right, the **level** (`±0,00`, `+2,80`, `-0,15`) with the **story
name** below.

To turn it on or off: open **Stories**, at the top, and use the **Section** column — one tick per
story, like Archicad's Story Settings. Unchecked, that level disappears from sections and elevations;
the drawing changes in nothing else.

The name that appears is the one of the **Name** column of the same window, in capitals — rename it
there (for example "GROUND FLOOR", "ROOF") and the section follows.

**Offsetting the name** (8 Dec 2026, like Revit's elbow and the staggered Grid head): when two stories are very close (the
Foundation 30 cm below the Ground floor), the names overlap. To move one away:

**Pulling the names sideways** (since 10 Dec 2026): the same hotspot, dragged to the **right** or left, takes the names of **all** levels of that view together (aligned), and the dashed line goes to them; dragged up or down, it is still that name's offset. Ctrl+Z undoes. **Every level line that is on appears**, also above or below the drawing (before, without the Grid, a level above the roof was left out).

1. Open the section or elevation with the **Arrow**.
2. Move the mouse near the level line: the blue **hotspot** appears at its end, on the name side.
3. **Drag** the point up or down (or click it, move the mouse and click again). The name goes with it and the line makes the offset:
   a 45° segment and a straight one up to the name. **Esc** cancels.
4. To undo, bring the point back near the line (the offset disappears) or press **Ctrl+Z**.

The offset belongs to each section and elevation and comes out the same on the sheet, in PDF, SVG and DXF.

### Selecting in the section and elevation

In the section and elevation, the generated drawing **can also be clicked**. Press **Esc** and click a
cut wall, a slab, a roof, a column, a beam or a **door or window**: it turns **blue** and the right
panel opens its properties, the same as on the plan.

- **It is the same element as on the plan**, not a copy: changing the wall thickness, the width,
  height or sill of the window there changes it in the whole project, in a single **Ctrl+Z** step.
- **Tab** goes to what is **behind** — the order is from nearest to the observer to farthest, and what
  was cut comes first.
- You can select even what belongs to **another story** and appears in that section (the program says
  which story it is) and edit from there, without changing story.
- **Del** deletes the element **from the project** — it belongs to the story, not to the view drawing.
  The program warns, and Ctrl+Z brings it back.
- A layer turned off or locked is not selectable, as on the plan.
- What is **not** done in the view yet: **moving** and pulling **grips**. That is still plan work.

### Details (the enlarged region that follows the project)

![The tab of detail D-01 at 1:20: the background is the project drawing inside the region (dashed), and the panel with the scale and the origin.](manual/detalhe.jpg?v=eafb64b6)

The **detail** is a piece of a **plan**, **section** or **elevation** enlarged at its own scale (1:10, 1:5...)
to dimension and document — like Archicad's Detail tool.

1. On the plan, section or elevation, key [[⇧W]] (**Detail** button, in Documentation). In the panel, the
   **name** (*D-01*, *D-02*... comes by itself) and the **scale**.
2. Click the **two corners** of the region and then where the **marker** goes (the circle with the name, tied to
   the region).
3. The detail gets its own **tab** (with ◎). Open it from the tab — or with a **double click** on the marker.
4. In the tab, the background is the project drawing inside the region, at the detail scale. **Dimension, write,
   add hatches and 2D drawing** over it: it is the documentation of the detail, at its scale (the bottom bar
   shows *Detail scale*).
5. For the sheet: in the **View map**, the detail appears like any view.

> [!IMPORTANT]
> The detail **updates by itself**: the background is the model drawing, live. Changed the wall, the slab, the
> opening inside the region — the detail shows the new one, on screen, on the sheet and in the PDF.

In the detail panel: **Go to the origin**, **Fit**, the **title** and the **scale**. From the plan only the construction elements come in (walls,
openings, slabs, stairs...); the plan's dimensions and texts stay out — the detail's documentation is made on it.

**The marker at the origin — change the region, move the circle, delete:**

1. In the plan, section or elevation of origin, with **no command** ([[Esc]]), click the **edge** of the region or the detail **circle**. It turns blue, with the **grips**.
2. Drag the grip of a **corner** or of the **middle of a side**: the region grows or shrinks (the opposite side stays) and the detail background changes along.
3. Drag the **circle** grip: the marker goes somewhere else (the line to the region is redone). In the grip's small palette, **Move the whole element** carries the region and the circle together.
4. In the panel, **Circle (radius)** and **Text** shrink or enlarge the marker (in paper mm: 3 to 10 mm the circle, 1.8 to 5 mm the text). The next detail is born the same size.
5. [[Delete]] deletes the detail: the marker, the tab, its documentation and its view on the sheets. [[Ctrl+Z]] undoes.

Double-clicking the circle (or **Open the detail** in the panel) opens its tab.

**Dimensioning and labeling inside the detail:** the **osnap** catches the ends, midpoints and lines of the background drawing (the section, elevation or plan of origin), and the dimension can lock to the **model heights** (floor, ceiling, sill, head...), as in the section. The **Label** ([[⇧N]]) clicks the element of the background — the wall, the slab, the opening — and shows its **element ID**.

> [!TIP]
> A dimension locked to a height **follows the project**: change the height of the wall, the parapet, the slab or the floor height and the dimension of the detail (and of the section) goes along. The wall under a **parapet** side rises to it — the dimension at the top of that wall follows the larger of the two. Click **on the cut element** (the osnap at its end): at equal heights, the dimension locks to the wall cut there, not to the one in the background. **Old** dimensions (before 10/30) left loose at the top of a wall under a parapet lock to it by themselves when the project is opened.

**On the sheet**, the scale of each view goes from **1:1 to 1:500** (the detail at 1:5 or 1:10, the site plan at 1:500). Choosing a detail in the **View map**, its scale comes already selected.

### Marquee and F5: only one area in 3D (as in Archicad)

1. Click **Marquee** (<kbd>⇧X</kbd>), at the top of the toolbox.
2. In **Stories**, choose **All Stories** (the **thick** outline: it takes the area on every story) or **Single Story** (the thin outline: only the active story).
3. In **Geometry**, choose **Rectangle** (two clicks) or **Rotated rectangle** (three clicks: the slanted base and the width).
4. Click the corners on the plan.
5. Press <kbd>F5</kbd>: 3D opens showing **only the area**, cut at the outline. The tab now says *3D / Marquee, All Stories*.
6. To go back: **Show All in 3D**, in the notice over the 3D view, or in **View ▸ 3D View Elements**.

With the Marquee in place, <kbd>Ctrl</kbd>+<kbd>A</kbd> selects everything with any part inside it. <kbd>Esc</kbd> clears the selection and then the Marquee; drawing another one replaces the previous one; changing tools does not remove it.

With **selected elements**, <kbd>F5</kbd> shows **only them**, even with the Marquee on screen: the selection rules, as in Archicad.

> [!NOTA]
> In the browser, <kbd>F5</kbd> used to reload the page. In ARKITETUS it is this command; to reload, use <kbd>Ctrl</kbd>+<kbd>R</kbd>.

### Quick Selection (as in Archicad)

Off, only a click on the **outline** selects: the middle of a wall, column or beam picks nothing. It helps when one element lies over another.

It decides whether the **Arrow** tool's click takes the element by any part or only by its outline. It comes **on**.

**Turning it on and off:** with the **Arrow** active (<kbd>Esc</kbd>), click the **magnet** button in the Infobox, right after the tool name. Lit means on. The same command is in **Edit ▸ Quick Selection**. The program remembers your choice.

- **On:** click any part of the element: the middle of a slab, zone, hatch, column or text. With the mouse still, the cursor shows a **magnet**.
- **Off:** click the **outline** or the reference line (the cursor shows a **green check mark**). On a text, click a **corner**. A click on the surface does not select: it starts the selection window. It is the way to take a wall lying over a slab or a zone without taking the slab or zone. With a double-click, a text only opens for editing by its corner.

A click right next to the edge, within a few pixels, also picks the element, in both states: you don't have to hit the line or click inside it.

**Inverting for one click only:**

1. With the Arrow active, hold <kbd>Space</kbd>. The magnet button shows the inverted state, and the top bar confirms it.
2. Click the element (<kbd>Shift</kbd> adds to the selection).
3. Release <kbd>Space</kbd>. The previous state returns.

With another tool, <kbd>Shift</kbd> + <kbd>Space</kbd> + click goes back to the Arrow and selects.

It works on the plan, section, elevation, sheet and in 3D, where the outline is the element's **edge**. On a sheet, an inserted view is taken by any part of its frame; the rule applies to what is drawn on the sheet. <kbd>Tab</kbd>, over several elements, goes only through those the click would take.

> [!NOTE]
> Since in ARKITETUS **Space + drag** pans the view, it keeps panning: only a still click inverts Quick Selection. Space in the Zone, Slab and Roof tools is still the magic wand.

### 3D Cutaway (as in Archicad)

**Cut surface:** where the Cutting Plane passes, the surface shows **black**. In the 3D view, under **Cut Surface Display**: **Custom** uses the color you choose; **Use Element Attributes** paints each element in its material's color.

**Cutting Planes** cut the model in the 3D view, to show the interior. They are saved in the project and in saved views; they change neither the model nor the documentation sections. Up to **9 planes** apply at a time.

**Creating:**

1. Turn on **3D Cutaway** in the top bar (or in **View ▸ 3D View Elements**). Orange **tabs** appear on the 4 sides of the window, in 3D and on the plan.
2. **Drag a tab inward**: the plane comes in from the tab's side and the model is cut live, with the cut surface capped. The plane stops before hiding the whole model.
3. Click **Finish** (or **Cancel**, or <kbd>Esc</kbd>). During the drag the tabs become **trash cans**: dropping on them gives up.

**Moving (offsetting) an existing plane.** The **3D Cutaway** button must be on.

1. In **3D**, hover over the plane's **edge**: it turns **blue**, the cursor changes and the top bar confirms. On the **plan**, with no command active (<kbd>Esc</kbd>), hover over the plane's dashed **line**.
2. **Drag** it into place. You can also do as in Archicad: **click** the edge, move the mouse and **click** again.
3. In 3D, click **Finish**. On the plan, the plane stays where you placed it.

**Deleting a plane.** Choose one of these ways:

- Grab the plane by its edge: the tabs become red **trash cans**. Take it to one of them and release.
- **Right-click** the edge (or line) ▸ **Delete Cutting Plane**.
- To remove all: **View ▸ 3D View Elements ▸ Delete All Cutting Planes**, or right-click a tab.

**Rotating and reversing:** **right-clicking** the edge also offers **Rotate Cutting Plane**, **Reverse Cutting Plane Direction**, **Show Cutting Planes** and **Create Custom Cutting Plane**.

> [!NOTE]
> The planes from the top and bottom tabs are horizontal and have no line on the plan: edit them in 3D. Turning off the **3D Cutaway** button shows the whole model without deleting the planes.

**Custom Plane:** three points on the model, in 3D; on the plan, two points for the line and a third for the side that stays visible.

**From a section:** in the panel of the selected section, **Create a Cutting Plane Here** puts a plane on the same line. The two stay independent.


**The finished plane is transparent** (since 11/19/2026): after **Finish**, the plane has no fill, only its orange border, so it doesn't
hide what is below the cut. To offset, move or drag it to the trash can, hover over the **border**: it lights up in blue. While the plane
is being edited (before Finish), the fill stays, so you can see where it cuts.

### 3D view (orbiting, perspectives and the image for photorealism)

![The realistic 3D view, with the sky and the finish textures.](manual/vista-3d.jpg?v=afdc7827)

![The saved perspective of the living room and kitchen, with the furniture.](manual/3d-sala.jpg?v=333db821)

![The courtyard, with the openings and the grass.](manual/3d-patio.jpg?v=50ba746f)

![The garage, with the glass folding door open to the living room.](manual/3d-garagem.jpg?v=dcd97960)

![The ESTRUTURA layer combination: the walls in Wireframe, with the columns, beams and slabs showing.](manual/3d-estrutura.jpg?v=239d4c09)

The **3D** tab, right after the *Floor plan*, shows the whole project in three dimensions — the same
walls, slabs, roofs, columns, beams, doors and windows of the section, with the **finishes** on the
faces (the tile up to 1.50 m, the paint above, the texture outside), the roof **tile**, the transparent
**glass** and the **sun shadow**. Change something on the plan, and the 3D is already right.

**Elements with holes and openings**: the wall with a hole (round, rectangular, cutting the edge; **straight or curved**), the wall
with a door or window, the slab and the roof with holes come out with a **smooth face** from any angle —
head-on or from a sharp side angle, selected (the blue) or not. Inside, the program builds the element in
pieces around the hole, but it removes from the mesh the faces hidden between one piece and the next and
"stitches" the front face (no cracks); only the real faces show: the front, the back and the hole outline.

**Measuring in 3D**: on the panel, **Measure distance** and two **clicks** on the model — the orange
ruler appears over the 3D and the panel shows the distance, the ΔX, the ΔY and the ΔZ. With **Snap to
corners (osnap)**, the point goes to the corner nearest to the clicked face; off, it stays where you
clicked. Dragging still orbits. **Esc** (or the button again) ends.

**With the mouse:**

| Gesture | Does |
|---|---|
| drag | **orbits** around the center |
| right button, middle button or **Shift**+drag | **moves** the view (pan) |
| wheel | **zooms toward** the point under the cursor |
| double click on a wall, the roof... | puts the **orbit center** there |
| **F** | frames the whole project |
| **click** (without dragging) on an element | **selects** it: it turns blue and the panel shows its properties |
| **Shift**+click | adds the element to the selection (or removes it) |
| click on the sky or **Esc** | clears the selection and the panel goes back to the view options |

**Editing from the 3D.** Click a wall, door, window, slab, roof, column or beam. The right panel becomes
the element's, the same as on the plan: the wall height, the window width and sill, the roof slope and
sides, the finishes, the layer, the ID... The 3D is remade on the spot. It also applies to elements of
**another story** (the roof of the upper story, for example), without changing story. **Del** deletes
the selected one and **Ctrl+Z** undoes, as on the plan. The selection blue does not come out in the
saved image or in Render with AI. When entering the 3D tab with something selected on the plan, the panel
stays the view's: it only changes when you click an element in the 3D.

**The right panel:**

- **Style** — *Realistic* (textures and shadow), *Colors* (plain) or *White model* (everything white,
  with the edges, like a paper model).
- **Sun shadows**, **Edge lines**, **Terrain** (the grass) and **Show up to** a story (the upper ones
  disappear — you can see the ground floor inside). The **edges** come out black and crisp, as in Archicad (since 17 Nov 2026).
- **Terrain level (m)** — the grass height relative to the ground floor (0.00). **Empty = automatic**:
  just below the floor and the lowest floor slab of the ground floor — the lowered sidewalk appears.
  Type a value (−0.30 lowers the grass; +0.20 raises it, like a landfill) or use **▼ 10 cm** /
  **▲ 10 cm**. Clearing the field goes back to automatic.
- **Sun** — the **direction** (north, northeast, east...) and the **altitude** above the horizon, by
  dragging.
- **Camera** — the **lens** (24 mm is the architecture wide angle; 35 to 50 mm, the natural view), the
  **eye height** and **Straight verticals**: the 2-point perspective of architectural photography, with
  the wall edges standing straight. **Pedestrian view** puts the eye 1.60 m above the floor, looking
  horizontally.

**Exporting the 3D model:** in **File ▸ Export ▸ The 3D model in OBJ / STL / GLB**: **OBJ** (with the MTL of the colors, in a .zip;
in meters, Y up — Blender, SketchUp, renderers), **STL** (binary, in millimeters — 3D printing) and **GLB** (glTF, in
meters, with the colors and textures — Sketchfab, web viewers). The house goes with the furniture, as in the view (*Show
up to* applies; the terrain doesn't go). (The buttons that were on the 3D panel were removed on 11/11: the menu does the same.)

**Esc in 3D** clears the selection and ends whatever is in progress (measure, move, paint, the Hand), but **does not go back to the
plan**: for that, the **Floor plan** tab.

**Walk — going inside the house to place the cameras:**

1. In the 3D panel, click **Walk (go inside the house)**.
2. **Double-click the floor** of the room (or the top of a piece of furniture): the observer goes there, **1.60 m**
   above that floor, looking the same way. If the roof is in the way, choose the floor in **Show up to**.
3. **Drag** to **look around** (the eye stays put). The **wheel** and **W/S** (or ↑/↓) walk; **A/D** step
   sideways; **← →** turn; **PageUp/PageDown** go up and down. With **Shift**, bigger steps.
4. Found the angle: **Save this perspective**. **Esc** (or the button again) leaves Walk.

**Perspectives.** **Save this perspective** keeps the current camera in the project, with a name. On
the list: **Go** returns to it, **Record** replaces it with the current camera, **✕** deletes; the name
is typed there. You can also position the camera **on the plan**, as in Archicad: the **Perspective**
tool (⇧K, in *Documentation*), one click where the observer is and another where they look — the camera
is born 1.60 m above the floor, with straight verticals, and the 3D view opens on it. Cameras appear on
the plan in purple (only on screen, they do not go to the sheet).

**The perspective in the View Map** (like plans and sections, with the View Settings):
1. In the perspectives list, click the **blue eye** on its row. (For new ones: tick **also in the View
   Map** under **＋ Save this perspective**; the box is remembered on this computer. In the Navigator,
   right-click on the perspective ▸ **Save Current View…** does the same.)
2. The **Save View** window opens: the **Name** comes By Project Map (the perspective's), the **Layer
   Combination**, the **Graphic Override** and, in **3D Only**, the **3D Style** (Realistic, Standard, White
   model, Wireframe; as in Archicad, the style is saved with the view).
3. **Create**: the view goes into the **View Map**, with the blue camera icon. **Double-clicking** it opens
   3D with its camera, layers, override, 3D Cutaways and style.

The view stays **linked** to the perspective: rename the perspective and the view name follows; the
perspective's **Record** also takes the new camera to the view. If the perspective is deleted, the view
stays, with the camera and the last name.

**The 3D view on the sheet** (the view saved in the View Map):
1. Open the sheet (Layout Book) and, in the **View Map**, **drag** the 3D view onto the sheet — or select it
   and click **Place on sheet**, or choose *3D view — name* in the panel's **View** selector and **Insert on sheet**.
2. It comes in at **180 × 101.3 mm** (16:9), with the image from its camera, in its **layers**, **3D Cutaways**
   and **3D Style**, and the title with the name (no scale: a perspective has no scale).
3. Selected, the frame's **blue squares** change the size (the image is redone in the new proportion); or type
   the frame **Width** and **Height** in the panel. The layer combination is changed in the sheet list.
4. If the project, the camera (the perspective's **Record**) or the style changes, the image is redone by
   itself, **in the background** (the sheet opens right away with the previous image; the first time, with *Calculating…*,
   and the new one comes in by itself). On screen it is 150 dpi; in the **PDF** and the **SVG** (as an image), 300 dpi; in
   **DXF/DWG** only the frame.

**The image.** Choose the **resolution** (Full HD, 2K, 4K, A4 at 300 dpi, or the screen size) and
**Save image (PNG)**: the screen framing comes out, in high resolution, ready to take to a photorealistic
rendering tool.

### AI Render: your fal.ai account

**Render with AI** and **Humanized Plan with AI** use **fal.ai**, a **paid service from another company**. Each user has their **own**
account, their own key and their own credits. It works the same in the installed program (Windows, Mac and Linux) and in the browser.

> **Who is responsible:** the account, the key, the credits and the spending on fal.ai are **yours**. ARKITETUS does not sell, charge for,
> manage or refund credits; billing questions are settled with fal.ai. Everything else in ARKITETUS works without that account.

**1. Create the account**

1. Open https://fal.ai/login.
2. Sign in with your **Google** or **GitHub** account.
3. Always use the same way to sign in. Done: the **Dashboard** opens.

**2. Buy credits**

1. Open https://fal.ai/dashboard/billing.
2. Add credits (**Add credits** or **Top up**). Payment is in **US dollars**: the page shows the amounts and the payment methods accepted.
3. Start small. US$ 10 gives about 66 images in 2K. Purchased credits are **valid for 365 days**.
4. If the page offers automatic top-up, leave it **off**: that way you never spend more than you bought.

**3. Create the key**

1. Open https://fal.ai/dashboard/keys and click **Create Key** (or **Add key**).
2. Give it a name, for example **ARKITETUS**, and choose the **API** permission (it is enough).
3. **Copy the key right away**: it is shown **only once**. If you lose it, create another and delete the old one.

**4. Put the key in ARKITETUS**

1. In 3D, click **Render with AI…** (or **View ▸ Humanized Plan with AI…**).
2. Click the gear, **Set up service…**.
3. Paste it in **Your service key** and click **Save**. **fal.ai** appears with the green dot.
4. In the browser, keep **Remember the key in this browser** checked only on your own computer. Unchecked, it is gone when you close the tab.

**5. Generate and follow the spending**

1. Before generating, the window shows the expected cost, below the **Generate** button.
2. The actual spending and the balance are in the fal.ai dashboard (**Usage & Billing**).

| What | Approximate price on fal.ai (December 2026) |
|---|---|
| 1 image in 1K or 2K (Nano Banana Pro) | US$ 0.15 |
| 1 image in 4K (Nano Banana Pro) | US$ 0.30 |
| 1 video of 5 seconds (Kling) | US$ 0.56 |

The prices are set by fal.ai and may change: check their website.

**Take care of the key:** whoever has your key spends your credits. Do not send it by e-mail or message, or leave it on a computer that is not
yours. If in doubt, delete it at https://fal.ai/dashboard/keys and create another. To remove it from the program:
**Set up service… ▸ Delete the key**.

**If an error appears:**

| Message | What to do |
|---|---|
| **fal.ai refused the key** | the key was copied incompletely, deleted or expired: paste it again or create another |
| **No credit in your fal.ai account** | buy credits at fal.ai/dashboard/billing |
| **fal.ai did not let this key use the model** | create a key with the **API** permission, without limiting the models |
| **No connection to fal.ai** | check the internet and whether the company network blocks fal.ai |

### Render with AI

A realistic image of the 3D view, made by AI, tied to the project geometry: the camera and everything modeled stay as they are; the AI
only changes the materials, the light and the empty surroundings. (The old Save AI package button was removed on 11/11: Render with AI
does the whole path.)

1. In **3D**, set the camera: the image comes out of that framing. It comes out in one of the AI proportions (16:9, 3:2, 4:3, 5:4, 1:1,
   21:9 and the upright ones), the closest to the 3D window, and the view goes to the AI already in that proportion: with another one, the
   AI changed the framing to fit. If the 3D window is wider than the proportion, the lens opens a little, and everything the screen shows
   from side to side stays in the image (a bit of sky and ground is left over, which the AI fills in).
2. Click **Render with AI…** (in the 3D view panel or in **View ▸ Render with AI…**).
3. Choose the **Style** (the time of day): Sunny day, Late afternoon, **Dusk** (the "blue hour" right after sunset: the one of architecture
   photos with the lights on), Night, Overcast or Interior.
   - **Lights on**: click the places that should be lit: **Garage**, **Slabs and eaves**, **Entrance** (door and pedestrian gate), **Facade
     wall lights**, **Garden** and **Interior lit** (the windows). The AI places a fixture in each chosen place. On a Sunny day the fixtures
     barely show (the note says so): to see them, use Late afternoon, Dusk or Night.
4. Check the **Project description** (the program writes it: stories, roof, facade materials, gate, windows, lawn). You can edit it;
   **Back to the automatic description** undoes it.
5. In **What else you want in the image**, write anything, in your own language (e.g. a yellow ipê tree on the left, a car in the garage).
   The program builds the request in English for the AI by itself (the architecture as designed, the materials as the real ones, the time
   of day, the lights, the photography) and sends your text along, in quotes.
6. **Add the surroundings**: vegetation, sky, sidewalk and street.
7. There is no Fidelity any more (removed on 12 Nov 2026): the **camera**, the framing and **everything modeled** (walls, low walls, slabs, roofs,
   columns, beams, gates, doors, windows and openings, steps, sidewalk, curb, street and lawn) always stay as they are. The AI only changes
   the **materials** (as the real ones, in the same colors and patterns: stone becomes stone, glass reflects), the **light** of the chosen
   time and the **empty surroundings** (the sky and the ground beyond what was modeled become the neighborhood: houses, walls, trees and
   gardens, never in front of the building). The photo quality is the same in every style.
8. **Model**: **Nano Banana Pro** (recommended, the default) or **Nano Banana 2.1** (newer and cheaper). In the real test of 13 Nov, with
   the same facades, 2.1 changed the camera (made the photo more frontal) in 3 of 5 images; Pro kept it. The note under the buttons says so;
   use 2.1 for drafts and check in **Compare**. The choice also applies to **Retouch** and is saved in the browser.
9. **Variations**: 1 to 4 images at once (each one is charged; the window starts with 1). **Quality**: **1K** (draft), **2K** (default) or
   **4K**. Under **Generate** the cost of the chosen model appears: Pro, about US$ 0.15 per image at 1K and 2K and US$ 0.30 at 4K; 2.1,
   about US$ 0.05, 0.07 and 0.14.
10. The first time, check the **privacy notice**: the view image leaves the computer and goes to the AI service.
11. **Generate**. The images go into the **gallery**, grouped by the saved perspective where the camera was (or "Free view"). Click a
    thumbnail to see it large; **Compare** shows the 3D view and the image side by side, with a divider you drag (click or drag on the
    stage); **Download (PNG)** or **Delete**. The gallery is kept in this browser, per project.
12. **The framing notice.** Each new image is checked against the view: the program compares the edges of both (the material may change;
    the line of the wall, the slab and the opening may not). If they do not match, the top of the stage shows: **This image may have changed
    the camera or the volumes of the project**. Check it in **Compare** and, if it changed, click **Generate** again: the AI does not always
    obey, and each attempt is charged.

**Quality reference** (so every image comes out with the quality of the photo you liked best):
1. In the gallery, click the image you liked best (vegetation, asphalt, sidewalk, neighboring houses and sky as in a real photo) and, at
   the top of the stage, click **Use as reference**. Or, in the **Quality reference** card, click **Choose an image from the computer…** and
   pick the photo.
2. The photo shows in the card. From then on, **every new image** (any style, any project) goes to the AI along with it, as the model of
   the **photo quality**: the AI copies the realism of the vegetation, street, sidewalk, neighborhood and sky, but **not** its building,
   framing or time of day (the building and the camera come from your project; the time, from the chosen Style). The price does not change.
3. It is kept in this browser, for all projects. **Remove the reference** (in the card) or clicking **Use as reference** again turns it off.

**If an error shows up:** **ARKITETUS stopped answering the Render** means the program froze: close and open ARKITETUS again
(the project and the gallery are still saved). **The connection dropped during the request**: try again. The program
writes each error, with the time, to the `servidor.log` file in the `.arkitetus` folder of your user (on Windows, `C:\Users\<you>\.arkitetus`).

**Video** (a short video, 5 to 15 seconds, from an image in the gallery):
1. With the image on the stage, click **Video**. The panel opens under the bar.
2. **Model**: **Kling O3 Pro** (recommended: the most faithful to the project, 1080p, gentle movement) or **Seedance 2.0** (cinematic,
   wide movement, 720p or 1080p; in the 13 Nov test it invented a passage beside the garage and changed a window: check before showing).
3. **Duration**: 5, 8, 10 or 15 seconds.
4. **Camera movement**: Orbit to the right or left, Move in, Move out, Rise (crane), Side tracking or Still camera (only light and leaves move).
5. **Final image (optional)**: another image from the gallery. The camera goes from the stage image to it, and the AI has little room to
   invent: the most faithful way to move the camera. First generate the image of the other position, with the same style and the same
   quality reference. With a Final image, Movement is turned off.
6. In **Anything else you want in the video**, type what you want (e.g. the lights turning on).
7. Next to **Generate the video** the **estimated cost** appears: price per second × duration. Kling O3 Pro: US$ 0.112 per second (5 s,
   about US$ 0.56). Seedance 2.0: US$ 0.30 per second at 720p and US$ 0.68 at 1080p (5 s at 720p, about US$ 1.52).
8. **Generate the video**: it takes 1 to 5 minutes. The video goes into the gallery (thumbnail with ▶), in the image's group, and plays on
   the stage. **Download (MP4)** saves the file; **Delete** removes it from the gallery.

**Upscale** (only make the image bigger, without changing anything in it):
1. With the image on the stage, click **Upscale**.
2. Choose **Upscale 2×** (twice the width and height) or **Upscale to 4K** (2160 px on the short side). Each button shows the new size in
   pixels and the cost (less than 2 US cents).
3. The upscaled image goes into the gallery as a **new version** ("Upscaled 2×" in the title), and the previous one stays; **Compare**
   shows both. **Download (JPG)** saves the upscaled one (in JPG, because in PNG it would exceed 20 MB). An image that is already 4K is not
   upscaled to 4K.

**Retouch** (fix parts of a generated image, from 3D or from the computer): you scribble over each element with a color and say what to do
with it; the AI finds the whole element under the scribble and changes only it.
1. With the image on the stage, click **Retouch**.
2. Choose a **color** in the bar (green, blue, red, yellow, orange, purple) and make a **stroke with the Brush** over the element: no need
   to outline it, just pass over the gate, the window, the slab.
3. In that color's field (it shows with its name), write what to do: "paint the gate black".
4. For another element, choose **another color**, scribble and write ("close the opening with a wall"). Each color is one element and one request.
   - **Eraser** erases the stroke (any color); **Size** changes the thickness; **Clear the mark** erases all colors.
   - **Polygon** (click the corners and close on the first point or with a double click; **Backspace** removes the last point, **Esc** gives
     up) and **Rectangle** mark the **exact area**: the AI does not look for the element, it uses the area as it is.
5. (Optional) **See what the AI understood**: the AI (SAM 2) shows, in a lighter color, the element it recognized under each stroke. If it
   took too much or too little, scribble again (or use the Polygon).
6. (Optional) The field below applies **to the whole image** ("cloudy day"). **With no mark at all**, only it applies, to the whole image.
7. **Apply the retouch**. The program sends the image with the colored areas and one line per color in a single call to the editing model
   (Nano Banana Pro, in 2K) and takes the result **only inside each element**: the rest of the image stays the same. If a color did not change, FLUX
   Fill redoes exactly that area.
8. The result goes into the gallery as a **new version**, in the same group, and **Compare** opens with the before and after. You can retouch
   the new version again as many times as you want. Each step is charged on fal.ai: recognizing each color costs little; the edit, like one image.

**Replace a finish with a reference material** (since 04/12/2026: put the brick from a photo in place of the green wall, stone on the wall,
wood on the gate):
1. With the image on the stage, click **Retouch**, choose a **color** and mark the surface (a stroke with the Brush, or the exact area with the
   **Polygon**: on a wall in perspective, four clicks on the corners).
2. On the color's line, click **Material…** and choose the **photo of the material** (PNG, JPG or WEBP: a photo of a brick wall, a stone, a
   deck). Or drag the image onto the line. The thumbnail and the name appear on the line; the **✕** removes the material.
3. The color's text becomes **optional**: write only a detail, if you want ("laid horizontally", "thin joints").
4. **Apply the retouch**. The material photo goes with the marked image to the editing model (Nano Banana Pro), which applies **only the
   material** (the units, color, texture and joints) to the marked surface, following the perspective and light of the scene; the objects in the
   material photo (furniture, the TV, lamps) do not come along. Outside the marked area, nothing changes.
   - You can use a different material for each color (up to six), and mix them with colors that only have text, in the same retouch.
   - In the gallery, the new version says which material was used ("Green: material brick").
   - The material photo is reduced to 1024 px before it leaves the computer; it is not kept in the gallery or in the project.

**An image from the computer** (a screenshot from another program, a photo of the model): in **Source**, choose **Image from the computer**,
click the dashed area and pick the image (PNG, JPG or WEBP), or drag the file onto it or onto the stage. In **What the image is**, describe
it (optional: modern two-story house, garage gate...). The rest is the same: style, surroundings, variations and **Generate**. In
the gallery it goes to the **Image: file name** group, and **Compare** shows the original image as the before. The image is **trimmed at
the center** to the closest AI proportion (1555 × 825 becomes 1467 × 825, in 16:9), and the card says so: with another proportion, the AI
changed the framing.

**Humanized plan** (the floor plan becomes a colored presentation plan seen from above: real floors, textured furniture, garden, pool
and wall shadows):
1. Open **View ▸ Humanized Plan with AI…** (or, in the Render window, under **What to generate**, click **Humanized plan**). The window
   opens without leaving the plan.
2. Under **Origin**, choose:
   - **Project plan**: the plan of the story on screen, with the furniture, zones, texts and dimensions. For another story, change the
     story on the top bar. The zone names appear under **Rooms** and go to the AI, so it chooses each floor (wood in the bedroom, porcelain
     in the living room, ceramic in the bathroom).
   - **Image from the computer**: click the dashed area and choose the plan image (PNG, JPG or WEBP), or drag the file onto it or onto the
     stage. If the image is small (under 1,400 px), the card warns you: the AI can't read the texts and dimensions well; use the plan
     exported in high resolution.
3. Choose the **Style**: **Realistic** (real textures and soft shadows, like a real estate brochure), **Watercolor** (hand painted, like a
   presentation sketch) or **Soft colors** (light flat colors, almost no shadow).
4. In **What else you want in the plan**, write anything (e.g.: people in the living room, a white car in the garage).
5. **Paint the garden, pool and sidewalk**: the open areas of the plot get grass, plants and trees seen from above, water in the pool and
   paving on the sidewalk.
6. **Keep the exact linework** (on): the lines of the original plan (walls, doors with their arcs, windows, texts and dimensions) go **on
   top** of the AI painting, so the AI can't change a wall, a text or a dimension. From the project plan, the linework goes without the
   furniture, zone colors and hatches (the AI paints those); from an image, only what is nearly black (the image's light hatches and
   colors don't stain the painting). Off, only the AI image remains.
7. **Model**, **Variations** and **Quality** as for the photo (Nano Banana Pro, about US$ 0.15 per image in 2K and US$ 0.30 in 4K).
8. **Generate**. The **whole** plan is sent: instead of cropping the edges, the program extends the sheet in white to the nearest AI
   proportion (a 509 × 878 plan goes on a 9:16 sheet). The image enters the gallery in the **Humanized plan: story name** group (or file
   name), and **Compare** shows the original plan as the before. **Retouch**, **Upscale** and **Download** work as for the photo.

**Full screen (since 11/20/2026):** the **⛶** button on the window's title bar (or a double-click on the bar) makes the Render window fill the
whole browser; again, it goes back. Outside full screen, the **lower-right corner** resizes the window, and the image follows.

**Set up service…** saves **your fal.ai key** (the step by step is in *AI Render: your fal.ai account*). In the installed program, it stays only on
the computer; in the browser, only in that browser. It does not go into the project, and **must never be pasted into chats or e-mails**.

**Providers:** **Test** (installed program only) does not use the internet or spend credit (it returns the view image itself), to get to know the window; **fal.ai**
really generates and charges your fal.ai account; check the spending in fal.ai ▸ Usage. Rendering uses **Nano Banana Pro** (Google's image
model, Gemini 3 Pro Image): it turns the 3D view into a photo keeping the architecture, and it came out best in the test with a real project
(11/11/2026), compared with FLUX Kontext Pro (the previous one), FLUX.2 Pro and Seedream 4.5. It adds an invisible watermark (SynthID) that
does not show in the image. **Upscale** uses **SeedVR2**, which only enlarges the image. The view goes to the AI without the black edge
lines (the AI copied the stroke as if it were part of the building).

**The account, the credits and the key:** see *AI Render: your fal.ai account*. They are the responsibility of each user.

**The slab edge in 3D.** The face of the slab thickness follows, by itself, the finish of the outer wall
just below — the paint or texture of the facade continues on it, without that concrete strip around the
house. For something else on an edge, see *The edge (the face of the thickness)*, in **Slabs**.

**The color of finishes in 3D.** In the **Finishes…** window, the **Color in the 3D view** field gives
the color of the paint, the tile or the stone; the texture comes from the finish **type** (paint,
texture, cladding, floor, stone) and the piece size from the hatch scale (3 = 30 cm).

> The 3D view uses **WebGL2**, which current Chrome, Edge, Firefox and Safari have. In a browser
> without it, the program warns and the rest keeps working.

### Stair: Turn Type and spiral

**Steps on the landing (Turn Type).** On an L or U stair, the turn landing can be flat or split into steps.

1. Select the stair (click it with the Arrow).
2. Click again, now **on the landing**. The **Turn Type** palette opens, with the drawings:
   - L: **Flat landing** or **2 steps: diagonal** (from the inner corner to the outer corner);
   - U: **Flat landing**, **2 steps: in the middle**, **3 steps: the middle and the corner of the 1st flight**, **3 steps: both corners**, **3 steps: the middle and the corner of the 2nd flight**, **4 steps: both corners and the middle** or **3 steps: square**.
3. Click the drawing you want. The stair changes at once, and the palette stays open to compare.
4. In **The extra steps come from**, choose **the 1st flight**, **the 2nd flight** or **both flights**. The total number of risers does not change: the steps the landing gains come out of the chosen flight.
5. **Esc** closes the palette.

The same is in the stair Settings: **Turn Type** and **Extra steps come from**.

**Stair with three flights.** Three flights and two turns: the stair around a well, the Z-shaped one, the zigzag, or the one that comes back and still turns to the side.

1. Choose the **Stair** tool (key **U**) and open the **Settings…**.
2. In **Shape**, choose **Three flights**.
3. In **1st turn** and **2nd turn**, choose the angle of each: **90° (L-shaped)**, where the next flight goes off to the side, or **180° (U-shaped)**, where it comes back beside the previous one. With 180°, the **Gap** between the flights appears.
4. In **Side of the 1st turn** and **Side of the 2nd turn**, choose left or right (as you walk).
5. In the **Turn Type** of each turn, keep the landing flat or divide it into steps. One turn can be flat and the other not.
6. In **Treads in the 1st flight** and **Treads in the 2nd flight**, type how many steps go in each; the rest stays in the 3rd. Empty, the flights are even. The total of risers comes from the height difference, as with the others.
7. **OK**, click the middle of the first step and then the direction of the first flight.
8. To change a landing's turn later: select the stair and click **that landing**; the palette opens with its drawings.

Everything that works on the L- and U-shaped stairs works here: the four structures, the guardrails on both sides, flights that curve and offset, the landing in the middle of a flight and the hotspots. Dragging the entrance or the exit of a landing with **redistribute**, the steps move only between its two neighboring flights. If one flight passes over another with less than 2.10 m clear, the Settings warn you. The **Ramp** also has the Three flights shape.

**3 steps: square** (180° turn): a square step at each corner and, in the middle, one as wide as the **Gap**, with straight cuts instead of the fan. With a gap under 25 cm, it becomes the tread width.

**Spiral stair.** In **Shape**, choose **Spiral**. The steps turn around a center, all equal, with Blondel's tread measured on the walking line (in the middle of the width).

1. With the **Stair** tool, choose **Spiral** and click the origin and the direction of the first step, as with the others.
2. In Settings, choose the **Turn** (left, counterclockwise; right, clockwise) and the **Inner radius**, the empty middle.
3. The tip shows how many degrees the stair turns around the center and the outer diameter.

The railing, the section, the 3D, the plan and the quantities follow the turn. The spiral stair has only the origin hotspot: curving, offsetting and stretching the flight do not apply.

> [!NOTE]
> Differences from Archicad: the Turn Type has the drawings of the steps on the landing, not the "Winder" with its own calculation; the spiral stair has no central post (the inner radius stays empty).

**The structure with steps on the landing and on the spiral.** On **Monolithic (inclined slab)**, the slab runs under the landing steps as it runs under the flight's: no gap between one step and the next, and the underside is a smooth surface, shaded without each step's edges. On **With a central beam (herringbone)**, the beam is **one piece**, continuous and smooth: it runs along the walking line, under the middle of the steps, through the flights, around the landing turn (flat or with steps) and along the spiral's curve, touching the underside of each tread.

### Niche: the hole with a depth

The hole in a wall, slab or roof can go through (**Through**) or have a depth (**Niche**).

1. Pick the element as for a hole: the slab or the roof, on the plan; the wall, in a section or elevation where it shows head-on. A wall **cut** by the section line, or seen **edge-on**, offers neither the hole nor the niche; nor do the slab and the roof in sections and elevations (they are holed on the plan).
2. On the panel, in **Holes**, check **Niche** and type the **Depth**.
3. On the slab and the roof, choose **From**: **top** (a recess) or **bottom** (a cove). On the wall, the niche is on the face the view shows.
4. Click **Cut…** and then inside the 2D outline, as with the usual hole.

On a 30 cm wall, a 25 cm niche leaves 5 cm behind. If the depth goes past the thickness, the hole goes through, and the notice says so. The niche shows in the 3D, the section and the face finish; the back face stays whole.

**Editing after it is made.** Select the wall, the slab or the roof: in **Holes**, the list shows each hole on a row, in the order it was made, with its number and size.

1. Move the mouse over the row: the hole lights up in orange on the drawing (on the plan, for the slab and the roof; in the open view, for the wall).
2. On each row, switch **Through** or **Niche**, type the **Depth** and choose **from the top** or **from the bottom** (slab and roof) or the **left face** or **right face** (wall, walking from its start to its end).
3. The row's **✕** removes only that hole. Each hole changes on its own; the others stay as they were.

The depth goes from zero to the element's thickness; to go all the way, use **Through**.

### Navigating in 3D (as in SketchUp and IngeTrazo)

The 3D view turns around the **point under the cursor**, and that point stays still on screen. A small dot marks the pivot while you orbit.

| Gesture | What it does |
|---|---|
| **Middle button** (or left) and drag | Orbits around the point under the cursor |
| **Shift** + drag, or **right button** | Pans: the grabbed point follows the cursor |
| **Wheel** | Zooms to or from the point under the cursor; gets within 3 cm of a piece without going through it |
| **Double click** | Sets the orbit center at the clicked point |
| **H** / **O** | Hand: the left button now pans; **O** goes back to orbit |
| **F** | Fits the whole model, with a smooth transition |

**Bar over the view:** Iso, Top, Front, Right, Back and Left go to the standard view, with a transition. **Perspective / Parallel** switches the projection; in parallel, a piece has the same size near or far. The same is in **View ▸ Standard Views**, **Parallel Projection** and **3D View Styles**. In the model, the axes are red (x), green (y) and blue (z), strong on the positive side; turn them off with **Axes** in the panel. **The view options go in the project:** the style (Realistic, Standard, White model, Wireframe), shadows, edges, axes, Terrain, the sun, "up to story", the image resolution and, on the plan, the **Automatic view / Floor plan / Roof** choice are written to the file when you save. Opened on another computer, the project looks the same. Changing one of them leaves the project with unsaved changes (the • by the name). An old file, without them, opens with the last choices made on this computer.

**Styles:** **Realistic** (textures and shadow), **Default** (colors and edges), white **Model** and **Wireframe** (on white, with doors and windows as on the sheet; what is far away fades).

**The image:** as in SketchUp, a face keeps its material's color and only changes tone with its direction; the background is light, and the ground does not show, except for the grass if you turn on **Terrain**. The shadow falls on an invisible ground.

**View cube:** in the corner, it turns with the camera. Click a face to go to its view; drag on it to orbit.

#### Editing directly in 3D

Click an element: its hot spots appear. **The blue square** stretches or carries (as on plan), at the top of the piece. **The orange triangle** raises and lowers the height of a wall or column. **M** (or the **Move** button on the bar) turns on Move: drag to carry the selection. **Shift** locks to the axis, dragging goes in 1 cm steps, a blue outline shows where the piece will go, and **Esc** cancels. Ctrl+Z undoes.

#### Snapping and typed distance, in 3D

While editing in 3D the cursor snaps to the **endpoints** and **midpoints** of the edges (a green and a light-blue dot). So the end of a wall lands exactly on the corner of another element.

1. Select the element in 3D with a click.
2. Drag a hot spot close to the target corner. When the dot appears, release. With **Ctrl** held, snapping is off.
3. To type the distance: **click and release** the hot spot, or press **M** and click the element. The element stays attached to the mouse.
4. Move the mouse in the right direction, **type the distance** and press **Enter**. **Esc** cancels.

#### Quality while moving

The program measures the frame time while the camera moves. On a weak graphics card, the image is drawn smaller and without smoothing during the movement, so it stays fluid. When the camera stops, the image returns to full quality. There is nothing to set.

#### The 3D lines

Edges are 1 pixel wide and smoothed. What is inside another solid (a column inside a wall, a slab entering a wall) does not show, near or far. From far away, the small lines of the window frame fade out gradually, so the window does not become a black blot.

In the **Wireframe** style, the lines seen from the front are dark, and those behind an element are very light: you can read the shape and still see through it.

An element on a **Wireframe layer** is picked by its **edge**, as in Archicad. Away from the edges, the click passes through and picks what is behind. The **door**, **window** and **gate** of a wall in Wireframe are picked by their own lines and, with **Quick Selection** on, also by their inside (the glass, the leaf): click inside the opening and it is selected, with its Settings and hotspots. The wall is still picked by its edges.

### Pick Up and Inject Parameters (the eyedropper and the syringe)

As in Archicad, pick up all the properties of an element in the project and use them on the next one you draw, or pass them to one already drawn. It works for wall, slab, roof, column, beam, stair, railing, door and window, hatch, text, zone, level mark, label and grid. The position and the name of the element never pass.

**To draw like an existing element:**

1. Hold **Alt** and click the element to copy from, with or without an active command. The cursor becomes an eyedropper.
2. The program recognizes what it is, wall, slab, roof, column, beam, line, text or anything else, and **activates its command**.
3. Draw: the new one takes the thickness, height, composite, surfaces and layer of the one picked.

After picking up, you can still change any value in the Infobox. In 3D, the program returns to the plan, where the element is drawn.

**Door, window and gate:** picking up an opening chooses its type in the Opening tool, and the next ones of that type come with the picked-up sizes and settings. If you then choose **another type** in the tool list, the new one is of the chosen type, with its own sizes (since 02/12/2026; before, the picked-up opening was inserted in place of any chosen type).

**To apply to elements already drawn:**

1. Pick up the model with **Alt** + click.
2. Hold **Ctrl + Alt** and click each element that will receive them, as many as you want. The cursor becomes a syringe.

Between elements of the same type, everything passes; line, polyline, circle, ellipse and arc count as the same type. Between different types, only the layer and the hatch. The properties of a door pass only to another door, and those of a window to another window. Each application is one Ctrl+Z step.

There are also the two buttons at the start of the **Infobox**, and **Edit ▸ Pick Up Parameters** and **Inject Parameters**. The eyedropper applies to the next click. The syringe stays on until **Esc**, or until you click the button again. It works on plan, in 3D, on sheets and in views.

### The Grid Tool (as in Archicad)

The Grid is the axis line with a marker, the "bubble", at each end. It numbers the axes of walls and columns.

**To create:**

1. **Documentation ▸ Grid** (key [[⇧E]]).
2. In **Automatic naming**, the default is **By direction**: **horizontal** lines get **numbers** (1, 2, 3...) and **vertical** ones get
   **letters** (the first vertical is **A**, then B, C, D...), each sequence on its own. A slanted line follows its dominant direction. You
   can also choose a single sequence for all: 1, 2, 3 or A, B, C (or a, b, c; or I, II, III). If you wish, set a **Prefix** and **Suffix**,
   or type a **Custom name** just for the next one.
3. Click the **two ends** of the line. The name comes next in the sequence (the preview already shows the name for the mouse direction).

A new grid is always created on the **Grid** layer (Layers ▸ *Layer for new elements*). An older project gets this layer when opened, and
the grids that had stayed on the General layer move to it once; those on a chosen layer stay where they are.

**To edit with the hot spots** (select the grid with a click):

- **On the edge of the marker**: lengthens or shortens the line, keeping its direction. **The heads line up**, as with section lines:
  bring the end near the level (or plumb) of another grid's head and the guide line appears and the point snaps to it. It also works while
  drawing a new grid, even before the project has any walls.
- **On the elbow**, the square on the line, near the marker: **staggers**. The marker moves sideways together with a piece of the line, and a slanted piece joins them. This is what fits the bubbles when two are too close. Back near the line, the stagger is gone.
- **In the middle**: moves the whole line.

**To set** (Infobox or **Settings…**, with the grid selected):

- **Name**: what is written in the bubble, any text.
- **Bubble size** and **Text size**, in mm of paper.
- **Marker** at each end: on or off.
- **Grid line**: **Segmented** (the axis dash), **Full** or **Hidden** (only the pieces next to the bubbles).
- **Color**, **Layer** and **Show on floor** (all, or just one).
- **Show in 3D view**: the grid appears in 3D, as a line only.

In **sections** and **elevations**, the grid appears by itself: the vertical line, with the bubble on top, where it crosses the section. In elevation, those running along the view direction. It comes out the same on screen, on the sheet, in PDF, DXF and SVG.

### Solid Element Operations (as in Archicad)

An element (the **Target**) changes shape because of another (the **Operator**). For example, a wall is cut by a stair. The link stays alive: if the Operator changes, the Target follows. The Operator does not change, and it may even be on a hidden layer, where it still cuts.

**Step by step:**

1. **Modeling ▸ Connect ▸ Solid Element Operations…** The palette stays open while you work.
2. Select the Target, the wall, and click **Get Target Elements**.
3. Select the Operator, the stair, and click **Get Operator Elements**.
4. Choose the operation and click **Execute**.

**The operations:**

- **Subtraction**: removes from the Target what the Operator occupies.
- **Subtraction with upward extrusion**: also removes everything above the Operator, up to the top of the Target. This is the one that cuts a wall under a stair.
- **Subtraction with downward extrusion**: also removes everything below the Operator, down to the base of the Target.
- **Intersection**: only the common part remains.
- **Addition**: the shape of the Operator becomes part of the Target.

The new shape appears in 3D, in sections, elevations, IFC and quantities. The **plan does not change**, as in Archicad.

Under **Maintain Operations**, in the same palette, select an element to see its links. The **✕** deletes the link.

Valid as Target and as Operator: wall, slab, roof, column, beam, stair and railing. **Trim Elements to Roof** now also accepts columns and beams.

### The Mesh Tool (as in Archicad)

A Mesh is a surface defined by the **elevations of its points**, interpolated between them: the terrain, the lawn, the sidewalk, the street, the ramp. The top, side and bottom materials are chosen separately.

**To create:**

1. **Modeling ▸ Mesh** (key [[⇧Y]]).
2. In **Geometry method**, choose:
   - **Polygonal**: click the corners and click the first one to close.
   - **Rectangular**: two opposite corners.
   - **Rotated Rectangular**: two clicks on the first side, and the third gives the width.
   - **Regular Sloped Mesh**: two opposite corners and, in the dialog, the **Divisions** and the **Elevation** of three corners. The fourth comes from their plane.
3. Inside a closed room, the **space bar** also works: the mesh takes its outline.

**To set** (Infobox, panel or **Settings…**):

- **Height**: how far it goes below the Reference Plane. If a point falls below that, the base goes down with it, so the solid never turns inside out.
- **Offset**: the height of the Reference Plane, measured from the floor.
- **Construction method**: **Surface Only**, **Surface with Skirt** (top and sides) or **Solid Body** (closed).
- **3D appearance**: **All Ridges Sharp** (folds visible), **User-Defined Ridges Sharp** (smooth, creased only on the ridges you drew) or **All Ridges Smooth**.
- **Top, side and bottom surface**: grass, soil, asphalt, sidewalk, curb, ramp, the project's finishes, textures or a color. With the mesh selected, it is the **Surface ▾** button in the Infobox.
- **Favorites**: Grass - Terrain, Grass - Permeable Area, Grass - Sidewalk Planter, Sidewalk - Public, Sidewalk - Curb Ramp, Curb, Ramp - Vehicles and Street - Asphalt. One click applies the materials and the height.
- **Surface hatch (on plan)**: check **Show the surface hatch** in Settings and choose the pattern, as with the slab: grass, sidewalk, asphalt. It comes out on plan, on sheets, in PDF, DXF and SVG, under the walls.
- **Ridges** (on plan and in 3D): **Show All Ridges** (the lines joining points of different elevations), **Show User-Defined Ridges** (only those you drew; the default) or **Hide the Ridges** (outline only: the face stays smooth, on plan and in 3D).
- **Hatch in section**.

**To curve a side:**

1. Select the mesh.
2. Click the hot spot in the **middle of the side**.
3. In the little palette, click **Curve the edge**, the last button.
4. Click where the arc passes.

The elevation runs along the arc, from one corner to the other. To make it straight again, curve it once more with the point on the straight line.
- In Settings, the **Mesh points** table lists the elevation of each point, to type directly. The area and volume also appear there.

**To elevate a point, on plan:**

1. Select the mesh with a click: each point shows its elevation.
2. Click the hot spot of the corner or point. In the little palette, click **Elevate**.
3. In the **Mesh Point Height** dialog, type the elevation and click **OK**. It can be measured from the **Reference Plane** or from **Project Zero**.

The elevation of a point does not change its neighbors. **Apply to All** puts all points at the same elevation, and **Delete the point** removes it from the mesh.

**To elevate a point, in 3D:**

1. Click the mesh to select it.
2. Click the hot spot, which sits at its height. In the palette, click **Elevate Z**.
3. Move the mouse up or down: the yellow line, the rubber bands to the neighbors and the **Elevation** tag appear. Click to confirm, or **type the elevation** and press **Enter**. **Esc** cancels.

In the same palette, **Move** carries the point across the plan and **Elevation…** opens the dialog. Dragging the hot spot also moves it: the point snaps to corners.

**To add points:**

- **One point:** select the mesh and click **Add point** in the right panel. Then click on the mesh, on plan or in 3D. The point is born on the surface.
- **A line or polygon:** with the mesh selected, activate the **Mesh** tool and draw inside it. End the line with the right button or the **C** key, or close the polygon at the first point. In the **New Mesh Points** dialog, choose:
  - **No Surface Fit**: the points stay at the elevation you type.
  - **Fit to User Ridges**: the points stay on the current surface.
  - **Fit to All Ridges**: also on the surface, and it does not change at all.

The points enter as a **ridge**, a line that always shows. Points outside the outline do not enter.

**To create a hole:** with the mesh selected and the Mesh tool on, draw a closed polygon entirely inside it. In the dialog, check **Create Hole**.

**Cut with a 2D outline** (since 04/12/2026, as in the slab and roof): draw the hole with the 2D tools (circle, rectangle, ellipse or closed polyline), entirely inside the mesh; select the mesh and, in the right panel, click **Cut with a 2D outline…**; move the cursor inside the drawing and click (or press Space). The hole edge stays on the surface. The list of holes appears in the same panel: **✕** removes one (**Remove the last** removes the last). The 2D drawing can be deleted afterwards: the hole stays.

Move, Copy, Rotate, Mirror, Stretch, Layers, the eyedropper and Solid Element Operations work on the mesh. It appears in 3D, in sections, elevations, on sheets, in PDF, DXF and SVG. On plan, the outline and the ridges show.

### Surface Override (as in Archicad)

Gives each face of an element a material, without changing the element: wall (both faces and the ends), slab and roof (top, bottom and edges), column and beam (sides, top and bottom). It applies to 3D.

**From the Infobox:** select the element and click **Surface ▾**. In each row, choose a **Finish**, an **Image fill** or a color (the small square beside it). The lists bring those of **Options ▸ Finishes and Image fills…** (create, change and delete them there); the ready-made materials (grass, asphalt, concrete…) are the **program** finishes, at the end of the group. **Same as the element** removes the override. **Linked** makes all faces use the same material. The same is in the **Settings** window.

**Surface Painter (the bucket):** in the 3D view, with nothing selected, choose the **Material** in the panel (or **Chosen color** and the color beside it) and click **Paint one face**. The next click in 3D paints only that face and leaves, as in Archicad. **Esc** cancels. It works on walls, slabs, roofs, columns, beams and also on **Objects** (imported models and furniture): on an object, a click paints the face and **Shift + click** paints every face of that material; only that placed object changes. **As the element** removes the paint.

**Replace the end using adjacent walls** (walls only): the end face of the wall takes the material of the neighbor's face in the same plane.

**The end on its own** (since 02/12/2026, like Archicad's "Override using Adjacent Walls"): with the End set to **As the element**, the end of a wall that touches the plane of another wall's face takes the material of that face (its Surface Override or its finishes, at the same heights): at the corner of two brick walls, the brick wraps the corner, without the grey strip. With its own material on the End, that one wins, unless **Replace the end using adjacent walls** is checked.

**In elevations and sections** (since 02/12/2026): wall faces with a Surface Override appear in the views with the chosen material (the image fill, the color), over the finishes of that face. How they appear (with the images, color only or nothing) is chosen in each section and elevation: see **Uncut Elements**, below. On slabs, columns, beams and roofs the override still applies only in 3D.

**Every finish list has the image fills** (since 02/12/2026): the slab edge, the face finish bands, the stair, the ramp, the zone and the legend list the **Finishes**, the **program** finishes and the **Image fills** (yours, such as "Madeira - ANISIO", and the program's). Choosing an image fill creates (or reuses) the finish "Texture – name" with it, shown in 3D and in the views.

### Uncut Elements: technical or presentation view (as in Archicad)

In sections and elevations, the seen faces (those the line does not cut) with a finish or Surface Override can appear in three ways, as in Archicad's **Section Settings ▸ Model Appearance**:

1. Select the section line or the elevation marker in the plan (or click the view tab) and open the **Settings** (Ctrl+T).
2. In **Model Appearance**, choose **Uncut Elements**:
   - **Surface – Texture Fill** (the default): the image fills (brick, wood) and the colors. This is the **presentation** view.
   - **Surface – Color**: each finish in its color (the image average), without the images.
   - **None**: the **technical** drawing, lines only.
3. **Surface – Fill Foreground in View** (checked): the strokes of the vector fills (ceramic, porcelain tile) on top, in any of the three. Uncheck to remove them.
4. **OK**. The view, the sheet, the PDF and the SVG change together; each section and elevation keeps its own (a technical section and a presentation elevation in the same project).

**Difference from Archicad:** the shaded modes and the Uniform Pen do not exist yet.

### SKETCH — free modeling of furniture

**Which story:** with more than one story in the project, clicking **SKETCH** asks which one is the reference. The window lists the stories, with the walls and furniture pieces of each one. The plan of that story lies on the ground, and what you draw is stored on it: it appears on its plan, in 3D, in sections and on the sheet. Only that story's furniture appears and can be edited in SKETCH; to change, use **Reference story** in the panel, without leaving. If a story's elevation changes, its furniture moves with it.

**SKETCH is only for modeling** (since 18 Nov 2026): a model from a file (.skp, OBJ, STL, GLB) no longer goes into it; it becomes an
**Object** (see **Bringing in a 3D model**, below). What was already in the SKETCH of older projects stays there.

**Picking furniture outside SKETCH** (since 18 Nov 2026): every SKETCH group or component can also be selected in **3D**, in **sections**
and in **elevations**: click it (it turns blue). The panel offers **Edit in SKETCH** (opens the SKETCH tab with it selected, to move,
rotate, copy or change the material) and **Delete** (or the **Delete** key).

![The SKETCH tab: the translucent house as a reference and the tool bar to model inside it.](manual/sketch.jpg?v=4ff86b02)

The **SKETCH** tab (next to **3D**) is the **free modeling** board, the SketchUp way: for the sink counter, the
cabinet, the kitchen island. You draw lines in space; the **closed loop becomes a face**; **Push/Pull** pulls
the face and gives it volume. The **project shows as a reference** — the kitchen walls are there, and their
corners attract the cursor.

**Navigating:**

| Gesture | What it does |
|---|---|
| **middle** button dragging | orbits |
| **Shift** + middle button, or the **right** button | pans |
| **wheel** | zooms toward the point under the cursor |
| **F** | frames the sketch and the project |
| **Orbit** (O) and **Hand** (H) | the same with the left button (for the trackpad) |

**The axes** leave the project's 0,0 only to the **positive** sides: the **red** (x) to the east of the plan, the
**green** (y) to the north and the **blue** (z) up.

**Inference** — the cursor snaps and tells where it is:

| Marker | Means |
|---|---|
| **green** dot — *Endpoint* | the end of an edge (of the sketch or of the project) |
| **cyan** dot — *Midpoint* | the middle of an edge |
| **red** square — *On edge* | on an edge |
| **blue** diamond — *On face* / *On project* | on a sketch face, or on a wall, a slab of the project |
| **red**, **green** or **blue** line — *On axis* | while drawing, aligned with the x, y or z axis from the last point |

To **lock the axis**: **→** (red), **←** (green), **↑** (blue) — again, or **↓**, unlocks. Or hold **Shift**
when the line is on the axis.

**Drawing a counter (step by step):**

1. Open the **SKETCH** tab. If the project already has walls, they show translucent.
2. **R** (Rectangle): click a corner on the ground — preferably the wall **endpoint** (green) — and the
   opposite corner. Or, after the first click, **type** `0,60;2,40` (in the project unit) and **Enter**.
3. **P** (Push/Pull): click the rectangle, raise the mouse and click — or **type** `0,90` and **Enter**. The
   0.90 m box is ready.
4. For the **top** with a 2 cm overhang: **R** again on the box top face and **P** up.
5. Pull the **top** of a box and it **stretches** (gets taller). With **Ctrl** on the first Push/Pull click,
   it creates a **new** volume on top and keeps the dividing face.
6. **Up to another face, precisely:** after clicking the face, move the mouse over a **parallel** face (the top
   of another piece): the distance snaps to its plane and **At the face** appears. Click and the face stops there.
7. A face that **cannot go past** a point (the bottom of the box; the bottom of a recess that is partly in a
   step) **stops at the limit** and **At the limit** appears. At the exact limit, what was left with zero height
   **closes**: the recess disappears and the face joins its neighbour.
8. **Double-click** a face with Push/Pull: it moves the **same distance** as the last time.

> [!TIP]
> A rectangle drawn **on** a face and pulled **out** becomes a **boss**; pushed **in**, a **recess** (the niche,
> the carved handle). Touching the border, its side continues the box side and, pushed in, it **notches** the side
> face (without leaving a face stuck to it).

**The tools** are in the left bar, with each one's key next to the name. The **little arrow ‹** at the top of
the bar **collapses** it to the left: only the **icons** remain (hover to see the name and the key); the
**›** opens it again, with the names. The program remembers the choice. The header at the top shows only the step
of the current tool and the keys that are not on the bar (Shift, Ctrl, Delete, G, the arrows and navigation).


| Tool | Key | How to use |
|---|---|---|
| **Select** | Space | click the face or the edge; **Shift** adds; **double-click** takes the **whole object** (everything connected to the face or edge); **Delete** erases |
| **Line** | L | click point by point (or type the length and Enter); it ends when it closes a face, or on **Esc** |
| **Rectangle** | R | two corners; on the ground, or **on the face** the first click landed on (even standing) |
| **Circle** | C | the center and the radius (or type the radius) |
| **Push/Pull** | P | click the face and the distance (or type it); the mouse on a parallel face goes **up to the face**; stops at the limit (the bottom); **double-click** repeats the last distance |
| **Eraser** | E | click the edges: they go with their faces (the circle goes whole); the line between two faces of the same plane, when erased, joins them; **dragging**, the edges the mouse passes over turn red and go together on release |
| **Move** | M | the base point and the destination; a tap on **Ctrl** copies (the **+** at the cursor) — also before the base point |
| **Rotate** | Q | the center, the start and the end (or the degrees) |
| **Paint Bucket** | B | click the face or the group, with the color of the panel; on what is **selected**, it paints the whole selection at once |
| **Component** / **Group** | G / Ctrl+G | the selection becomes a component / group; **double-click** opens, **Esc** closes |
| **Tape Measure** | T | click an edge and move away: the dashed **guide line** parallel to it is born (or type the distance); from a point, it measures and leaves a guide point |
| **Chamfer** | J | click the corner edge and type the size: the corner is cut at 45° |
| **Fillet** | K | click the edge and type the radius: the corner comes out rounded (smooth) — also the whole edge of a hole or a cylinder, and the end where two lines meet |
| **Follow Me** (sweep) | S | with the path (the lines) selected, click the profile face: it runs along the path |

**Ctrl+Z** and **Ctrl+Y** undo and redo as in the rest of the program. The sketch is saved in the project (in
the same file).

**The project reference** (on the panel): **Plan** — the outline of the story walls, on the ground (the
default: you can step into the room and draw; the corners attract the cursor) —, **3D** (the project
translucent) or **None**.

**The circle** is **one curve**: one click of the **eraser** erases it whole, and selection takes it whole.
Pulled by Push/Pull, the side comes out **smooth** (no standing lines). The circle **sides** (24 to 96; 48 by
default) are on the panel. When typing the Push/Pull distance, the sign rules: `-0,30` pushes in.

**Groups and components** — the whole cabinet, apart from the counter:

1. Select the faces and edges (**Ctrl+A**, everything; or double-click a face, which takes the face with its
   edges, and **Shift** to add).
2. **G** creates a **component**; **Ctrl+G**, a **group**. Both keep the geometry together, and what is drawn
   outside does not stick to them.
3. **Double-click** the group **opens** it for editing (the rest fades); **Esc**, or a click outside, closes it.
4. In a **component**, the copies share the same definition: opening one and changing it changes **all** (the
   equal doors of a cabinet). **Make unique** (on the panel) separates one copy from the others.
5. On the panel of the selected one: the **name**, the **layer** (a layer turned off hides it), **Open to edit**
   and **Explode** (the geometry goes back to loose, in place). Under **Model components**, **Insert** places one
   more copy where you click.

**Moving, copying and rotating:**

1. **M** (Move): click the base point and the destination — with inference and the axes, or **type the
   distance** and Enter. **A tap on Ctrl** turns on the **copy** (again, back to moving). With nothing
   selected, the first click picks what is underneath.
2. **Q** (Rotate): click the center (on a face, the axis is its normal; otherwise, the vertical), the start
   direction and the end one — the rotation snaps every 15°; or **type the degrees** and Enter (right after the
   center already). The **rotation axis** shows on the protractor, in its color, and in the header; **→ ← ↑** switch to
   the red, green or blue one at any time — a circle lying on the ground, rotated around the blue one, does not change:
   to stand it up, use **→** or **←**. At the end, the notice says around which axis it rotated.

**The Paint Bucket** (B): choose the color on the panel (or **Other color**) and click the face — or the closed
group, which becomes that color whole.

- **Painting the whole object at once:** select first (the **double-click** takes the whole object), press
  **B** and click any **selected** face — all the selected ones are painted in a single click (faces and
  groups together).
- **With nothing selected**, a click on a **smooth surface** (the side of a cylinder, a fillet) paints the whole
  surface, not a strip.

**Drag to move or copy** (like Move by grip on the plan):

1. With **Select**, choose what goes (the double-click takes the whole object; it works for group, component, face and edge).
2. **Press on the selection and drag**: it follows, with inference and axes. Release at the destination.
3. **A tap on Ctrl** — before dragging or in the middle of the drag — turns on the **copy**: a **+** appears next to the
   cursor and, on release, the original stays and the copy is born at the destination (and stays selected). Another tap goes back to moving.
4. In **Move** (M) it is the same: the Ctrl tap can come before the base point.

**The whole object with a double-click:** with **Select**, a **double-click** on a face or an edge takes everything
connected to it — the whole board, without the box beside it. Then: **G** makes a component, **M** moves,
**Delete** erases. (On a closed group, the double-click still **opens** the group.)

**The Tape Measure and the guide lines** (T) — to draw at an exact distance from an edge:

1. Press **T** and click on the reference **edge** (the edge of the top, for example).
2. Move the cursor to the side where the guide will be born and **type the distance** (for example **0.05**) and
   Enter — or click where you want. The **guide line** appears: dashed, parallel to the edge, across the screen.
3. With **Line**, **Rectangle** or **Circle**, the cursor **snaps to the guide** (*On guide*) and to where it crosses an
   edge or another guide (*Intersection*, the green dot). Two crossed guides give the exact center of a circle.
4. Clicking a **point** (an endpoint) instead of the edge, the tape only **measures** and leaves a **guide point** (a small cross).
5. The guide is erased with the **eraser** (one click on it), with **Select** + **Delete**, or all at once in the
   panel: **Erase the guides**.

**Chamfer (J) and fillet (K)** — the corner of the top cut or rounded:

1. Press **J** (chamfer) or **K** (fillet) and click the **corner edge** (between two faces).
2. Move the cursor to see the preview, or **type the size** (the chamfer setback, the fillet radius — for
   example **0.02**) and Enter.
3. With several edges **selected** beforehand (Shift), clicking one of them does them all.
4. The fillet comes out **smooth** (the inner lines don't show); its number of faces follows the **circle
   sides** in the panel (48 sides → 12 faces on the quarter turn).

**On the edge of a hole** — round or **rectangular** — **or of a cylinder**: select the edge (Shift+click the edges) or
just click one of its edges; the corners of the rectangular hole come out **mitered**. On the whole curve: click the edge and type the size — the whole round comes
out chamfered (or rounded) in one click. **On the end of two lines** (the corner where they meet, or the corner of a
flat face): click right on the point and type the size — both lines step back and the straight line (or the arc) is born.

On a straight corner, it works for the corner between **two faces** with **three edges at each end** (the corner of a box). Two corners
meeting at a vertex: do one at a time — the second starts from the first.

**Bringing in a 3D model (.skp, .obj, .stl, .glb, .gltf)** (since 18 Nov 2026, as in Archicad: the model becomes an **Embedded
Library Object**; SKETCH keeps only what is modeled in it):

1. **File ▸ Import…** and choose the file (from 3D Warehouse, Sketchfab, a manufacturer, your own): furniture, plants,
   trees, cars, to compose the scene. The destination is **Library object**. For **OBJ** and **STL**, which don't state
   their unit, the window has **File unit** (default **meter** for OBJ and **mm** for STL) and **Up** (**Y** for OBJ, **Z**
   for STL). **GLB/glTF** is always meters.
2. The model goes into the **Embedded Library** and the **Object** tool is ready with it: click on the plan to place it
   (as many times as you like). It moves, rotates, mirrors, has a **Base elevation**, appears in 3D, sections, elevations
   and on the sheet, and can be selected in all of them.
3. **Colors and textures** come along: textures become project **image fills**, at the SketchUp tile size. To change
   them, use the **bucket** in 3D (the **Surface Painter**, below).
4. **File ▸ Open** a .skp that is not from ARKITETUS opens a **new project** with the whole model as an Object, where it
   was in the file, and the **3D** view open: ready for **Render with AI**.

The model is **a single piece** (not edited inside: use SketchUp for that). Reads SketchUp 2013 to current files; hidden
content (layer off, hidden pieces) is not brought. Reading is done by **OpenSKP** (open source, MIT; made by reverse
engineering, without Trimble) and is only loaded when importing.

**3D Warehouse models without weighing down the project** (since 18 Nov 2026):

- **Compact in the file:** the model is stored as whole-number points, without repetition, and face directions are rebuilt on
  opening. The 8,303-triangle sofa went from 1.3 MB to about 150 KB; its whole file, from 5.3 MB to 185 KB. The Import message says
  how much the model will take in the project. Ten copies of the same model weigh as one (copies only point to it).
- **A clean plan from the top view:** the model is "photographed" from above and the plan symbol is only the boundaries: the outline,
  the boundary between parts (cushions, arm, seat) and the folds seen from above (the seam between cushions). Lines inside each
  part, tufting and what lies below don't appear. It works for any imported model (the 3,568-line sofa now has 95).
- **Only the real edges:** the border and sharp corners (more than 30° between faces). The seams between the triangles of a curved
  surface don't become lines in 3D or on the plan.
- **Edges in 3D, per object:** select the object, open **Settings** and uncheck **Edges in 3D**: only it loses the lines in 3D
  (sections and elevations keep the outline).
- **Models imported before these changes:** in the **Library Manager**, pick the item and click **Redo plan and edges**.
- **This computer's library:** in Import, **Also save in this computer's library** comes checked: the model stays on the computer
  (in the browser's large storage) and appears in every project, under **Library Manager ▸ This Computer**.
- **Prefer light models** ("low poly"): for **Render with AI** they render just as well, because the AI adds the finish.

**Heavy model:** the program stays responsive with tens of thousands of faces — each piece's geometry is computed once,
undo does not copy the model and the cursor ignores pieces far from it — but for furniture prefer light models: the
project file stays smaller. Above 30 thousand faces the notice reminds you of that.

**The hole that goes through:** draw the circle on the top and, with **Push/Pull**, push it the **whole thickness** (type
**-0.1** on a 10 cm board, or take the cursor to the bottom edge): the bottom disappears and the bottom face gets the hole —
a real hole, seen from both sides.

**Follow Me (sweep)** — the tube, the handrail, the molding:

1. Draw the **path** with **Line** (it may turn: the lines connected one to the other).
2. Draw the **profile** (the circle) on the ground, select it (double-click) and stand it **upright**: **Q** (Rotate),
   an **arrow** chooses the rotation axis (**→** red, **←** green, **↑** blue), click the center, the start and type **90**.
3. Take the profile to the **end of the path**: **M** (Move), click the circle's **Center** (it attracts the cursor) and
   the end of the line.
4. Select the **path** (click the first line, **Shift**+click the others), press **S** and click the **profile**: it
   runs along the path. At the turns comes the **miter**; the side of the circle comes out smooth — and, on a path with
   an **arc** (the corner rounded with Fillet), the piece comes out **smooth along the curve too**, without the rings of
   each segment; only a real corner (the L without an arc) stays marked. A closed path (the
   round of the top): the profile goes all the way around.

**Textures (the image hatches):** in the panel, under **Texture**, choose one of the project's **image hatches**
(wood, marble, porcelain tile... and your own, from *Project → Image hatches…*) — the bucket takes it; click
the face (or the group). The texture comes out at the hatch's **real size** and **follows the longest edge** of the
face; it moves and rotates with the group.

**Aligning the texture (like UV):** select the painted face — the panel shows **Face texture**:

- **Rotate 90°** (the standing board lies down) or the typed **Angle**;
- **Scale (%)** — 200 makes the piece twice as big;
- **Offset along width / height** — to set the joint at the edge;
- **Align to edge** — back to the default.

With several faces selected, the adjustment applies to all of them.

**The furniture in the project (phase 4):** what is modeled in SKETCH shows up by itself:

- on the **plan** of the floor where the piece is: the lines seen from above (the top, the outline of the cabinet) — of a
  **curved** piece (the tube, the cylinder), only the **outline**, without the facet lines; a
  piece that starts above **1.50 m** from the floor (the wall cabinet) comes out **dashed**. It goes along to the sheet, the
  PDF and the DXF (the *mobiliario* layer);
- in **3D**, with the colors and textures;
- in **sections** and **elevations**: the visible edges (of a curved piece, the silhouette), hiding what is behind; in a section, only what is
  beyond the cut plane.

A switched-off group layer hides the piece in all of them. The furniture is **not counted in the quantities**.

**Showing or hiding the furniture:** on the **Project** panel (on the plan, with nothing selected) — or on the SKETCH
panel, under *Show what was modeled here* —, three boxes: **on the plan**, **in sections and views** and **in 3D**.
Switched off, the furniture disappears from there (also from the sheet, the PDF and the DXF); it is saved in the project,
and **Ctrl+Z** brings it back.

> [!NOTE]
> **Next steps of phase 5:** .pat hatches; the quantities in XLSX and CSV; and IFC. (Opening and saving as .skp: see *Opening and saving as .skp*.)

## Materials and quantities

Finishes, images and textures — and the quantity tables taken from the drawing itself.

### Finishes (paint, texture, tile, stone)

The finish does not belong to the whole element: it belongs **to each of its faces** — and on the wall,
to a **height band** of the face. That is how you say "tile up to 1.50 m and paint above, inside;
texture outside".

**The library** is on the right panel, in **Project → Finishes…**. It already comes with interior
paint, exterior paint, exterior texture, **ceramic 30 x 30**, porcelain tile 60 x 60, plaster ceiling
and the others below. The window has the **library as a list** on the left (each one's color, the name and, in the blue
number, on how many faces it is applied — the click opens it) and, on the right, the chosen finish in three parts: **The
finish** (name, type, ID, thickness), **In the 3D view** (the color and the image texture) and **In views and sections**
(the hatch). How to apply is in **How to apply**, at the foot of the window. Of each one you change:

- the **name** and the **type** (paint, texture, ceramic cladding, stone, ceiling, floor, opening,
  grass, earth);
- the layer **thickness** (it is what appears drawn in the section);
- **Show its hatch in views and sections** — the tile comes on, the paint comes off (paint does not
  change the drawing, only the quantities);
- the **hatch**: the usual editor — pattern, **line color**, background, scale, angle and *on paper* or
  *on the model*. For tile, the size is **on the model** and the **scale gives the module**: 3 = 30 cm
  piece, 6 = 60 cm piece. Want a running bond joint? Change the pattern to **Half joint**.

**New** creates a finish from the chosen one — that is how you make the "Ceramic 20 x 20 of the service
bathroom". **Delete** removes it from the library and **from the faces where it was**, on all stories.

**Applying it to a wall:** press **Esc**, click the wall and go to *Finishes*, on the panel. Both faces
appear — **Outer face (north)** and **Inner face (south)**, for example: the **bearing** in parentheses
lets you check on screen which is which, without doubt. The program knows which face looks outward in
two ways: by the **house outline**, when the wall is part of it, and by the **reference line you drew
it with** — traced by the *outer face*? that line is the outside one, even on a loose wall closing no
outline. When there is no way to know (an interior partition drawn by the axis), the panel calls the
faces **Face 1** and **Face 2**, with the bearing just the same. Choose the finish in *Apply* and click
**Apply to this face**. The band enters the list with two numbers: **from** and **to**, in cm, measured
**from the floor**. Leave *to* empty to go **up to the slab**. The ✕ removes the band. Applying a band
over another, the new one wins where both cross.

**Cladding a whole bathroom at once:** create the room **zone** (key **Z**, click inside), press
**Esc**, click its stamp and use *Room finish*: choose the tile, type **150** in *Up to height* and click
**Apply to the room walls**. All faces looking into that room — and only them — get clad. The
**Remove** button undoes.

**Stroke color, scale and show** are just below *Apply*, on the same panel: they belong to the **chosen
finish** and apply to all faces of the project using it (it is a style, like the dimension's). The
**Finishes…** button opens the library for the rest — hatch pattern, background, angle, thickness.
Take care not to confuse it with **HATCH — PLAN AND SECTION**, which is the hatch of that wall's
*masonry*.

**Slab and roof** have *Floor (top face)* and *Ceiling (bottom face)*. **Column and beam** have a single
application, for the whole piece. The **opening** has no finish: the jamb and frame material is chosen in the
**Door/Window Editor** (Frame and Sash page) and enters the openings table.

**Where the finish appears:**

- **In the section**, the band comes out drawn next to the face, with its thickness and hatch — and the
  **masonry recedes**, as in Archicad. The top of the tile becomes a line. The cladding **stops at the
  door and window** by itself, and the piece above the lintel comes out separate.
- **On the elevation and the seen part of the section**, the clad face comes out hatched — that is
  where the 30 x 30 tile appears as a 30 cm grid, and the exterior texture as its grain. What is in
  front hides what is behind.
- **On the plan**, no: at 1:50 a 1 cm layer would be just noise.

**Three ways to hide the hatches** — from finest to coarsest:

1. **Only in this view:** open the section or elevation, and on the right panel (with nothing selected)
   turn off **Show finish hatches**, in *Finishes in this view*. It is the common case: the section where
   the tile hatch disturbs more than it informs. The cladding **stays applied** to the faces and **keeps
   counting in the quantities** — it is only not drawn there. It also applies to the sheet viewport and
   the PDF.
2. **Only this finish, in the whole project:** turn off its *Show the hatch* — on the wall panel or in
   the Finishes window.
3. **All at once:** turn off **Show finish hatches** at the end of the Finishes window.

**Library finishes**: besides paint, texture, Ceramic 30 x 30, Porcelain tile 60 x 60 and the ceiling,
there are **Ceramic 60 x 60**, **Wall tile 30 x 30**, **Grass** and **Earth** (the *Grass* and *Earth /
soil* types, with the grass and earth hatch and 3D texture — for the garden, the slope, the green
sidewalk). Old projects get them when opened.

**Duplicating and changing the piece size**: in the Finishes window, **Duplicate** makes a copy of the
chosen finish (*… (copy)*). Change the **Name** (for example *Porcelain tile 45 x 45*) and, on piece
hatches (tile, joint), the **Piece size (cm)**: 45 = 45 x 45 cm on the model.

### Images, image fills and 3D textures (as in Archicad)

**The IMAGE in the drawing** (Archicad's "Figure") — a photo, a scanned plan, a logo, a sketch:
1. Choose **Image** (key **⇧G**, under **Documentation**). The Windows file dialog opens: pick the image from
   **any folder** on the computer — **JPG, JPEG, PNG, WEBP, GIF, BMP or SVG**.
2. Click the **first corner** and then the **width**: the height follows the image **proportion**.
3. It works on the **plan**, the **section**, the **elevation** and the **sheet** (each keeps its own).
4. With it **selected**:
   - the **corner** grips change the **size** (proportionally; the opposite corner stays put);
   - the **mid-side** grips **crop** it (the "clip"): pull inward and only that part shows; pull back out and
     it returns;
   - the **center** grip moves it;
   - **Move**, **Copy**, **Rotate** and **Mirror** work on it like on any element.
5. On the panel (in the Infobox and in **⚙ Settings…**, also with the image selected on a **sheet**, where it
   comes in right side up): **Width** and **Height** (with *Keep proportion*), **Angle**, **Opacity** (%), the
   **Crop** in % of each side, **Mirrored**, **No crop** and **Replace image…**.
6. **Ctrl+C** and **Ctrl+V**: select the image wherever it is (plan, section, elevation or sheet), **Ctrl+C**,
   open the other view or sheet and **Ctrl+V**: the copy comes in selected, ready for **Move**.
7. The image is **stored inside the project**: the file opens on another computer without the original
   folder. Very large ones are reduced (longest side 2400 px) so the file does not bloat.
8. It goes to the **sheet**, the **PDF** and the **SVG**. Tip: osnap snaps to the image **corners** — handy to
   align a scanned plan with the drawing.

**OK and Cancel** (30 Nov 2026): at the bottom of the window. **OK** keeps what was done in it (new, changed or deleted finishes
and fills) and closes; **Cancel** closes without keeping anything done since it opened. The ✕ in the title closes keeping it.

**Where finishes and fills appear:** in the **Settings** of walls, slabs and roofs, the **Surface Override** and **Finishes** lists have
only two groups, with this window's names: **Finishes** and **Image fills**. What you create here appears there. The ready-made materials
from before (grass, asphalt, concrete, tile…) are at the end of the Finishes group as **program** finishes: choosing one adds it to the
project library, and it becomes editable here (name, 3D color, image texture) or deletable. Whatever already used an old material stays
the same.

**One window: Finishes and image fills** (11/26/2026) — the **Finishes** window has two tabs, **Finishes** and **Image fills**;
In the **Options** menu it is a single entry, **Finishes and Image fills…** (between Graphic Overrides… and Composites…); the **Image fills…** button on the Finishes tab (and the Project panel one) opens the second tab directly. It has the same layout: the
**Library** on the left (**In the project** and **From the program**, each with a sample), and on the right **The fill**, **Size and
rotation** and the **Textures folder**.

**Renaming any image fill:** click it in the list, click **Rename** (or right in the **Name** field), type and press **Enter**. Project
fills change their name; the program's ones keep the new name in the project (an empty name brings back the factory one), and their image,
size and rotation stay as shipped: to change those, **New** makes your own copy. The new name shows in every choice.

**IMAGE FILLS** — the image that **repeats** inside a fill (wood, brick, stone, porcelain tile...):
1. **Options ▸ Finishes and Image fills…** opens the library. It comes with 11 from the program (Wood slats, Floorboards,
   Deck, Exposed brick, Stone, Pebbles, Marble, Exposed concrete, Porcelain 60 × 60, Ceramic 30 × 30, Grass).
2. Each fill has the **image**, the **size of one repetition** (width and height, like the *2.000 × 5.316 m*
   of Archicad's Surfaces) and the **rotation**. The preview shows how it looks.
3. The program's fills do not change. To have your own:
   - **New from this one** — a copy, to change the name, size, rotation or image;
   - **New with an image from the computer…** — any image from any folder (for example, a texture downloaded
     from the internet).
4. **Apply to a wall, slab or roof (on plan and in section):** select the element; on the panel, under **Fill**,
   choose the **Image (image fill)** pattern and, below, which fill. It also works with the **Fill** tool (H).

**THE IMAGE ON THE FACE — the shortest way** (elevation, section and 3D at once):
1. Select the wall (or the slab, or the roof). On the panel, scroll down to **Finishes**.
2. In **Apply**, the list has two groups: the **Finishes** (paint, tile...) and, below, the **Image textures**.
   Choose the texture.
3. Click **Apply on this face** on the face you want (exterior, interior; floor or ceiling). The first time, the
   program creates the **Texture – name** finish by itself (with the image in 3D and the fill in elevation and
   section); after that, it reuses it.
4. In the **elevation** and the **section**, the texture respects the wall **holes** — **straight or curved** —
   and whatever is in front; on the curved wall and the wall with a window it comes out whole, with no seams.

> **Fill — plan and section** × **Finishes**: the first paints the **cut** element (the wall core on plan and in
> section); finishes paint the **face** (elevation, seen section and 3D). Choosing **Image** in the section fill,
> the **Use this image on the faces ↓** button already selects the same texture in Finishes → Apply.

**The 3D TEXTURE** (Archicad's "Surfaces") — the full way, through the finishes library:
1. **Project → Finishes…**: choose (or create) the finish and, under **3D texture (image)**, the image fill.
   Size and rotation are the fill's.
2. Apply the finish to the **wall face**, the top or bottom of the **slab** and the **roof** (from each one's
   panel, like the other finishes).
3. Open **3D**: the image shows on the faces, at the right size.
4. **Also use as fill in views** puts the same image as the finish fill on plan and in section.

**The TEXTURES FOLDER — bringing textures from the internet:**
1. Download the texture (JPG, PNG...) from a texture website and **save it in the `Documents\ARKITETUS\TEXTURAS`
   folder** (the installed program creates it by itself).
2. In **Options ▸ Finishes and Image fills…**, **Image fills** tab, the **Textures folder** section shows a gallery of everything in it.
   **Open folder** opens it in Windows Explorer; **Refresh** re-reads after you save more.
3. Click a texture: on one of your fills, it replaces the image; on one of the program's, it creates a new
   fill with it.
4. The textures folder belongs to the **installed program**. In the browser, **From the computer…** opens any folder all the same.

### Quantities (masonry, plaster, finishes, concrete, openings, areas)

![The quantities dashboard: the big numbers, the bars and the items by construction stage.](manual/quantitativos.jpg?v=f4a41a9b)

On the **Project** panel, **Quantities…** opens the window with the tables measured from the drawing
itself — geometry only (m, m², m³), with no price or material consumption:

| Table | What it measures |
|---|---|
| **Masonry** | by thickness: axis length, area and volume — without the openings and without the column, beam and slab occupying the wall |
| **Rough coat and plaster** | **outer** and **inner** faces separately (gross area, openings and the **area to clad**); the **reveals** of the openings, the **exposed columns** and the **ceilings** under slabs |
| **Finishes** | each finish summed: on outer walls, inner walls, slabs, roof and on columns, beams and openings; and what was left **without finish** |
| **Concrete** | columns, beams, slabs, **lintels and sill beams**: quantity and m³ |
| **Openings** | doors and windows grouped by family, size and material: quantity and area |
| **Areas** | each zone (usable area), the sum of zones, floor and ceiling slabs, and the roof in plan and **inclined** |
| **Room finishes** | (with the zones' finish legend) each zone: area, perimeter and the code of the floor, wall, ceiling, baseboard and threshold |
| **Finish legend** | each code: the finish and the quantity — floor and ceiling (m²), wall without openings (m²), baseboard without doors (m), thresholds (units) |
| **Floors, ceilings and skirtings of the rooms** | each zone, even with no finish applied: the **subfloor** (m²), the **ceiling** under a slab (m²), the **baseboard** without doors (m) and the perimeter |
| **Linear items** | in meters: **lintels**, **sill beams**, **window sills**, **thresholds** and **reveals** (by wall thickness); from the roof, **ridges**, **hips and valleys**, **gutters**, **flashings**, **parapet top** and **eaves**; and the **guardrails** (by height) |
| **Stairs** and **Ramps** | the shape, the risers or the slope, the treads (m²) and the concrete (m³) |

**How it measures** (so you can check):

- **What is outer and what is inner.** The face looking out of the wall outline is outer; the one
  inside, inner. A wall in the middle of the house: both inner. A loose fence: both outer.
- **The inner face stops at the underside of the slab** — it is the ceiling height. The outer goes up
  to the top (the slab edge is also plastered). The gable rises inclined up to the roof slope, as in the
  section.
- **T-shaped wall:** the face ends where it touches the other wall, and the common piece counts only
  once.
- **Column, beam and slab** come out of the masonry (material priority), and where the three cross — at
  the corner, at the top — the piece counts **once**. The beam does not count the stretch inside the
  column; the slab does not count the column or the beam.
- **Finishes by band:** tile up to 1.50 m counts only up to 1.50 m, cut by the window passing through it.
- **Reveal:** the two sides and the top of each opening (door and window), across the wall thickness — in
  meters in the linear items and in m² in the plaster. Under the window goes the **sill**, a separate item.
- **Lintel and sill beam:** the opening width plus **30 cm on each side**. The lintel only where the
  opening does not reach the top of the wall; the sill beam only on windows (with a sill height). The
  overlap is saved in the project (`quantitativos.transpasse`, in mm); the field to change it in the window
  comes with the next round of the interface. Their **concrete**: the length × the wall thickness × **10 cm**
  high (the height is saved in the project: `quantitativos.alturaVerga` and `alturaContraverga`, in mm) — in
  the concrete table and in a column of the linear items.
- **Exposed column:** only the column faces that are **outside** the wall (the embedded column, flush with
  the face, is already in the wall face).
- **Ceiling:** the zone area when there is a **slab above** — the ceiling slab of the story or the floor
  slab of the one above. Without a slab (ceiling under the roof), the ceiling is up to the ceiling finish.
- **Roof:** the **ridge** is the horizontal edge between two pitches; **hips and valleys**, the inclined
  ones, at their real length; the **flashing** runs where the roofing meets the parapet with no gutter; the
  **parapet top** and the **eaves** along the sides of the outline.
- **Guardrail:** the length of its path — on the stair, the inclined one.

**The opening rule** (the box in the window): on, an opening of **up to 2 m² is not deducted** from the
area to clad; above that, only what exceeds 2 m² is deducted (the usual criterion of cost composition
tables: the reveal compensates for the small opening). Off, every opening is deducted whole. The choice
is saved in the project and applies to the window, the CSV and the table on the sheet.

**Sum:** the whole project or a single story.

**CSV** downloads the plain spreadsheet: it opens directly in **Excel** in Portuguese (columns
separated by semicolons, decimal comma, correct accents).

#### The quantities dashboard

**Documentation ▸ Quantities…** opens on the **Dashboard**, which refreshes by itself on every project change:

1. At the top, **Add up**: the whole project or one story.
2. The **big numbers**: room area, concrete, steel, masonry, wall plaster, roof and openings.
3. The **bars**: concrete and steel by element, steel by bar size and concrete by story. Hover for the value and the percentage.
4. **Items by construction stage**: choose the stage (Foundation, Structure, Masonry, Roof, Openings, Wall finishes, Floors,
   Complements) and see the services, with the code, the quantity and the unit.
5. **Click a row**: its elements become **selected on the plan**, framed, and the window collapses to its title bar.
   **Show the dashboard** brings it back. Those on another story, or on a hidden or locked layer, are only counted in the notice.
6. The **Tables** tab has the usual tables, also split by stage.
7. The **—** collapses the window; the **⛶** (or a double-click on the title bar) opens it full screen.

#### The Excel workbook, the budget worksheet and the PDF report

1. (Optional) **Logo…** picks your company image, shown on the cover of the workbook and of the report. It is kept in this
   browser; the **✕** beside it removes it.
2. **Excel workbook** downloads the formatted workbook: the **cover** (the project, the filled-in fields of *Project Info*, the general
   summary and the links to the sheets), the **summary** by stage, the **charts** and **one sheet per table**, numbered by stage,
   with a frozen header, a filter and formula totals that follow the filter. It is ready to print on A4. The contents are in Portuguese.
3. **Budget worksheet** downloads **another** workbook, with the columns used with **SINAPI** (the Brazilian public cost tables): item,
   code, source, description, unit, quantity, unit price, unit price with markup (BDI), total and weight. The quantities come from the
   drawing. Fill in the **yellow cells** (the **BDI** at the top and each item's **code**, **source** and **unit price**): the stage totals,
   the grand total and the weights are calculated. The program brings no SINAPI codes or prices: they change every month and by
   state. Bricks are left out because they already belong to the masonry composition.
4. **PDF report** downloads the same dashboard on A4 sheets: the cover with the numbers and the bars, the summary by stage and the tables.
5. **CSV** stays as before.

All three follow **Add up**. The Excel totals add the already rounded rows: they may differ from the window by one unit in the last decimal.

#### Materials and prices: the building cost

The program works out **how much cement, lime, sand and gravel** each service uses, from the **mixes**, and the **materials cost** (only
the material, with the waste; without labour and without overhead) from the prices you give. The prices stay **in the project**.

**The material prices:**

1. Open **Options ▸ Materials and Prices…** (or the **Materials and Prices…** button at the top of the Quantities dashboard).
2. On the **Materials** tab, type the purchase price of each one, in the unit it is bought in: the **bag** of cement and lime, the **m³** of
   fine, medium and coarse sand and of gravel, the **12 m bar** of each steel size, the **thousand** of each brick or block used in the walls
   and the **m³** of ready-mix concrete. Next to it you see the project quantity (already with the waste) and the total.
3. On the **Items per unit** tab, what is bought ready: the **roof tile per m²** of roof, the **gutter** and the **flashing per metre** (the
   market charges by metre, by the sheet cut: each flashing width is a row), the ridge, the precast slab per m², the finishes per m², the
   skirting and the floor covering.
4. **OK** saves into the project. **Cancel** gives up. **Use as default on this computer** keeps the prices and the mixes in the browser:
   the projects that do not have their own yet use them.

**The mixes** (**Mixes** tab): by volume of dry material, as on site. Factory defaults:

| Service | Mix | Per bag of cement |
|---|---|---|
| Scratch coat (5 mm) | 1 : 3 (cement : coarse sand) | 6 buckets of coarse sand |
| Laying mortar | 1 : 2 : 8 (cement : lime : medium sand) | 4 buckets of lime, 16 of medium sand |
| Plaster (single coat) | 1 : 2 : 8 (cement : lime : fine sand) | 4 buckets of lime, 16 of fine sand |
| Ground slab | 1 : 4.5 : 4 (cement : coarse sand : gravel) | 9 buckets of coarse sand, 8 of gravel |
| Floor screed | 1 : 3.5 (cement : coarse sand) | 7 buckets of coarse sand |

The **factor** (1.25 in mortars, 1.30 in concretes) is the dry volume that gives 1 m³ ready. Change any number: the **Per bag of cement**
column (the 18 L buckets) and the **cement per m³** are remade. **Factory mixes** goes back to these (the prices stay).

**The concrete by fck** (**Concrete (fck)** tab): from 15 to 40 MPa. By default, 20 MPa is 1 bag : 4 buckets of coarse sand : 5 buckets of
gravel. From 30 MPa up it comes ticked **Ready-mix** (bought ready, by the price per m³); untick it to mix on site by the mix. NBR 6118
accepts 20 MPa in reinforced concrete only in rural or dry environments; in the city it asks for 25 MPa.

**The fck of each element:** in the **Settings** of the beam, column, grade beam, pile cap, bored pile, slab and the lintel of the door or
window, **Concrete strength (fck)**. Factory default **20 MPa**.

**The waste** (**Waste and bags** tab): cement and lime 10%, sands 15%, gravel 10%, steel 10%, bricks 5%, ready-mix 5%; and the weight of the
cement bag (50 kg) and the lime bag (20 kg).

**The door or window:** in its **Settings**, **Unit value (R$)**: the price of one unit, already with everything it takes to install (glass,
hardware, frame). **All of this type** puts the same value on the others of the same type and size.
Right below, **Sill** (on the window) and **Threshold** (on the door and gate), checked by default: unchecked, the piece leaves
the quantities, the estimate and the room finishes legend (the window that already comes with its sill, the door without a
threshold). With several selected, it applies to all of them.

**The finish:** in the **Finishes and Image fills** window, **Price per m² (R$)** (the same as on the Items per unit tab).

**What shows:**

- **On the dashboard**: the **Materials cost** card, the cost bars by stage, the unit price and the total of each item, and the **Prices
  missing** notice, with the **Enter the prices…** button. An item without some price shows **—** (or * if only part of it has a price).
- **In the Tables**, the stage **09 Materials and costs**: the **building materials** (quantity, waste, quantity with waste, buckets, price
  and total), the **consumption by service** (the volume of each mix and its cement, lime, sands and gravel) and the **cost by item**.
- **In the Excel workbook**: the **Insumos** tab, right after the Summary, with the waste and the price of each material in the **yellow
  cells**; the Summary gets the unit price and the total **by formula**: change a price in Excel and the Summary and the total are remade.
- **In the budget worksheet**: the same **Insumos** tab, and the **unit value** of each item already comes from it (material only). Type over
  it the value of the whole composition (with labour) if you want.
- **In the PDF report**: the cost card and the summary with the unit price and the total. With no price given, the report comes out with
  the quantities only, and the notice says so.

A wall without the **brick or block** chosen (wall Settings) cannot count the bricks nor the laying mortar: the window warns.

**Where a price is missing, in yellow:**

- In the **Materials and Prices…** window, each tab shows how many prices are missing (the orange number next to the name), and the rows
  that have a quantity in the project and no price yet are yellow. Once the price is typed, the row leaves the yellow and the number drops. A
  door or window without a value shows in yellow on the Items per unit tab, with the reminder that the value is in its Settings.
- In the **Settings** of each element (wall, door, window, slab, roof, column, beam, grade beam, pile cap, bored pile, stair), the **Budget**
  section lists the prices that go into its cost: the cement, lime, sands and gravel of the mixes, the steel bar sizes, the brick, the roof
  tile, the gutter, the flashing, the skirting, the threshold, the sill, the precast slab, the finishes. When one is missing, the section
  title turns yellow with the **price missing** badge and the section opens already expanded. The prices typed there apply to the whole
  project (the same as in the Materials and Prices window); the **Materials and Prices…** button opens the window.
- On the **dashboard**, the cost card says how many prices are missing and the cells of the items without a price are yellow; **Enter the
  prices…** opens the window right on the tab of the first missing one.

**On the sheet:** open the sheet and, in the **View map**, choose **Quantities — Finishes** (or another)
and **Insert on the sheet**. The table comes in as a view: drag to position it, **Del** removes it. On
the panel, choose the **story** it sums and the **text height**; it grows along. It **remakes itself**
when the project changes (and when you undo), and comes out in the PDF. Every table goes in — also the
linear items, the floors and ceilings, the room finishes, the legend, the stairs and the ramps.

## Organizing the drawing

Layers, graphic overrides and the line weight by scale.

### Layers

**Wireframe (as in Archicad):** check **Wireframe** on a layer: in 3D, what is on it shows only its edges, and doors and windows go with the wall. It lets you see columns, beams and slabs through the walls, for example: put the walls on a layer, check Wireframe and click **Save as new** to keep it as a combination (e.g. *03 - STRUCTURE*). The combination stores the Wireframe; plan, sections and elevations do not change. In 3D, a click passes through what is in wireframe.

Click **Layers**, at the top, next to the unit. A floating window opens — drag it by the title bar to
get it out of the way of the drawing, and close it on the **✕**.

**Each element is on a layer.** New ones are born on the layer of their type, as in Archicad:

| Element | Default layer |
|---|---|
| Walls | Wall |
| Dimensions | Dimensions |
| Texts | Texts |
| Hatches | Hatches |
| Lines, polylines, rectangles, circles, ellipses, arcs | Documentation (2D drawing) |
| Section lines | Sections |
| Zones | Zones |
| Slabs | Slabs |
| Roofs | Roofs |
| Pile caps and bored piles | Foundation |

**Doors and windows are on the layer of the wall** they are in. To change the layer of an existing
element, select it and change the **Layer** field at the top of the right panel (it applies to all
selected). To change where the **next** elements are born, use *Layer of new elements*, at the end of
the window.

On the layer list:

- **Visible** unchecked — the layer **disappears** from the plan, sections, elevations and **3D** (also the SKETCH reference), as in
  Archicad; an element that cuts another in a Solid Element Operation keeps cutting even with its layer hidden. It is not
  selected and does not attract osnap. The top button becomes **Layers •** to remind you something is
  hidden. If you draw something born on a hidden layer, a notice explains why it did not appear.
- **Lock** checked — the layer **appears** and attracts osnap, but its elements **cannot be selected**
  (good for not touching them by accident).
- The name can be edited right there. **New layer** creates another.
- **✕** deletes the layer: its elements **are not deleted**, they move to the **General** layer (which
  cannot be deleted).

**Layer combinations** keep, with a name, which layers are visible and locked. **Complete** (everything
visible) and **Construction only** (walls and sections) come ready. Choose the combination on the top
list or in the window and the layers change at once. Touched a layer after that, the combination
becomes **Custom**; then:

- **Update** writes the current state into the last chosen combination;
- **Save as new** creates a combination with the name you type;
- **Delete** removes the chosen combination (the layers do not change).

Showing, hiding, locking and changing combination go into **Ctrl+Z**, and everything is saved with the
project.

### Zoom: see the whole drawing or just a part

The zoom controls are on the **bottom bar** and in **View ▸ Zoom**, as in Archicad. They work on the plan, section, elevation and sheet. In 3D and SKETCH only **Fit** stays.

| Button | Command | What it does |
|---|---|---|
| **−** and **+** | Zoom Out and Zoom In (**−** and **+** keys) | moves away and closer. The key acts around the cursor; the button, around the middle of the screen |
| **Window** | Zoom Window | you drag a rectangle around what you want to see |
| **Fit** | Fit in Window | puts the whole drawing on screen, without what was left far away. **Double-clicking the middle mouse button** does the same |
| **‹** and **›** | Previous Zoom and Next Zoom | go back and forward among the last 20 zooms of the open view |

**To see a large drawing whole:**
1. Click **Fit**, on the bottom bar.
2. If something left far away does not show, keep zooming out with the mouse wheel. It goes out to 1 pixel per 10 km.

**To enlarge a part of the drawing:**
1. Click **Window**. The button lights up and the cursor changes.
2. Drag a rectangle around what you want to see and release. **Esc** cancels.
3. To go back, click **‹** (Previous Zoom).

**Large drawing.** Too far away to read, text is not drawn, and a block smaller than one pixel becomes a dot. This applies only on screen: the sheet, PDF, DXF, DWG and SVG come out with everything.

### Graphic Overrides (the drawing with other colors, hatches or without some elements)

Like Archicad's *Graphic Overrides*. They change **only the drawing** — the project does not change: the wall
keeps its hatch, the 2D drawing is still there; the override only decides **how they come out** on screen and on
the sheet.

**Where it is:** on the **bottom bar**, right after the cursor position — the **Overrides** button (opens the window) and the list
with the combination the screen is using (**No override**, at first).

**The pieces:**
- a **rule** says *who* (the criteria) and *what changes* (the effect);
- a **combination** is a named list of rules ("Projeto Legal", "Estrutura em destaque") — it is what you choose
  on screen and in each sheet view.

Every project already comes with four ready combinations:

| Combination | What it does |
|---|---|
| **Projeto Legal** | cut walls in solid black, on the plan and in the section |
| **Estrutura em destaque** | columns and beams in red (hatch and lines) |
| **Fundação (pilares, baldrames, blocos e brocas)** | for the Foundation plan: cut columns with the 45° line hatch in red, grade beams in black, pile caps and bored piles in gray (since 12/09/2026; the Columns, Beams and Pile caps and piles criteria also work in your rules) |
| **Planta de forro** (ceiling plan) | furniture hidden, coves and ceiling moldings in solid blue lines, beams in solid lines, cut walls in dark gray (since 12/12/2026; the new criteria *Coves and ceiling moldings* and *Furniture* and the effect *Beam line in plan* also work in your rules) |
| **Apresentação (sem cotas e sem 2D)** | hides dimensions and 2D drawing |
| **Apresentação colorida** | the **Presentation style**: each zone's floor, wall shadows and colored furniture, with black walls and no dimensions (see below) |

**Presentation style (no AI, since 11/19/2026):** the colored presentation plan made by ARKITETUS itself, free and vector: sharp at any
scale, straight to the layout, PDF and SVG. It already knows every zone and every piece of furniture:
- **each zone's floor** by its name: wood planks in bedrooms, suite, office and closet; 60 × 60 porcelain in the living room, hall and
  circulation; 30 × 30 ceramic in bathrooms, powder room and laundry; 45 × 45 ceramic in the kitchen; deck on the balcony and gourmet
  area; concrete in the garage; stone on sidewalk and yard; grass in the garden and permeable area; water in the pool. Tiles and planks
  have their real size (the plank, 12 cm). To choose another floor for a zone: select the zone and, in its panel, change **Floor in
  Presentation** (default **Automatic (by name)**). Since 12/09/2026 the list also has **all the finishes** (the project's and the
  program's, which enter the project library when chosen) and **all the image fills** (the project's, like the ones you created in
  *Finishes and Image fills*, and the program's): the floor comes out with their fill or image, at their size;
- **integrated rooms** (since 11/19/2026): zones that touch with no wall between them (an open living room and kitchen, the
  circulation) are one room and get the **same floor**, the largest zone's (or the one chosen in **Floor in Presentation** in one of them).
  The tiling continues from one zone to the other, with no step at the boundary;
- **wall shadows** on the floor, down and to the right (light from top-left), and each furniture's shadow;
- **colored furniture**, seen from above: each piece in its materials' colors (wood, fabric, porcelain, steel), lit by each face's slope,
  with the usual linework on top. Works for library furniture and imported objects.

**Step by step — the presentation plan:**
1. Draw the **zones** (**Zone** tool) with the room names, and place the furniture.
2. On the **bottom bar**, in the Graphic Override list, choose **Apresentação colorida**. The plan is redrawn at once.
3. On the layout: under *Views on this sheet*, choose **Override: Apresentação colorida** for the plan view. The same plan can be colored
   on one sheet and black and white on another. The PDF comes out the same, in vector.
4. To use the style in your own combination: in the **Override** window, choose the combination and check **Presentation style (floor by
   zone, shadows and colored furniture)**. Its rules still apply (e.g. hiding dimensions).

In **DXF** the floors go (as HATCH, with the pattern); shadows and furniture colors stay on screen, layout, PDF and SVG (CAD keeps the usual
symbol). Difference from Archicad: there the same effect is built with Graphic Override rules per zone and surfaces; here it is a single
checkbox, and the floor comes from the zone name.

**Step by step — using a combination on screen:** on the bottom bar, choose from the list (for example
**Projeto Legal**). The plan, sections and elevations are redrawn at once. **No override** goes back to normal.
**Ctrl+Z** undoes the change.

**Step by step — creating your own combination** (for example, "Gray fences"):
1. Click **Overrides** (bottom bar): the window opens in **three numbered steps** — **1 Combinations** (the list,
   on the left), **2 Rules of the combination** (in order, each with a sample of its color and hatch; clicking the name
   opens the rule) and, below, **3 Rule**: what it **takes** (type, layer, floor, ID) and what it **does** (hide, line
   color, hatches). At the top, the blue strip says what is **on screen now**, with **Use on screen** and **Screen without
   overrides**; the full explanation is in **How it works**, at the foot of the window.
2. **New** (on the left) creates the combination; type its **Name**.
3. **New rule** (below) creates a rule and puts it in the combination already. In the editor:
   - **Rule name**;
   - **Criteria** — the rule takes the element that has **all** that is filled in: **Type** (walls, slabs, roofs,
     columns and beams, doors and windows, zones, hatches, 2D drawing, texts, dimensions — or any element),
     **Layer**, **Element ID contains** (the ID on the element panel; "Muro" takes "Muro de divisa") and
     **Story**;
   - **Effect** — each line has the checkbox that turns it on, the pattern choice in the middle and the
     **color** always in the right column: **Hide**; **Line color**; **Cut hatch** (pattern, color and, below,
     the **Background**); **Surface hatch** (a **pattern** with color — for example *45° lines* in red — or the
     hatch of a library **finish**, like *Ceramic 30 x 30* or *Porcelain tile 60 x 60*, which already comes with
     its piece size and color; the color beside it changes only the color).
4. To put an existing rule in the combination: choose it on the list below the rules and **Add**.
5. The **order** matters: **the top rule rules** — if two rules take the same element and say different things,
   the top one wins. Use **↑** and **↓**. Each rule's checkbox **turns the rule on and off** in this combination
   only; the **✕** removes the rule from the combination (it still exists).
6. **Use on screen** turns the combination on on screen; **Screen without override** turns it off.

**On the sheet, each view with its own:** in *Views on this sheet*, each view has the list **Override: as on
screen / none / (a combination)**. So the same plan can come out in two views — one in color, another with black
walls for the city hall. It also applies to the sheet PDF, SVG and DXF.

**What each effect reaches:**

| Effect | Where it appears |
|---|---|
| Hide | the element disappears from the plan, section and elevation (a hidden wall takes its doors and windows). Dimensions tied to it keep measuring right |
| Cut hatch | walls, slabs, roofs, columns and beams — on the plan and in the section; and 2D hatches |
| Surface hatch | the **seen** face: the **slab**'s and the **roof**'s on the plan; the **wall**'s on elevations and in the seen part of the section (both faces, over the finishes); and 2D hatches |

**Example — a different floor on each slab:** give the slabs an **Element ID** ("Piso sala", "Piso quarto").
Create two rules of **Type: Slabs** — one with *Element ID contains: sala* and **Surface hatch: Ceramic
30 x 30**, another with *quarto* and **Porcelain tile 60 x 60** —, put both in a combination and use it on
screen (or in a sheet view).
| Line color | the outline of walls, slabs, columns and beams on the plan; in the section, the outline of what was cut; the 2D drawing, texts and zone names |

Details:
- Combinations and rules live **in the project** (saved with it). Deleting a combination does not delete the
  rules; **Delete** in the editor removes the rule from all combinations.
- The override does not change the **3D** or the **quantities**.
- Different from **Layers**: a layer hides by group and also applies to selecting; the override changes the
  **appearance** by type, layer, ID and story, without touching what is selected.

### Model View Options (as in Archicad)

The **Model View Options** say **how some elements appear in the plan**, without changing the model: doors and windows **entire** (with or without the **marker**, the stamp), **opening only** or **hidden**, and the **zone stamp** (the name and the area). They are kept in named **combinations**, and each **saved view** can have its own: the door and window stamps appear in the *02 Permit Drawings* view and not in the *01 Preliminary Design* one, each at its own scale.

Factory combinations: **ARKITETUS Default** (everything, as always), **01 Preliminary Design** (without the door and window stamps), **02 Permit Drawings** (with the stamps) and **03 Site Plan** (openings only, without the zone stamp).

**Change the window's combination:**
- in the **bottom bar**, between *Graphic Overrides* and *Trace*: the list next to the **Model View** button; or
- **Documentation ▸ Model View ▸** the name of the combination (the current one has the ✓).

**Create or change a combination:**
1. **Documentation ▸ Model View ▸ Model View Options…** (or the **Model View** button of the bottom bar).
2. On the left, click the combination. **New** makes a copy of it (give the **Name**); **Delete** removes the chosen one; **Export…** saves an `.xml` and **Import…** brings the `.xml` into another project.
3. On the right, for the **Door** and the **Window**: **Show Entire Door/Window** (with **with Marker** checked, the stamp appears where it is turned on in the door or window), **Show Opening Only** (the opening in the wall, without the symbol and without the stamp) or **Hide on Plans** (the wall runs through; the door or window cannot be picked in the plan). For the **Zone**: **Show Zone Stamp**. For the **Detail**: **Show the Detail Marker** (the region and the circle with the name; it also applies in sections and elevations: unchecked in a combination, the 1:100 view using it comes out without the marker).
4. **OK**: the chosen combination applies to the window. **Cancel** gives up. Ctrl+Z undoes.

**In a saved view:** Navigator ▸ View Map, the view ▸ **Settings…** ▸ **Model View Options:** choose the combination. Opening the view applies its combination to the window; on a **sheet**, the view placed from it always uses its own (the window's may be another). On the sheet, the **Model View** list of each view (in the sheet panel) changes it only there.

It works on screen, on the sheet, in the PDF, SVG and DXF of the plan (the Detail marker also in sections and elevations). The 3D and quantities do not change. Archicad's options for column, beam, slab, stair, railing and the library detail level are not here yet.

### Line weight by scale

The generated drawing uses **sheet pens**: thick line on what was cut, thin on what is seen, thinner
still on the hatch. The weight follows the scale chosen in **Project ▸ Sections and elevations** — at
1:100 everything gets thinner, so the drawing does not clog:

| Scale | Cut | Seen | Hatch |
| --- | --- | --- | --- |
| up to 1:25 | 0.70 mm | 0.30 mm | 0.15 mm |
| 1:50 | 0.60 mm | 0.25 mm | 0.13 mm |
| 1:75 | 0.40 mm | 0.18 mm | 0.10 mm |
| 1:100 | 0.30 mm | 0.14 mm | 0.08 mm |
| 1:200 or smaller | 0.20 mm | 0.10 mm | 0.06 mm |

Just change the scale: the section is redrawn with the right pen, and the SVG and PDF come out the same.

**On the sheet, each view uses the pen of ITS scale**: the plan at 1:50 comes out with 0.60 mm of cut
and the one at 1:100 beside it comes out with 0.30 mm, on the same sheet. On screen the line always has
the same weight (so the drawing stays readable at any zoom); what converts it into a sheet pen is the
sheet, the SVG and the PDF.

## Sheets and delivery

The permit sheet, the PDF, the project information and the exchange with AutoCAD.

### Sheets (the delivery)

![The A2 permit sheet: the plan, the sections, the area table, the legend and the title block, ready for the PDF.](manual/prancha.jpg?v=c0e29e4f)

![The A3 sheet with the plan only, on the portrait master.](manual/prancha-a3.jpg?v=73bb020f)

![The A3 sheet with sections A and C.](manual/prancha-cortes.jpg?v=946ff93d)

![The A3 sheet with sections B, D and E and the front elevation.](manual/prancha-cortes-fachada.jpg?v=8c4996e9)

![The A1 construction sheet: the foundation, the plan and the detail, each at its own scale.](manual/prancha-executivo.jpg?v=fc203ea1)

![The perspectives sheet: the saved 3D views on the sheet.](manual/prancha-perspectivas.jpg?v=497dde6d)

The sheet is the page that goes to the city hall. It **points** to the project views — it keeps no copy
of any drawing. Change the plan, and the sheet is already right: no exporting and reassembling.

**Setting up the first sheet**

1. In the Navigator, on the **Layout Book** tab, click **＋ Sheet**. *Sheet 1* is born, A2 landscape, **blank** — no frame and no
   title block, so you set up the sheet your way (you draw the stamp, import it as DXF/DWG or take it
   from a master sheet) —, and the right panel becomes the sheet's.
2. The size comes from the **Master Layout**. With no master, choose it in **Settings…**, in the Navigator (see *Layout Book*, below).
3. In **Insert view**, choose from the **view map** — "Plan — Ground floor", "Section A-A", "South
   elevation", one line for each story, each section and each elevation — and the **scale**. Click
   **Insert on the sheet**. The view comes in drawn, at the size it will have printed.
4. **Drag the view** on the sheet to position it. The scale of each one is changed in the table *Views
   on this sheet*; the **✕** removes it from the sheet.
5. Click **Project Info…** and fill in the fields — owner, street, lot, block, areas, designer… (see
   *Project Info* just below). They belong to the **project**, not the sheet: type them once and all
   sheets show them.
6. In **Settings…**, give the **name** and the **ID** of this sheet. On the stamp, texts with automatic fields fill
   in by themselves: `{prancha}/{totalPranchas}` becomes "02/05", `{escalas}` the scales used on it,
   `{conteudo}` the sheet name and `{data}` today's date (see *Project Info*).
7. To generate the file, open the **Publisher Set**, in the Navigator: **＋ Set**, the **PDF (one file)** format and **Publish**. The PDF is **vector**, at the
   sheet's size and **orientation** (a landscape A2 comes out landscape), with real text inside: you can
   select, search and zoom without blurring. The sheets come out in the Layout Book order; masters do not go in by themselves.

**Sheet DXF and DWG:** they come out through the **Publisher Set** (the printer tab, in the Navigator): click **＋ Set**, choose the **DXF** or **DWG** format and click **Publish**.
- **DXF** — the finished sheet for AutoCAD, with the same drawing as the PDF, in **paper
  millimeters (1:1)** and in **AutoCAD 2004** format (AutoCAD, ZWCAD and BricsCAD open it). In CAD, each
  thing **stays what it was**:
  - the **hatch** is a **HATCH** with the program's pattern inside the file — clicking it selects the
    whole hatch, not hundreds of lines;
  - the **dimension** is a **DIMENSION**: AutoCAD measures by itself, in meters (the *ARK_COTA_50* style
    already has the view scale factor), and stretching it in CAD changes the number;
  - the **paragraph** is **one MTEXT**, in the right order and aligned (CAD aligns the lines with the real letters);
  - an inserted **block** is a **block** (BLOCK + INSERT), with the name it had;
  - each thing goes on the **project layer** (*Parede*, *Cotas*, *Textos*, *Tramas*, *Desenho 2D*…; in the
    section, *Vista - seccionado*, *Vista - linhas vistas*, *Níveis*; on the sheet, *Prancha - moldura*,
    *Prancha - títulos* and *Selo*), with the **pen weight** on each line (turn on *Show lineweight*, LWT,
    to see it) and the color;
  - dashes are a **linetype** (the line stays one line);
  - circle and arc come out as **CIRCLE** and **ARC**.
  Before (until 06/10) the DXF was the old R12: hatch and dimension came out exploded into loose lines and
  the title block paragraph came out line by line, misaligned and backwards.
- **DWG** — the same drawing, as **AutoCAD 2018 DWG**, generated by the program itself. There is nothing to install.
- **Open DWG**: in **Open** (the drawing becomes a project) and in **File ▸ Import…** (the
  sheet title block, the block library), a **.dwg** file is also accepted. See *DWG: open and generate, with nothing to install*.

### Why not use "Print" to make the PDF

The **File ▸ Print the open sheet** command sends the sheet to the browser's print, and it is for really printing. If you
choose the **Microsoft Print to PDF** printer there, Windows **rasterizes** the sheet (it becomes an
image: it blurs when zooming, the text stops being text) and uses the **printer's paper** — that is
why the landscape A2 came out portrait. For PDF always use the **Publisher Set**.

**The line weight (pen) follows the scale of each view**, as on a real sheet: the cut wall comes out
with 0.60 mm at 1:50 and 0.30 mm at 1:100; what is seen and the hatch get thinner along. Two views on
the same sheet at different scales come out each with its own pen.

**Zoom:** the **mouse wheel** zooms on the sheet, centered on the mouse. It goes from the whole sheet
to the detail of a letter — enough to read the dimensions and room names of a 1:100 plan as closely as
on the project plan. **View ▸ Frame** (or *Frame the sheet*, on the panel) brings the whole sheet back into the
window.

**Move, Copy, Rotate and Mirror on the sheet** work live, as on the plan: after the base point, the
text or 2D drawing **follows the mouse** — in Copy the original stays and the copy moves along; in
Rotate it turns while you move — and only really stays on the final click (**Esc** gives up). Printing
or exporting in the middle of the command comes out with the drawing as it is, without the preview.

**Views have a transparent background**, as in Archicad: you can put one against the other and the one
on top does not cover the one below.

**The sheet is the same drawing screen as the project.** Opening a sheet does not open a viewer: it
opens the sheet on the canvas, with everything you already use on the plan:

- **Zoom and pan**: mouse wheel, **space** or middle button to drag, and *Frame the sheet* on the panel;
- the **2D drawing** tools (Line, Polyline, Rectangle, Circle, Ellipse, Arc) and **Text** draw in
  **paper millimeters**;
- **osnap** (ends, middles, center, perpendicular, nearest), **ortho**, **polar**, **guide lines** and
  **typed measurement** — drawing the title block frame at 180 × 44 mm is typing 180 and 44;
- **selection** by click, Shift and window; **grips** to stretch; **Move, Copy, Rotate, Mirror**,
  **Trim**, **Extend**, **Fillet**; **Del** deletes; **Ctrl+Z** undoes;
- clicking a drawing shows its **properties** on the right panel, as on the plan.

What you draw on the sheet stays **on the sheet** (it does not go to the project), and what is in the
project appears in the views. Changing tabs keeps everything by itself.

Sheet details worth knowing:

- the **cursor** is the same cross as on the plan, and the footer shows the position **in paper
  millimeters**;
- when opening the sheet, the tool goes back to **Select** — wall, opening, slab and roof belong to
  the project: choosing one of them takes you back to the plan;
- **Dimension** and **Hatch** also work on the sheet (the hatch inside a drawn rectangle, for example);
- when you select a line, text or dimension of the sheet, the right panel shows **its properties**;
  with nothing selected (Esc), the sheet panel comes back;
- **View ▸ Frame** frames the whole sheet; to take the sheet out, the **Publisher Set** (PDF, DXF, DWG or SVG);
- changing story, **Open** or **New** close the sheet and go back to the plan — without mixing anything.

**Inserting views without stacking:** each new view goes to the **first free place** on the sheet —
top to bottom, left to right, without touching the other views (with their titles) or the imported
stamp. If it does not fit without being on top of another, it goes into the corner and the program
**warns**: drag, reduce the scale or choose a larger sheet.

**The views on the sheet** are drawn from the model at every opening, with a transparent background —
one does not cover the other. **Click a view** (on an area without 2D drawing on top) to select it and
**drag** to position it; with it selected, the panel shows **X and Y** to type the exact position. The
scale is changed in the table *Views on this sheet*; **Del** (or the ✕) removes the view from the sheet
and **Ctrl+Z** brings it back.

**Moving several views at once, by the exact distance (and putting a point of them on the guide line):**
1. Select the views: click one and **Shift**+click the others, or pass the **selection window** around them
   (the window takes the views by the frame).
2. Press **M** (Move). Click the **base point** — osnap takes **any point of the view drawing**: the corner
   of a cut wall, the floor line, an elevation line, a corner of the plan. In the plan, **everything it draws**
   snaps: columns, grade beams, pile caps and piles, the grid (the lines and the center of the bubbles),
   dimensions, doors and windows, 2D lines — so the **Foundation** plan (without walls) can also be taken by the
   corner of a column. The selected view itself snaps for the base point; after it, the view moves with the
   cursor and no longer snaps. The sheet **guide lines** also align to any straight line of the views' drawing.
3. Click the destination — near a **guide line** it sticks to it — or **type the distance**: on the sheet it
   is in **paper mm** (`25` Enter = 25 mm in the mouse direction; with **ortho** on, only in x or only in y;
   **Tab** goes to the angle).
4. The views move together, with everything documented on them. **Ctrl+Z** undoes.

Dragging with the mouse also takes **all** the selected views. On the sheet, everything typed is in **paper
mm** (the cursor, in the footer, also shows mm).

**Two plans of the same story, each with its own layers** (for example, one complete and another
without dimensions), like Archicad's view maps:

1. In the **Layers** window, hide the *Dimensions* layer and save a new **combination**, for example
   "No dimensions". Bring back the *Complete* combination on screen if you want.
2. On the sheet, insert the **Plan — Ground floor** twice (or select the view and click **Duplicate the
   view**).
3. In *Views on this sheet*, each view has two lines:
   - its **name** on the sheet — type, for example, "Ground Floor Plan Complete" on one and "Plan
     Without Dimensions" on the other (deleting the name, the one from the view map comes back);
   - the **scale** and the **layer combination** it is drawn with: choose *Layers: No dimensions* on
     the second. *Layers: as on screen* follows what the screen shows at the moment.

The combination applies **only to that view**: the screen and the other views do not change. The new
view is born with the combination active on screen — hiding a layer later, working on the plan, does
not touch it. It also applies to sections and elevations.

**Frame (the dashed line of the view):** with the view selected **small blue squares** appear on the
corners and in the middle of the sides. **Drag a square to crop** the view — to show only part of the
plan or remove the section marks that widen the frame. The **scale does not change** and the drawing
**stays in place**: only the window it appears through grows or shrinks. The crop stays tied to the
drawing, so it keeps showing the same piece when the project changes. On the panel of the selected view:

- **Frame width** and **height** (paper mm) to type;
- **Frame on the whole drawing** undoes the crop;
- **Print the frame** puts a thin line around the view (without it, the dashed line only appears on
  screen).

The crop also applies to the **PDF**.

**View title (name and scale):**

- **drag the title** with the mouse wherever you want — only it moves, the view stays;
- on the panel: **Name height** and **Scale height** (printed mm), **Name font** and **Scale font** (each with its own font; the first click on the field brings your system's fonts, **⌕** reads them again; empty = the project font, *Options ▸ Text font…*; the name and the scale always stay left-aligned), **X** and **Y** of the title from
  the lower corner of the frame, **Show the title**, **Show the scale below** and **Name in capitals**;
- **Title in the default place** brings the title back below the frame, keeping the sizes.

**Drawing on the sheet edge:** the **paper edges** (and the default frame, when
on) attract osnap like any edge — corner, middle of the side and any point of the line. With this, a
line drawn next to the edge comes out **exactly** on it. To have the edge marked on screen, put a
**guide line** on it (see *Guide lines*).

**Default frame:** the new sheet comes blank. If you want the simple frame, check **Show the frame on the margins**
in **Settings…**. It follows the master's margins; with no margin, it stays 10 mm from the edge.

**No default title block (03/10):** the program no longer draws a title block of its own, nor has the
option *Show the default title block* or the fields *Sheet content* and *Date of this sheet*. The city
hall stamp is **yours**: draw it on the sheet, **import the DXF/DWG** or make a **Master Layout** and use
it on all sheets. Stamp texts with `#Proprietário 1`, `{prancha}`, `{escalas}`, `{conteudo}` (the sheet
name) and `{data}` (today's date) keep filling in by themselves.

### Project Info (the fields the texts show)

Like Archicad's *Project Info*: a list of fields that applies to the **whole project**, and a text that
shows the field value on any sheet.

**Opening:** the **Project Info…** button on the sheet panel (or in **Project**, at the end of the
right panel) opens the **floating window** — it drags by the title bar. Each line has the **field name**
and, in front, the **value**. The fields a new project already brings (their names are project data,
so they keep the Brazilian names; since 30 Nov 2026, the list of the user's `INFORMAÇÕES_DO_PROJETO.xml`): Proprietário 1, CPF 1, Proprietário 2, CPF 2, Rua, Lote, Quadra, Bairro, Inscrição Cadastral, Zona, Área do Terreno, Área Fechada, Área Aberta, TXT Área Aberta, Área Total, Área Permeável, Taxa Permeável, Taxa de Ocupação, Alvará Numero, Endereço Numero, Projetista, Esquina, SEI Numero, Alvará Ano, % Livre Terreno, Área Impermeável and Área Livre Terreno. Older projects keep their own list. Rename
them as you like.

**Using it in a text (the Área do Terreno example):**

1. On the sheet, with the **Text** tool, write `Lot area:` — it is the label, it stays as it is.
2. In front of it, another text: `#Área do Terreno` — the **#** and the field name.
3. Open **Project Info…**, type the value in front of *Área do Terreno* (for example `50,00 m²`) and
   click **OK**.
4. The text `#Área do Terreno` now shows **50,00 m²** — on screen, in the PDF and on all sheets having
   this text. Change the value in the window, and all of them change.

Details: upper and lower case do not matter (`#área do terreno` also works); the text can have more
things around it (`Area: #Área do Terreno m²`); while the field is **empty**, the text keeps showing
`#Área do Terreno`, so you see what is left to fill in. It also applies to **plan** texts. On the
sheet, besides the fields, **{prancha}**, **{totalPranchas}**, **{conteudo}**, **{escalas}** and
**{data}** work (sheet number, total of sheets, sheet name, scales and today's date), coming from the sheet itself
— and old texts with `{rua}`, `{obra}`… keep working.

**The sheet's Autotext** (like Archicad's): in a text on the sheet or on the Master Layout, `#Escala` shows the scales of the drawings
on the sheet (`1:75, 1:100`, without repeating, smallest to largest; the schedule and the 3D view do not count), `#Número de Leiaute`
the sheet's position in the Layout Book and `#Número de Leiautes` how many there are, `#ID de Leiaute` its ID, `#Nome do Leiaute`,
`#Data (Curta)` (12/11/2026 style), `#Data (Longa)`, `#Ano (longo)`, `#Mês (nome)`, `#Nome do arquivo`. In a **master** text, each
layout shows its own value. With no value (a sheet without drawings) the field disappears. **To insert without typing:** select the
text and, in its Settings, choose the field in **Insert Autotext**: it goes to the end of the text (the list also has the Project Info fields).

**In the window:**

- **Add** creates a new field ("New field"): change the name and type the value. The name of any field
  can be corrected right there.
- **Remove** deletes the field of the chosen line (click the line first).
- **Export .xml** writes the fields to an `.xml` file **in the Archicad format**; **Import .xml** loads an
  `.xml` exported from here or from Archicad's *Project Info* and, **as in Archicad, the list becomes the
  file's list**: the same fields, with their names, order and values (a deleted field does not come back, a
  renamed one comes with its new name, an empty one comes too). From Archicad's own `.xml`, the empty standard
  fields are left out (it exports dozens), and spellings like "n. pav." and "Caixa dgaua" land on the project's
  fields. Example: in one document, delete and rename fields, **Export .xml**; open another document, **Import
  .xml** and **OK**: the list is the same as the exported one.
- **OK** applies everything at once (one **Ctrl+Z** undoes); **Cancel**, the **✕** or **Esc** close
  without changing anything. **Enter** goes to the value of the line below.

An older project, with the *Construction data* box filled, opens with the values already passed to the
new fields (what has no matching field, like Obra or CREA/CAU, becomes a field with the same name).

**Importing the AutoCAD title block (.DXF):** the **Import stamp .DXF** button brings a ready sheet
into the page. In AutoCAD, save as **ASCII DXF** (not binary). A **.dwg** is also accepted (see *Sheets*).

A **window** opens with what came in the file (size, pieces, layers) and four choices:

| | |
|---|---|
| **Size** | **1:1 — the file size** (the default: an A2 stamp comes in measuring the whole A2), *Fit to the sheet*, half or double |
| **Where** | **At the file coordinates** (the default when it fits: the stamp falls matched to the edges, as it was in AutoCAD), in the lower right corner, or in the center |
| **Explode** | on by default: each line, arc, text and hatch becomes a **sheet drawing**, which is selected, moved, edited and deleted one by one. Off, it comes in as **a group** (with scale, pen and position on the panel) |
| **Layers** | **all** the file's layers become project layers, with color and state (an off layer comes hidden); layer 0 gets the file name |

What the reader understands: **line, polyline (with curved stretch), old polyline, circle, arc,
ellipse, spline, hatch (with the file's pattern), text (at the CAD size), MTEXT, dimension, leader, solid
(filled) and blocks (INSERT)**, with rotation, scale, mirror and repetition, and each object's color. The **circle comes in as a circle** and the arc as an arc (not as a
polygon). The MTEXT text comes **clean** and **broken at the right width**, with accents in place
(AutoCAD files come in windows-1252, not UTF-8). What it cannot read is counted in the notice ("did not
understand 2 MESH"), without breaking the import.

Combine it with **Project Info**: write a text on top of the imported stamp with `#Proprietário 1`,
`#Rua/Av`, `{prancha}` and the filling stays automatic.

**Layout Book: sheets, masters and folders** (as in Archicad)

Open the Navigator on the **Layout Book** tab. The tree holds the folders, the sheets (each with its ID in front and its views inside) and the **Masters** folder. Below are the buttons and the **Properties** panel.

A new document already brings six blank masters: A4, A3 and A2 (NBR), in Portrait and Landscape. **A2 (NBR) Landscape** is the default. To add your title block, double click the master and draw on it. Saved projects and templates keep the masters they have.

| Button | What it does |
|---|---|
| **＋ Sheet** | creates a layout, with the default master |
| **＋ Master** | creates a Master Layout and opens its settings |
| **＋ Folder** | creates a folder to organize the sheets |
| **⚙** or **Settings…** | opens the settings of the selected item |
| **✕** | deletes the selected item; with no selection, the open sheet |

**Creating a master with the title block:**

1. Click **＋ Master**. The **Master Layout Settings** window opens.
2. In **Name and Size**, type the name (*A2 CITY HALL*), choose the **Size** and the orientation (**Portrait** or **Landscape**). Typing a measurement switches the size to **Custom**.
3. Type the **Margins**. **Printable area** shows what is left. On screen, the margin is gray and the printable area has a blue line; the margin does not crop what is published.
4. Choose the **Anchor Point**: if the size changes later, the title block stays in the same place relative to this point. For a title block in the bottom right corner, choose that corner.
5. In **Display Master Layout**, choose **Below Layout** (the usual) or **Above Layout**.
6. In **Drawing Placement**, choose **Automatically arrange new Drawings** or **Align and assign Drawings to a Grid**. **Arrangement Settings…** shows the direction and distances, or the grid's columns and rows.
7. Check **Set as default for New Layouts** so new sheets are born with it. The default master is underlined in the tree.
8. Click **OK** and draw the title block on the page: lines, texts and images, or **File ▸ Import…** ▸ **On the open sheet (the title block)**.

To make title block texts show each sheet's data, use `#ID do Leiaute`, `#Nome do Leiaute`, `#Leiaute Mestre`, `#Estado`, `#Código de Estado`, `#Comentário`, `#Modificado por`, `#Verificado por`, `#Aprovado por`, `#Revisão`, `#Descrição da Revisão` and `#Data da Revisão`, besides the **Project Information** fields. A blank sheet field prints nothing.

**Using the master on a sheet.** Choose one of these:

- select the sheet and choose the master in the **Properties** panel list;
- drag the sheet onto the master, or the master onto the sheet;
- open **Settings…** and choose it in **Master Layout**.

Everything drawn on the master shows on its sheets: lines, texts, blocks, **images** (the logo), hatches and dimensions. The page size comes from the master. Change the size in the master and its sheets change. To edit the title block, open the master: double click in the tree, **Open the Master Layout** on the sheet panel, or **Documentation ▸ Layout Book ▸ Open the assigned Master Layout**.

**Layout Settings** (select the sheet and click **Settings…**):

- **Identification and Format:** the automatic ID follows the Book order; **Custom ID** lets you type; **Do not include this Layout in the ID Sequence** takes the sheet out of the count. **Layout Name** and **Master Layout** are here too. With no master, the sheet chooses its own size.
- **Drawing IDs in this Layout:** prefix, style (1, 01, 001, A, a) and **Start at**, or **Continue** the sequence of the previous sheet. The ID shows in the tree. To see it in the view title, select the view and check **Show the drawing ID**.
- **Revision History:** **New Change** adds a line with the ID and today's date; **Add Change** brings one that exists on another sheet.
- **Layout Info:** Status, Status Code, Comment, Modified by, Checked by and Approved by.

**Organizing:** drag the sheet onto a folder to put it there, onto the top or bottom half of another sheet to change the order, and onto the project name to take it out of the folder. The automatic numbering follows. Deleting a folder does not delete its sheets. Double click opens.

> [!NOTE]
> Differences from Archicad: a sheet can have no master (old projects stay that way); the Revision History is a simple list on each sheet, without Issues; the folder does not change the numbering (in Archicad, the Subset can enter the ID); the Grid only places the drawings, it does not give the ID by cell; and there is no moving a Drawing between layouts through the tree.

**What updates by itself:** everything. The view is recalculated from the model every time the sheet
is opened, so moving a wall, changing an opening, renaming a zone or changing the roof slope already
appears on the sheet — including sections and elevations, which are also generated from the model.
What the sheet keeps of each view is only **which view, where on the sheet and at which scale**.

Sheets live inside the project file (`.ark`): opening the file tomorrow brings the sheets set up,
redrawn from the model as it is. **Ctrl+Z** undoes what is done on the sheet, as everywhere else.

### Exporting the model to IFC (BIM): translators for Archicad and Revit

**File ▸ IFC (BIM) ▸ Save as IFC…** (or **File ▸ Export ▸ The model in IFC (IFC4 / IFC2x3)…**) writes the whole project to **IFC**. As in
Archicad, the window asks for the **Translator**: **IFC4 — Archicad and Revit (editable elements)** (default: walls, slabs, columns and
beams as **extrusions**, which Archicad and Revit turn into native **Wall, Slab, Column and Beam**; doors and windows in an **opening**
that cuts the wall, with their real geometry), **IFC2x3 — Coordination View 2.0**, or **IFC4 — Reference View** (mesh only, for
checking). **Type Mapping**: **By Classification** or **By Element Type**. **Elements**: all, or only those on visible layers. Stories at
their elevation, layers, property sets, materials, classification, footings and piles, objects and spaces go too.

### Importing external IFC models (structure, plumbing, electrical) and seeing them inside the project

**File ▸ IFC (BIM) ▸ Import IFC Model…** (or **File ▸ Import…** with an .ifc) brings a model from another program as a **reference
model**: it shows in 3D and in the plan with the discipline colors, kept apart from your elements. 1. Choose the file. 2. **Disciplines**:
uncheck what you don't want (e.g. only the structure). 3. **Model Filter**: one row per class and discipline, to drop a class or change
its discipline. 4. **File's stories**. 5. **Position**: the file's coordinates or the site at the origin. 6. **Make the project transparent
in 3D**. 7. **Import**. **File ▸ Open** with an .ifc creates a new project with the file's stories. **In 3D**, click an external element:
the card shows its class, name, type, discipline, story, system, material, layer, classification, GlobalId and properties, with **Hide
this element**, **Hide the class** and **Only this discipline**. **File ▸ IFC (BIM) ▸ IFC Models in the Project…** manages each model:
show, opacity, colors, edges, plan display, position (X, Y, Z, rotation), disciplines, classes, stories, layers, **Reload…** and
**Delete**. The **Graphic Override** combination **IFC disciplines (colors)** paints each discipline. The model is stored compressed
inside the project file. It does not appear in sections, elevations and sheets yet.

### Element classification (Classification Manager)

As in Archicad, every element has a **Classification** from a **Classification System** (the factory one is **ARKITETUS
Classification**). It sets the element's **IFC Type** on export. **Assign:** select the element → Settings → **Classification and
Properties**. **Options ▸ Classification Manager…**: the tree with **Search**, **New…** (New Classification, New Classification in
Branch, New Classification System), **Duplicate**, **Delete**, and for each item the ID, Name, Description and the **IFC mapping**: IFC
Type, **By Parent**, Predefined Type and User Defined Type. Graphic Override rules can use a classification.

### Exporting the drawing (SVG)

The SVG buttons were removed (from the top on 01/10; from the section and elevation panel on 03/10): the
delivery is the **sheet**, as **PDF**, **DXF** or **DWG**.

The file is **vector and in paper millimeters**: opening it in the browser, in Inkscape, in
Illustrator or importing into AutoCAD, the drawing already comes at the right printed size.

What is a work mark **does not go to paper**: blue selection, grips, the story below in gray,
temporary dimensions and the cursor cross. The section mark, which is red on screen, comes out in the
drawing ink.

### SKETCH: selection window

With **Select**, drag in SKETCH, as on the plan:

- **to the right** (solid blue border): picks what is **entirely inside**;
- **to the left** (dashed green border): picks what the window **touches**, including the face it falls inside.

On the outer mesh, groups and components come in whole. With a group open (double click), its faces and edges come in. **Shift** adds; on an item already selected, it removes. Starting the drag on what is already selected, the drag stays the Move.

### Opening and saving as .skp (SketchUp)

**Save as .skp:** in **Save as**, choose the **SketchUp** type (or give a name ending in `.skp`). The file that comes out
**opens normally in SketchUp** — the house as geometry, split into **tags** (Walls, Slabs, Roof, Openings, Structure...),
with triangles in the same plane joined into clean faces; the SKETCH **furniture** with its components, groups, colors and
textures — and, stored inside it, the **whole ARKITETUS project** (in a 1-pixel image, the material of a hidden face on the
*ARKITETUS (dados)* tag; don't delete it in SketchUp).

**Opening a .skp** (in **Open**):
- one that **ARKITETUS saved** and nobody touched: the project comes back **exactly** — editable walls, dimensions,
  sheets, everything. The next **Save** writes back into the same .skp;
- one that was **changed in SketchUp** afterwards: the program asks — **OK** opens the project as it was in ARKITETUS (the
  SketchUp changes are left out; Save asks where to write, so as not to erase the SketchUp version); **Cancel** brings the
  SketchUp version as a 3D model in SKETCH, in a new project;
- **any** .skp (from 3D Warehouse, from a colleague): a new project with the model in SKETCH. Its file is never
  overwritten — Save asks where to write.

What is changed in SketchUp does not come back as walls: ARKITETUS does not turn geometry into walls and slabs. Use .skp
to **exchange** with SketchUp users; the working format is still `.ark`. The file is written in the SketchUp
2013–2020 format, which current versions open (and convert when saving). A "Purge unused" in SketchUp may take the
project data away: then the .skp opens again as a 3D model.

### Opening an AutoCAD or ZWCAD drawing (DXF and DWG)

**Open** also opens the AutoCAD, ZWCAD or BricsCAD file — an old project, a survey, a plan from another
office. It becomes a **new** ARKITETUS **project**, with the drawing on the Ground floor.

**Step by step:**
1. Click **Open** (at the top). In the file window, choose the **.dxf** or the **.dwg** (the list shows
   *ARKITETUS project or AutoCAD drawing*).
2. The drawing opens on screen, framed. The notice at the bottom tells what came in: how many drawings,
   blocks, texts, hatches, dimensions and layers — and the unit, if the file was in meters or centimeters
   (the program converts to millimeters by itself).
3. Check the **Layers** (at the top): they are all there, with the file's names.
4. **Save as** writes the ARKITETUS project (`.ark`). The AutoCAD file is not touched.

**What comes from the file, and how it ends up:**

| In AutoCAD | In ARKITETUS |
|---|---|
| **Layers** | **all** become project layers, with **name** and **color**; a layer that is off or frozen comes **hidden**, a locked one comes **locked**; its linetype applies to the drawings on the layer |
| Line, polyline (with curved stretch), circle, arc, ellipse, spline | **2D drawing**, with its own **color** (or the layer's, *ByLayer*) and **line style** (continuous, dashed, dash-dot) |
| **Blocks** (table, sofa, fixtures…) | the block goes to the project **library** (and the computer's) and each insertion stays an **inserted block**, with rotation, scale and mirror — **not exploded**. Use *Explode* on the panel when you want loose pieces |
| Linear **dimension** (horizontal, vertical, aligned) | **program dimension**: measures by itself, edits, stretches. The others (angular, radius) come in drawn |
| **Hatch** | **hatch** with the file's **exact pattern** (ANSI31, AR-CONC, brick…: the pattern lines come inside the DXF) and its color. Changing pattern, scale or angle on the panel switches to the program's patterns |
| Solid (SOLID) | **filled** area |
| Text and MTEXT | **text**, at the **size it had in AutoCAD** (there the height is the capital letter's), with the paragraph broken and spaced as in CAD |
| Paper space (layout) | left out: the **model space** opens. (A file with only the layout, like a title block, opens the layout) |

**The drawing unit (meters, centimeters or millimeters) is recognized by itself.** Many AutoCAD files are
drawn in **meters** (1 unit = 1 m) and say "millimeters" (or nothing) in the settings — opened literally, a
12 m house became 12 mm, a dot on screen. The program checks what the drawing **measures**:
- the **text height**: in an architectural drawing the letter is 4 to 150 cm in the model — in meters it is
  about 0.2; in centimeters, 20; in millimeters, 200;
- the **drawing size**: from 1 m to 3 km;
and uses the unit that makes both right. The notice says which one and why, e.g. *drawing in meters
(recognized by the text height — the file said millimeters), converted to millimeters*.
- A **sheet** drawn in paper millimeters (a sheet, a title block: letters of 1.2 to 15 mm on a sheet up to
  A0) opens at **1:1 scale** — the program's text and dimensions stay paper-sized. A sheet dimension that
  measures with a scale factor (the one of a 1:100 sheet) comes in **drawn**, with its number.
- An **object lost far away** (the line forgotten kilometers away, common in old files) no longer spoils the
  framing: the screen shows the main drawing, and so does **Fit**. The object stays in the project.

**AutoCAD dynamic blocks (visibility states).** A dynamic block keeps **all** its states — the car in
several colors, the table for 4, 6 and 8, the door open and closed — and shows only the chosen one.
ARKITETUS does the same: what AutoCAD keeps hidden does not show, and the dynamic block comes in as a
**block**, with its source name ("PORTAS_GERAL (1)", "MESAS QUADRADAS E RETANGULARES (1)" — the number
separates the different states the drawing uses).

**Changing the visibility state (like the block's little arrow in AutoCAD):**
1. Click the block (press **Esc** first if a command is running).
2. On the right panel, open the **Visibility state** list.
3. Choose the state — the list brings **all the block states, with the AutoCAD names** (on the door: *PORTA DE
   70*, *80*, *90*, *100*, *PORTA PNE*, *PORTA PIVOTANTE*; on the bed: *CAMA SOLTEIRO OPÇÃO 01*… *CAMA KING
   SIZE*), in the AutoCAD order. The drawing changes in the same place, with the same rotation and scale.
   **Ctrl+Z** undoes.
With several blocks of the same family selected, they all change together.

> A block that in the drawing was also stretched or flipped by the dynamic block's other parameters also
> appears as *"PORTA DE 70 (como no desenho)"* — the exact copy of that block. The other parameters (stretch,
> rotate, flip by the arrow) the program does not redo: change the state and use the panel's Scale, Angle and
> Mirrored.

**Heavy drawing, light screen.** When moving the mouse, the program redraws only the cursor, osnap and
preview — the rest of the screen is kept as an image, as ZWCAD does —, and mouse moves are merged into one
per screen frame. With an AutoCAD project drawing open, the mouse runs at 60 frames per second, also when
panning, zooming and drawing.

**DWG** opens the same way, with nothing to install: see *DWG: open and generate, with nothing to install*, below.

**Tips:**
- The program's text is **paper text** (like AutoCAD's annotative text): its height is computed from the
  project's plan scale (*Stories*). On the sheet, at the plan scale, it comes out at the CAD size.
- To bring **only the blocks** into the library, without opening a project, use **File ▸ Import…** with the destination
  **Blocks in the library** (see *Import*, below).
- To put a ready **title block** on a sheet, open the sheet and use **File ▸ Import…** ▸ **On the open sheet (the title block)** (see *Sheet*).

### Dragging a DWG in

Drag a **.dwg** or **.dxf** file from a computer folder onto the program screen:

- **on the plan, a worksheet, a detail, a section or an elevation**: the drawing comes in with its middle at the drop point, already selected (**M** moves);
- **on a sheet**: the title block window opens, the same as **File ▸ Import… ▸ On the open sheet (the title block)**;
- **in 3D and SKETCH**: the notice says where to drop.

**The unit is checked before it comes in**, as in Open: the program reads the file's unit, checks it by the size of the drawing and of the letters, and converts to millimeters. A 10 × 8 m house drawn in meters, centimeters or millimeters always comes in at 10 × 8 m. The notice tells the unit found.

### DWG: open and generate, with nothing to install

**DWG** is the AutoCAD format. ARKITETUS opens and generates DWG by itself, with a converter that comes inside the program and works without internet.

**To generate a DWG:**
1. Open the sheet.
2. In the Navigator, open the **Publisher Set**, create a set and choose the **DWG (one per sheet)** format.
3. Click **Publish**. The files go to the downloads folder, with the same hatches, dimensions, texts, blocks and layers as the DXF.

The file comes out in the **AutoCAD 2018** version, which AutoCAD 2018 or newer opens directly.

**To open a DWG:**
1. Use **File ▸ Open** for the drawing to become a project, or **File ▸ Import…** to choose the destination (blocks in the library, worksheet or new project).
2. Choose the **.dwg** file. AutoCAD versions R12, R14, 2000, 2004, 2007, 2010, 2013 and 2018 onward are accepted.

**Damaged file:**
- If nothing can be read, the program shows the error and the open project stays as it was.
- If only part cannot be read, it says how many objects were lost and asks whether to open the rest. Click **Cancel** not to open.

**The ODA File Converter is no longer needed.** If it is installed on the computer, the program only calls it when its own converter cannot handle a file.

The converter is built with **acadrust** (open source, MPL-2.0 license). The licenses are in `app/vendor/LICENCAS.txt`.

**The file check.** Every DWG or DXF, from any program, is checked when you open, import or drag it, similar to AutoCAD's AUDIT. The program fixes
by itself:

1. **Deformed hatches:** the outline with arcs that closed on the wrong side and became a giant circle over the drawing.
2. **Objects with nothing to draw:** lines with no length, circles with no radius and hatches with no area are removed.
3. **Invalid coordinates:** the lost object that stretched the whole drawing is removed.

If something was fixed, the notice on opening says how much, for example *file checked: 138 hatch(es) corrected*. The original file on your
computer does not change.

**The loading bar.** When you open, import or drag a DWG, a DXF or a PDF, a bar with the percentage and the file name appears in the lower left corner, as in ZWCAD. The file is read in the background, so the screen keeps responding while it loads. At the end the bar disappears by itself. Large files (hundreds of MB, even without PURGE) also open; the larger the file, the longer the bar stays.

### Import a PDF as a 2D drawing (like PDFIMPORT)

A drawing PDF (a sheet plotted by AutoCAD, ZWCAD, Archicad, Revit) comes into ARKITETUS as an **editable 2D drawing**: real lines, polylines, arcs, circles, solid hatches and texts, each one on the layer it had in the source program. It is AutoCAD's and ZWCAD's **PDFIMPORT**; in Archicad, it is **Explode** on a Drawing whose source is a PDF.

1. **File ▸ Import…** and choose the **.pdf** file.
2. In the **Import** window, choose the destination:
   - **In the open drawing (in the middle of the screen, selected)**: the drawing enters the open plan (or view), already selected, so you can move it with **M**;
   - **In the open sheet (the title block)**, if a sheet is open;
   - **In a new worksheet**, **As a new project** or **Blocks in the library**, as with DWG.
3. In **PDF drawing**:
   - **Page**: in a PDF with several pages, choose which one comes in (the size of each one is in the list);
   - **Drawing scale 1:**: a PDF is paper. At **1:50**, 1 mm of the sheet becomes 50 mm in the drawing, and the plan measures come out true. It starts with the plan scale; on a sheet it starts at **1:1** (paper mm);
   - **Layers**: **Use the PDF layers** (AutoCAD keeps the drawing layers inside the PDF: they become project layers, the ones turned off hidden), **Create layers by object type** (PDF_Geometria, PDF_Tramas and PDF_Textos) or **Everything on one layer (PDF)**;
   - **Texts (as editable text)** and **Fills (as solid hatch)**: clear them to bring only the geometry.
4. Click **Import**. The loading bar shows the progress.

**What changes from the PDF:**
- Arcs and circles become **arc** and **circle** again (in the PDF they are curves), and chained lines become **polylines** again.
- Texts are real, with accents, even in the fonts AutoCAD embeds without the character table (the program reads the font's own table).
- **Images** inside the PDF (photo logos, rasterized backgrounds) **do not come in**: the warning at the end says how many were left out. White paper strokes and fills are left out too.
- Text drawn as lines in the PDF (AutoCAD SHX fonts plotted as strokes) comes in as lines, not as text.

You can also **drag** the PDF onto the screen (it enters at the plan scale, page 1) or use **File ▸ Open** (the PDF becomes a new project).

### Door, window and gate types

The types follow the **Opening Types** in Archicad's Help. Each one has the plan, the elevation, the section, the 3D and the quantities.

**Doors:** pivot, 4-leaf folding, double-acting, with transom and sidelight, and pocket sliding door.

**Gates** (their own list): up-and-over at 2.50, 3.00 and 5.00 m, up-and-over with a wicket door, sectional, roller, sliding outside the wall, 2-leaf swing and pivot. All of them open in **Settings** with the **Door/Window Editor** tab, like doors and windows (the gate enters the Editor with its own material, iron).

**Windows:** sash, 1- and 2-leaf casement, 3-leaf sliding, sliding louvered with glass, tilt-and-turn and top-hung.

1. Pick the **Opening** tool (**E**). In the **Type** list, the gates are in the **Gates** group.
2. Click the wall to place the opening.
3. For pivot, double-acting, folding, pocket, sliding gate, up-and-over, sectional and tilt-and-turn, move the mouse and click again. The side of the wall sets where it opens (the up-and-over and the sectional rise to that side), and the half of the opening sets the hinge or pivot side. On the pocket door, that half picks the side of the wall the leaf disappears into.
4. To see it open in 3D, select it, click **Settings…** and, on the **Door/Window Editor** tab, type the **3D Opening**. Turning types open in degrees (up-and-over and sectional up to 90°). Sliding, rising and folding types open in % (sliding, sash, pocket, sliding gate, roller, folding). Changing a factory type creates a project type, as with any opening.

**How each one shows on the plan** (cut at 1.20 m above the floor):
- **Pivot:** the leaf open at 90° crosses the wall axis. The long part goes to the chosen side and the short part to the other, each with its arc.
- **Double-acting:** the leaf and the arcs on both sides.
- **Folding:** the leaves in a zigzag.
- **Pocket:** the closed leaf and, dashed, inside the wall.
- **Sliding gate:** the leaf outside the wall, closed and, dashed, open.
- **Up-and-over:** the dashed projection of the half that goes inside, with the X.
- **Sectional:** the sections lying under the ceiling, inside.
- **Sash:** the two sashes, each on its track.

**On the elevation:** the casement V, the tilt V on the tilt-and-turn, the top-hung V on the top-hung and the up-and-over, the X on the pivot, a V on each folding leaf and the roller gate slats (one every 10 cm). In the Editor, the **Slats** fill also works for any part, and goes into the quantities (Opening parts).

> [!NOTE]
> Differences from Archicad: the types are ARKITETUS's own, computed from the sizes, not Archicad's library parts. The top-hung opens like the projecting window (hung at the top). In 3D, the up-and-over turns at the middle and rises; the sectional lies down whole, without folding section by section; the roller has no roll box.

### Door and Window Editor (like Archicad's Custom Settings)

The Editor creates a door or window **type** calculated from its sizes: the frame and the sash **do not deform** in any opening, and only the parts grow or shrink. When you save, all openings of that type follow. A size you changed on a placed opening stays its own.

**Step by step**
1. **To create a new one:** **Modeling ▸ Door and Window Editor…** (or **New Door or Window…** in the Library Manager). **To edit one already in the project:** see just below.
2. On the **Door/Window and Opening** page: name, category, opening type (hinged, sliding, fixed, awning), width, height, sill and number of leaves.
3. On the **Frame and Sash** page: frame width and depth, sash width and mullion width.
4. **In the drawing, click a leaf.** It is marked and the small palette appears: **divide vertically**, **divide horizontally** or **merge**. Only that part changes. Click one of the new parts to divide again.
5. **Drag a mullion** to change the proportion, or type the **Part width** and **Part height** on the **Sash Type** page. That page also has **Divide into** (how many parts), the **Grid** (columns and rows at once) and **Uniform Sashes** (all leaves alike).
6. **Save type** writes to the Embedded Library. **Save and place** opens the Opening tool: click the wall. **Cancel** discards what was done.

The type appears in the **Opening** list with "(tipo)" in its name. The plan uses the symbol of the opening type, with the swing on a hinged door; section, elevation, 3D, sheet, PDF, DXF and SVG show the divisions.

**Each part has its own fill, material and opening mode.** Click the part and, on the **Sash Type** page:
- **Fill:** Solid leaf, Glass, Louver or Empty. When you divide, the new parts start like the one divided.
- **Material:** Wood, Aluminum, Iron, PVC or **Glass** (a glass leaf). The leaf's sash follows its material. Project finishes (tile, paint) do not go on a leaf. The frame material is on the **Frame and Sash** page.
- **Opening mode:** Same as the opening, Fixed, Hinged (on the left or on the right), Awning, Hopper or Pivoting. Elevation and section show the dashed V of each part.

Example, the door with transom and sidelight: create a **Fixed** door, divide vertically and leave one part as glass. In the other, divide horizontally, leave the top one as glass (the transom) and the bottom one as **Solid leaf**, **Hinged**.

**On plan**, the opening is cut at 1.20 m from the floor: a hinged part at that height gets the swing across its width, and the transom does not appear. An **Empty** part shows what is behind it, in elevation, section and 3D. **Flip hinge** mirrors the whole opening: the parts change sides. **Flip side** changes which side it opens to. **Quantities** have the **Opening parts** table, with the area by fill and material. **For now** the type does not enter IFC.

**Opening in 3D:** on the **Door/Window and Opening** page, the **Opening Angle in 3D** opens the whole leaf (on sliding ones it is **Opening in 3D**, in %). For a part with its own opening mode, use its **Angle in 3D**. Plan, elevation and section keep the usual symbol.

**Editing an opening already in the project**
1. Select the door or window and open **Settings** (the button on the Infobox, or **Open in the Editor…** in the panel).
2. Click the **Door/Window Editor** tab: it is the same Editor, with the sizes of this opening.
3. Make the changes and click **OK**. **Cancel** discards everything.

As in Archicad, the change applies to the selected opening. If others use the same type, **Apply to:** appears: **This opening only** (it gets a type of its own) or **All N of this type**. A factory opening becomes a new type. Every factory door, window and gate opens in the Editor (the **1-leaf sliding door**, since 11/19/2026, as **Sliding outside the wall**, with 1 leaf); only the free opening and a model saved with **Save Selection as** do not. **Difference from Archicad:** there doors and windows are GDL objects with many more pages; here you have the pages that matter for what the program draws, and you divide by clicking the leaf (an idea from the Lapin program, MIT license, code written here). **Save Selection as ▸ Door** stays the same, for free forms, and stretches the model in the opening.

### Libraries and Objects: saving what you drew (as in Archicad)

Everything you save stays in one place: the **Library**, in **File ▸ Libraries and Objects**. 3D objects, 2D blocks and custom doors and windows live together; each one can go in a folder.

**Saving an Object (2D or 3D):**

1. Select the elements: walls, slabs, columns, beams, roofs, stairs, or 2D drawings, texts and hatches. You can mix them.
2. **File ▸ Libraries and Objects ▸ Save Selection as ▸ Object…**
3. Type the **Name**. In **Folder**, keep the *Embedded Library* (it goes with the project file) or type a **New Folder**. Check **Also save on this computer** to see it in future projects.
4. **Save**. The selection stays where it was, as in Archicad: the original does not turn into anything else.

The top view of the 3D elements becomes the plan symbol. If you also selected 2D drawings, they are the symbol: draw the symbol you want and save it together with the volume.

**Placing:** **Object** tool (<kbd>⇧B</kbd>, in the *Modeling* group), choose the item in the list, set **Scale**, **Angle** and **Mirror**, and click on the plan. Once selected, it moves, copies, rotates and mirrors like any drawing, and it shows up in **3D, sections, elevations and on the sheet**. In **Settings**, the **Base elevation from the floor** raises the object (a tall cabinet, a lamp). Stretching by scale distorts the model, as in Archicad.

**Saving a custom Door or Window:**

1. Model it with the normal elements. The Archicad Help recommends drawing it **lying on the XY plane**, with the width along X and the height along Y.
2. Select the pieces and use **File ▸ Libraries and Objects ▸ Save Selection as ▸ Door…** (or **Window…**).
3. In **Plane of the host wall**, choose **Horizontal** (drawn lying down) or **Vertical** (drawn upright).
4. **Save**. It joins the **Opening to insert** list of the **Opening** tool, with "(biblioteca)" in the name. Place it like any opening: the program cuts the hole and **stretches the model to the opening's width and height**.

Deleting a door or window that is already placed does not leave a stray hole: the opening stays, with a factory door or window.

**Library Manager** (**File ▸ Libraries and Objects ▸ Library Manager…**, or the button in the Object tool panel). As in Archicad, it has two tabs:

- **Libraries in Project:** the **Embedded Library** (stays in the project file and goes with it to any computer) and **On This Computer** (stays in this browser and shows in every project), with the location, number of items and size. Double-click opens the contents.
- **The library contents:** on the left, **search** and the **folder tree**, with **+ New Folder**. In the middle, the items as **Icons** or a **List**, with the filters **All, Objects, 2D Blocks, Doors, Windows**. On the right, the item's information.

**To use an item:**

1. Click it. The **preview** appears on the right, in **3D** or **Plan**, with the size and the **placed instances** in the project.
2. Click **Place in the project** (or double-click the item). The right tool opens: **Object**, or **Door/Window** for doors and windows.
3. Click on the plan (or on the wall, for a door or window).

**To organize:** change the **Name** and **Folder** on the right (changing the folder **moves** the item). On the right of the **toolbar** are **Duplicate**, **Export** (this item only) and **Delete**, for the chosen item. **Also keep on this computer** takes the item to the next projects; **Bring into the project** does the opposite.

On the left of the **toolbar** are **Import file…**, **Blocks from DXF/DWG…**, **Save Selection as Object…** and **New Door or
Window…**. In the **footer**, next to **Close**, are **Export library…**, **Import library…** and **Clean up library…**. With a placed object selected, **File ▸ Libraries and Objects ▸ Show in Library Manager** opens right on it.

### Parametric furniture: beds, sofas, chairs, tables, bathroom and kitchen

Since 17 Nov 2026 the Library Manager has a third library, **Furniture**, which comes with the program. The pieces are calculated from
their sizes, like the objects of the Archicad library: changing the width **rebuilds** the piece (the leg keeps the same thickness)
instead of stretching the drawing. Each one has the **plan symbol** (for the sheet, PDF and DXF) and the **3D model**, with the chosen
wood and fabric.

The ready-made items, in folders: **Bedroom** (Single bed 0.88 × 1.88, Double 1.38 × 1.88, Queen 1.58 × 1.98 and King 1.93 × 2.03),
**Living room** (2- and 3-seat sofa, Armchair), **Dining** (Chair, Table, Dining table with 4, 6 or 8 chairs, Round table with 4
chairs), **Bathroom** (Toilet with tank, with flush valve, wall-hung and accessible with NBR 9050 grab bars, Washbasin with vanity, Shower
enclosure, Bathtub) and **Kitchen** (Kitchen sink with cabinet,
Double-bowl sink, 4- and 5-burner range, Two-door refrigerator). The front of each piece is at the bottom of the plan; the wall side (the
toilet tank, the faucet, the shower) at the top.

**To place a piece of furniture:**

1. Open the **Library Manager** (**File ▸ Libraries and Objects ▸ Library Manager…**, or the button on the Object tool panel). On the
   **Libraries in Project** tab, **double-click** **Furniture**.
2. Click the piece and **Place in project**. The **Object** tool opens with it. (Another way: in the **Object** tool, choose the piece
   in the **Furniture** group of the **Object** list.)
3. On the panel, under **Custom Settings**, set the sizes and materials. They apply to the next ones you place.
4. Click on the plan: the clicked point is the piece's **lower corner** (for the table, the lower corner of the set with the chairs).
   **Angle** and **Mirror** are on the same panel.

**Rotating before placing (since 11/20/2026):** with the Object tool, the piece follows the cursor; press **Tab** to turn it 90° at a time
(**Shift+Tab** goes back) and click where you want it. The panel's **Angle** shows the rotation.

**Stretching on the plan (since 11/20/2026):** select the piece; a **hotspot** appears at the middle of each side. Click it, move the mouse
and click again (or type the distance): that side's size changes and the opposite side stays put. The piece is **rebuilt from its sizes**
(never stretched), within each field's range. It works for: **Bathroom** (shower enclosure, bathtub and washbasin with cabinet; not the
toilet), **Kitchen** (all), **Dining** (only the table; the round one by its diameter), **Bedroom** (all: the bed by its length) and
**Living room** (all; on the L-shaped sofa, the front stretches the L's length). Landscaping is still changed in Settings.

**To change a piece already on the plan:**

1. Select it and open the **Settings** (Ctrl+T, or the Info Box button).
2. Under **Custom Settings**, change what you want and click **OK**. The piece is rebuilt in place. With several pieces of the same
   type selected, the changed field applies to all of them, and each keeps its other values.

What can be changed on each:

| Piece | Custom Settings |
|---|---|
| **Bed** | mattress width and length, mattress height, headboard (yes or no) and its height, pillows (1 to 3), wood, bedspread color |
| **Wardrobe** | **Shape**: **Straight**, **L (corner)** or **U (walk-in)**; on the L and U, the **Side length** (and, on the L, the **L side**: right or left), with a closed corner module and the doors facing into the room; width, height, depth, **Doors** hinged or sliding, **Number of doors** (hinged, 1 to 8, in pairs with the hinge on the outside; sliding, 2 to 4 leaves on two tracks), **Drawers** at the bottom and **Top cupboard** (hinged), **Door swing in plan** (the leaf at 90° and the arc), wood, **Handle** (chrome, black or none: a finger pull) |
| **Sofa** | **Shape** (straight, with chaise or corner, L-shaped), seats (2 to 5), width, depth, **Length of the L** and **Side of the L** (right or left), height, seat height, arms, fabric color, leg wood |
| **Armchair** | width, depth, height, seat height, arms, fabric color, leg wood |
| **Chair** | width, depth, height, seat height, upholstered seat, wood, upholstery color |
| **Toilet** | model (with attached tank, with flush valve or wall-hung with the tank built into the wall), width, depth, seat height, tank height, grab bars (side and back, 0.80 m, 0.75 m above the floor; check the position in NBR 9050 for your case) and the side of the side bar |
| **Washbasin** | width, depth, height, cabinet (yes or no), top (black granite, white marble, stainless steel, white lacquer), cabinet wood. The drop-in bowl is real (since 04/12/2026): the countertop has the hole, the porcelain rim and the basin going 15 cm down, with the drain at the bottom |
| **Shower enclosure** | width, depth, glass height; **Glass**: in front, in front and on the left side, or in front and on the right side (as seen from the front); **Shower on the wall**: back (facing the glass), left or right, with the arm and the head in the plan; **Shower height** |
| **Bathtub** | width, depth, height |
| **Kitchen sink** | **Model**: against the wall or **Island**; width, depth (up to 1.40 m), height, **Bar overhang for stools** (on the island: the top extends behind the cabinet), bowls (0, 1 or 2; with 0, just the counter), **Cooktop** (none, 4 or 5 burners, on the top), **Cooktop position** (right end, left end or middle; the bowls go to the largest free stretch), **Backsplash** (none, at the back, at the back and on one side or both, in the top's stone, only when against the wall) and the **Backsplash height**, cabinet, **Cabinet front** and **Cabinet back** (doors, plain panel or open, with the shelf: the island with doors on both sides), **Handle** (none, finger pull, chrome, black, aluminum profile), **Countertop down the sides** (left, right or both, to the floor, in the top's thickness), top, cabinet wood |
| **Wall cabinet** | width, height, depth, **Cabinet bottom height** (from floor), **Doors** hinged, lift-up, sliding or none (niche), **Number of doors**, **Doors of** wood, framed glass or white lacquer, **Handle** (none, finger pull, chrome, black, aluminum profile; at the bottom of the door), shelves, wood. In plan, dashed (above the cut plane) |
| **Range** | 4, 5 or 6 burners, width, depth, height, finish (stainless steel, white, black) |
| **Refrigerator** | width, depth, height, two-door (freezer on top), finish |
| **Barbecue** (folder **Gourmet area**, since 04/12/2026) | **Model**: **masonry** (the base down to the floor, with the firewood niche) or **suspended** (fixed to the wall, no base); **Side opening (cantilevered chimney)**: the opening also goes round the left side, the right side or **both sides**, with no corner pillar, and the upper body is cantilevered over it (the **floating** barbecue); **Firebox lining** (firebrick, black granite, or granite with a firebrick back: with granite, a granite frame under the lintel); width, depth, **Firebox height** (from the floor), **Opening height**, **Hood** (truncated pyramid or straight) and its height, **Top part** (with chimney, or **closed straight to the top**, no chimney: the whole body goes up), **Bottom part** (open: the niche, or free on the suspended one; **closed down to the floor**, or closed **with the small door** for the firewood), **Top of the chimney or of the closure** (from the floor: take it to the ceiling or above the roof), **Cladding** (exposed brick, painted plaster, stone, exposed concrete, wood-look porcelain tile, white marble-look porcelain tile, black granite), **Grill**, **Counter beside it** (none, left, right or both) with each one's width and the top. The firebox is lined with firebrick. On plan: the outline, the firebox, the grill, and the hood and chimney dashed (above the cut) |
| **Table** | rectangular or round, width (diameter if round), depth, height, chairs (0 to 10, around it and facing it), wood, glass or white lacquer top, wood, chair upholstery color |

The woods are the same as for doors and windows, each with its own grain. Only the **sizes** go in the project file: the drawing is
rebuilt on opening, so the file stays light. **Picking the piece** (since 18 Nov 2026): it is selected on the plan, in sections, elevations and 3D, and the object snap takes the
corners, edge midpoints, circle centers and edges of every part of its drawing. Difference from Archicad: the pieces are ARKITETUS drawings (no outside models) and have
no hotspots to stretch; the sizes are typed in.


**New on 11/30/2026:** in the **Bedroom** folder, the **Corner wardrobe (L)** and the **U wardrobe (walk-in)**. Step by step: in the Library
Manager, **Bedroom** folder, choose one of them and **Place in project**; in the **Custom Settings**, the **Shape** (Straight, L, U), the **Side
length** and the **L side**; click on the plan at the lower-left corner of the set (**Tab** turns it 90° before the click). The front hotspot
stretches the sides. In the **U** (since 04/12/2026), each end has its own hotspot: pull the left or the right one and the other stays (in the Settings, **Length of the left side (U)**; empty = the same as the right). Any wardrobe becomes L or U by the Shape, and back. At the corner, the module is closed (the X in plan), and the leaf next to
it has its hinge away from the corner, so the doors of the two walls do not hit each other.

**New on 11/19/2026:** in the **Bedroom** folder, four **wardrobes** (2 and 4 hinged doors, the latter with drawers, and 2 and 3 sliding
doors), all configurable; in the **Kitchen** folder, the **Kitchen island with sink and cooktop** (it is the Kitchen sink with the **Island**
Model: any sink becomes an island, and back, in the Custom Settings, like Archicad's parametric objects). In the **Shower enclosure**, the
glass and the shower wall can be chosen: with the glass facing the bathroom, the shower can be on the side wall instead of the window wall.

**To place an island in front of the sink:**
1. In the Library Manager, under **Furniture ▸ Kitchen**, click **Kitchen island with sink and cooktop** and **Place in the project**.
2. In **Custom Settings**, set the width, depth, **Bar overhang for stools** (0 removes it), **Bowls** (0 leaves just the counter) and the
   **Cooktop**.
3. Click on the plan. The front of the island (the cabinet doors) is at the bottom of the plan; the overhang at the top. Turn it with
   **Angle** or **Rotate** (R).

**To change the shower side:** select the enclosure, open **Settings** and, in **Custom Settings**, choose the **Glass** (in front; in
front and on the left side; in front and on the right side) and the **Shower on the wall** (back, left or right). The side is as seen
from the front, through the glass.

**Mirroring furniture** (fixed on 11/19/2026): the mirrored piece lands on the exact reflection of the original across the axis, with
the toilet tank, faucet and shower on the right side, in plan, 3D, section and DXF. The same error affected every library object (and
the rotated column and the 3-pile cap): all fixed.


**New on 11/19/2026 (2nd list):** in the **Kitchen** folder, four **wall cabinets** (2 hinged doors, lift-up, with glass doors and with
sliding doors); in the **Kitchen sink** (and island), the **Cabinet front** and **Cabinet back** (doors, plain panel or open), the
**Handle** and the **Countertop down the sides**. **Every piece of furniture is placed on the Furniture layer** (parametric and objects
with a 3D model; AutoCAD 2D blocks stay on 2D Drawing); in older projects the layer is created on opening and the furniture that was on
2D Drawing moves to it. In **Layers**, the **Furniture** row of the "new elements" list changes it.

**To place a wall cabinet:**
1. In the Library Manager, under **Furniture ▸ Kitchen**, click the wall cabinet and **Place in the project**.
2. In **Custom Settings**, set the sizes, the **Cabinet bottom height** (1.50 m by default; the lift-up one, 1.80 m), the **Doors**, the
   **Handle** and the door finish.
3. Click on the plan with the front facing the room (the back, at the top in the plan, against the wall). In plan it is dashed, with the
   diagonals; in 3D, section and elevation, at the right height.

### Landscaping: trees, palms, shrubs and hedges (2D only)

Since 11/19/2026, the Library Manager has the **Landscaping** library, which comes with the program, next to Furniture. The pieces are
drawn here, parametric like the furniture, **2D only**: they appear in **plan**, **elevation** and **section**, and come out the same on the
layout, PDF and SVG (vector, sharp at any scale). **They don't appear in 3D**, and the project file stores only each piece's values (a few
bytes; the drawing is rebuilt on opening).

Ready items, in folders:
- **Trees**: rounded crown, visible branches, clustered crown, small ornamental and **cypress**;
- **Palms**: the palm, a small areca-like one, the **coconut palm** (curved trunk, drooping fronds) and the **banana plant** (broad leaves);
- **Shrubs and ground covers**: shrub, flowering shrub, ground cover, ornamental grass and **hedge** (at any length).

People and cars left the library on 30 Nov 2026 (user's request); those already placed in a project are still drawn.

**Two choices in each piece** (in Custom Settings):
- **Drawing**: **Hand-drawn** (cloud-like crown, loose line, like a landscape architect's sketch) or **Geometric** (clean circles and lines,
  uniform line weight);
- **Color**: **Colored** (colors, light and the shadow on the ground) or **Black and white** (linework only, for permit drawings).

**To place a piece:**
1. Open the **Library Manager** and, under **Libraries in Project**, **double-click** **Landscaping** (or, in the **Object** tool, pick the
   piece in the **Landscaping** group of the list).
2. Click the piece and **Place in the project**.
3. In **Custom Settings**, choose the **Model**, **Drawing**, **Color**, sizes, the crown (clothes, car) color and the **Variation** (each
   number changes the drawing: two equal pieces don't come out identical).
4. Click on the plan: the clicked point is the **center** (the trunk, the person, the middle of the car). Turn it with **Angle** or
   **Rotate** (R): the car and the hedge run along the angle.

**To change the style of many at once:** select the pieces (or all of them, with Quick Selection), open **Settings**, change the **Drawing**
or **Color** and click **OK**: each piece keeps its size and variation.

**In elevation and section** comes the **silhouette** seen from the front, standing where the piece is and at its height, with the same
drawing and color. It hides what is behind it (a tree in front of the house hides the wall lines) and is hidden by what is in front (a tree
behind a wall shows only its crown above it). The **car** and the **hedge** appear **from the side** when they run along the view and
**from the front** when they point at the viewer. In section, only pieces within the section depth appear.

The pieces are placed on the **Landscaping** layer. Difference from Archicad: there vegetation and people are GDL objects with a 2D symbol
and a 3D model; here they are drawing only (the user's request: a clean 3D and a light file), and the elevation is drawn by the program, not
projected from a model.

### The AutoCAD sketch becomes the plan

Draw the sketch in AutoCAD (or ZWCAD) with the layers below, save it as DWG or DXF, and ARKITETUS draws the plan by itself on the open story.
The drawing can be in meters, centimeters or millimeters: the unit comes from the distance between the wall faces.

| Layer | What to draw | What it becomes |
|---|---|---|
| **PAREDE15**, **PAREDE20** | the **two faces** of each wall (parallel lines or polylines), 15 or 20 cm apart | **Basic** walls (one fill) of 15 and 20 cm. A wall drawn with another thickness comes in with the drawn size, and a warning says which |
| **PORTA** | after opening the gap with **TRIM** on both faces, a line in the gap, with the **door width** | 80 and 90 cm: the wooden door; 100 cm: the single sliding door at 1.00 m; wider: the 2-leaf glass sliding door. The door opens into the room with fewer doors (the bedroom, the bathroom), hinged on the corner side |
| **JANELA** | the **two lines crossing the wall** (the window ends) and **one line on the axis** joining them; the wall faces stay whole | the sliding window (4 leaves from 2.00 m) 1.20 high with a 1.10 sill; in the bathroom, the awning window (0.60 high, 1.50 sill) |
| **TXT_AMBIENTE** | the **name** of each room, inside it | a **Zone** with the name and a **floor** (slab) per room. Two names in the same room (living and kitchen) split the zone; the floor stays one |
| **LINHA_PISO** | the **lines closing the open side** of a room without a wall (garage, porch, laundry) | the missing side of the outline; the line does not stay in the drawing |
| **PISO** (or LINHA_PISO) | a **closed polyline** around the whole floor of the open room | the **exact outline** of the floor and the zone (it wins over the walls) |
| **TERRENO** | the lot outline (closed polyline or lines that close) | the **Lot (Site Boundary)** |

Step by step:
1. Open the story where the plan goes (for example **0. Ground Floor**).
2. **File ▸ Import…**, choose the file and mark **Sketch → plan**. Click **Import**.
3. The plan appears framed on screen; the message counts the walls, doors, windows, zones, floors and the lot, and says what it did not
   understand (a door line outside a wall, a name outside a closed room).
4. Everything comes in as **one step**: **Ctrl+Z** undoes the whole import. Afterwards each element is edited like any other.

### Import: one place for all files

**File ▸ Import…** accepts **DXF, DWG, OBJ, STL, GLB, glTF and SKP**. Choose the file and the program asks for the destination, according to the type:

| File | Destinations |
|---|---|
| **DXF, DWG** | **Blocks in the library**, **On a new worksheet** (reference) or **As a new project** |
| **OBJ, STL, GLB, glTF** | **Library object** (the plan symbol comes from the top view) or **In SKETCH** (to model over it) |
| **SKP** | **In SKETCH** |

After importing to the library, the Object tool is ready: just click on the plan. **Open** still opens projects and AutoCAD drawings as always.


**The project always as small as possible** (17 Dec 2026, like AutoCAD's PURGE, by itself): a DWG brings the definitions of all its blocks, even
the ones the drawing does not use. On **Save**, the `.ark` file carries only the blocks still in the drawing (deleted and never-used ones are left
out; library items, doors and windows and furniture always stay). An old project shrinks when opened and saved again.
### Block: your AutoCAD library inside the project

The **Object** tool (**⇧B**, in the *Modeling* group) inserts on the plan the furniture blocks you
have in AutoCAD — without losing years of library.

1. **File ▸ Import…** (destination *Blocks in the library*), or **Import Blocks from DXF/DWG…** in the Library Manager, reads the file and keeps the drawing in the library:
   - a file that **defines blocks** (the normal in a furniture library) brings each block with its name;
   - a file where the furniture was **drawn loose** (without becoming a block in the CAD) comes in
     whole, with the file name. It is the most common case for those who draw the furniture and save
     it as DXF;
   - the **internal CAD blocks** — `_DotSmall`, `_Oblique`, `*Model_Space` and relatives, which every
     file brings for dimension ends and point styles — stay out.
   - **dynamic blocks** come in with **all their visibility states**, with the AutoCAD names — on the panel
     of the inserted block, the **Visibility state** list changes the state (see *Opening an AutoCAD drawing*).
   The notice says the **size** of each block that came in. A file made in **meters** and marked as
   millimeters is recognized by the text height and comes in at real size; if the file has no text and the
   block comes in at 1 × 1 mm, put **1000** in *Scale* when inserting, or save the DXF in mm. DWG also comes
   in.
2. Choose the block on the list, adjust **Scale**, **Angle** and **Mirror**, and **click on the plan**:
   it follows the mouse in blue and stays at the click.
3. The inserted block is **a single object**: it selects with one click, **moves, copies, rotates and
   mirrors** like any 2D drawing, and is deleted with **Del**. To change its lines, select it and click
   **Explode** — then it becomes loose lines, arcs, hatches and texts.

**Where the block is kept (the two shelves):**

- **On this computer** — every imported block stays in the browser and appears on the list of **all
  the next projects**, in the *Kept on the computer* part. It is your library.
- **In the project** — when you insert the block, its drawing also enters the project file. So the
  sheet never depends on the machine's library: the file opened on another computer draws the same.

**Export library…** writes everything to a `.json` file and **Import library…** brings it back — it is
how to take the library to another computer or keep a backup copy. The dynamic block states go along.

**On the sheet:** the Object tool works the same. A library block
is drawn in real millimeters — a sofa is 3,000 mm —, and on the sheet the measure is paper: with *Scale* at 1,
a block **larger than half the sheet** comes in at the project's **plan scale** (1:50 = 0.02), and a small one
(a symbol, a title block piece) at 1:1. For another scale, change *Scale* before clicking, or on the inserted
block's panel. **Delete** also removes the insertions from the sheet.

### Creating a block from what you drew

Drew a piece of furniture on the plan (or brought a DXF and exploded it to adjust)? Select the pieces —
2D drawings, texts and hatches — and use **File ▸ Libraries and Objects ▸ Save Selection as ▸ Object…**.
The drawing goes into the library and the original stays as it is, as in Archicad. The insertion point is the
lower left corner of what was selected. Giving the name of an item that already exists, it is **redefined**. **Ctrl+Z** undoes.

### Cleaning the library (the "purge")

**Opening a DWG or DXF no longer fills this computer's library** (since 17 Nov 2026): the file's blocks stay only in the project. In
**File ▸ Import**, the **Also save in the block library** box comes unchecked. The 2D blocks that files opened before had left in this
computer's library were removed once, automatically, when the program opened (saved doors, windows and objects stayed).

**Clean library…** opens the window with **all** the blocks: the name, **where it is** (only in this
project, only on the computer, or in both), the size, how many pieces it has and **how many
insertions** exist in the project. Check the ones you no longer want (or click **Select all**) and click **Delete the checked
ones**; **Check the unused ones** does the checking by itself, to clean at once what was left from old
imports (that is how you remove the `_DotSmall` and company that old CAD files left on the list).

Deleting removes the block **from both places** — from the project and from this computer. If it is
inserted, the program warns how many insertions go along. **Ctrl+Z** returns what left the project (the
computer's library does not come back through undo).

**Where they are kept:** in the browser's own storage (the key `arkitetus:blocos`), per computer and
per browser — that is why a block imported in another project keeps appearing in a new project, and
why it does not go along when you take the project file to another machine (for that use **Export
library…**).

**Delete** (in the Library Manager) removes only the block chosen on the list, also from both places.

## Preparing the project for the structural calculation

The project goes to the structural calculation (VigaWeb Pro, or another program through IFC) with what **bears load** and what **only weighs**. Here is how to tell each element, check it by color and export.

### What the Structural Function is

Every column, beam, slab, foundation, stair and wall has a **Structural Function**, as in Archicad:

- **Structural Element**: bears load and goes to the calculation as structure. Examples: the column, the beam, the grade beam, the pile cap, the bored pile, the floor slab of the upper stories and the ceiling slab.
- **Non-Structural Element**: does not bear load. Examples: the partition wall, the plaster cornice, the sunshade and the ground slab (the floor slab on the ground).

What does not bear load can still **weigh**: the partition wall and the roof are not structure, but their weight goes to the beams and slabs. The ground slab and the cornice stay out of the calculation.

**To change it:**

1. Select the element (or several).
2. Open the **Settings** and the **Classification and Properties** section.
3. In **Structural Function**, choose **Automatic**, **Structural Element** or **Non-Structural Element**.
4. On walls and roofs, the **Count the weight in the structural calculation** box says whether their weight goes to the calculation.
5. **OK**. **Ctrl+Z** undoes it.

> [!IMPORTANT]
> An element marked wrong takes the wrong load to the calculation, both in IFC and in the VigaWeb Pro file. Check it by color before exporting.

### What Automatic decides on its own

With **Automatic** (the default), the program decides by the element type. Next to it, it shows the result, for example *Automatic: Non-Structural Element (ground slab)*.

| Element | Automatic |
|---|---|
| Column, beam, grade beam, pile cap, bored pile, stair | Structural Element |
| Beam or column with a cornice, molding or sunshade profile | Non-Structural Element (out of the calculation) |
| Floor slab on the ground floor (the lowest, not counting the Foundation) | Non-Structural Element: ground slab (out of the calculation) |
| Floor slab of the other stories and ceiling slab | Structural Element |
| Wall | Non-Structural, but the weight counts; classified as *EST.PAR Structural wall*, Structural Element |
| Roof | Not structure, but the weight counts |
| Column, beam or slab classified outside the *Structural elements* | Non-Structural Element |

**When to change it by hand:** a beam that is only decorative (Non-Structural), a column that is only ornamental (Non-Structural) and, on sloping land, a slab of an upper story that also rests on the ground (Non-Structural: it is a ground slab). The choice made by hand always beats Automatic.

### Checking by color

1. On the bottom bar, in **Override**, choose **Função Estrutural (conferir pela cor)**.
2. In the plan, what bears load turns **red**, what only weighs turns **blue** and what stays out of the calculation turns **gray**.
3. Open the **3D**: it comes painted in the same colors, so a column, beam or slab marked wrong shows at once.
4. To go back to the usual drawing, choose **No override**.

> [!TIP]
> The **Structural Function** criterion is also in the Graphic Override rule editor (*Options ▸ Graphic Override…*), to create your own colors.

### The brick, the plaster and the roof weight

Each wall's weight depends on the **block** and the **plaster** (NBR 6120). In the wall **Settings**, choose the **Brick** (the type, standing or lying). What remains of the wall thickness is the plaster, half on each side. In a composite wall, the block is the masonry layer. With no brick chosen, the weight goes blank, to be entered in VigaWeb Pro; the program never guesses a value.

The roof weight is in its **Settings**, in **Roof weight (kN/m²)**, per square meter in plan and with the roof structure. Empty, the tile value from NBR 6120 (Table 6) applies:

| Tile | Weight (kN/m²) |
|---|---|
| Ceramic | 0.85 (German and colonial; others, 0.70) |
| Fiber cement | 0.40 |
| Metal | 0.30 |
| Concrete, shingle, glass | the standard has no value: enter the weight |

The roof live load (0.25 to 0.50 kN/m²) is not entered here: VigaWeb Pro adds it.

### Exporting to VigaWeb Pro

1. **File ▸ Export ▸ To VigaWeb Pro…**
2. The window shows **what goes**, with the quantities: columns, grade beams, beams, slabs, walls and roofs (the weight), foundations and stairs.
3. It also shows **what is left out** and why. For example: "11 × Slab: ground slab".
4. **To check** lists the problems found, each with a **Select** button that shows the element in the plan. The problems are:
   - a beam or wall shorter than 10 cm (a drawing leftover: it is left out);
   - a beam end that reaches neither a column nor another beam;
   - a wall with no beam under it;
   - a slab with fewer than two sides on beams;
   - a column with no foundation or other column under it;
   - a foundation with no column;
   - a wall whose thickness does not match the block;
   - a roof with no tile weight;
   - two identical elements in the same place.
5. The **Take the foundations**, **Take the wall weight** and **Take the roof weight** boxes come checked. With the foundations, VigaWeb Pro can check whether the pile caps and piles drawn carry the load, or size everything again.
6. **Save .vigaweb**. The warnings do not prevent the export.

> [!NOTE]
> What is not in the drawing is entered in VigaWeb Pro: the **water tank** load, the live loads, wind and the other loads.

The piece names are the same as in the quantity takeoff (P1, V1, VB1, L1, B1, BR1), so the same beam can be found in both programs.

### Exporting IFC for the calculation

For another calculation program, use IFC:

1. **File ▸ Export ▸ The model in IFC (IFC4 / IFC2x3)…**
2. In **Elements**, choose **Only the structure and the loads (for the calculation)**. The same as To VigaWeb Pro takes goes; doors and windows stay only as the opening in the wall.
3. **Save**.

In any option, each element goes with its **LoadBearing** by the Structural Function. The ground slab goes as a base slab (*BASESLAB*) and the cornice as a covering (*IfcCovering*). The piece name is the same as in the quantity takeoff, and the slab system is in its type (for example, "Treliçada H12 (EPS)"). All of it goes in a property set of its own, **ARKITETUS_Calculo** (the function, the weight, the block and plaster, the slab system).

**Which one to use:** **To VigaWeb Pro** for VigaWeb Pro; **IFC** for any other program.

## About the program

Who makes ARKITETUS, the version and the contact.

### About ARKITETUS

Architectural design: plan, sections, elevations, 3D, quantities and the sheets for the city hall.

| Information | ARKITETUS |
|---|---|
| **Version** | 1.3 |
| **Created on** | September 11, 2026 |
| **Created by** | Anisio Goulart, Civil Engineer |
| **E-mail** | contato@arkitetus.com.br |
| **Website** | https://www.arkitetus.com.br |

**♥ Support ARKITETUS:** ARKITETUS is free. If it helps your work, a donation keeps the development going: https://www.arkitetus.com.br/doar

The same information is in the program, under **Help ▸ About ARKITETUS**.
