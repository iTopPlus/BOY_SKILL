# Menu Manager (เลือกรูปแบบเมนู)

## What it does
Picks the navigation-menu **style/template** for the site — a top (horizontal) menu and a side (vertical) menu — choosing the rendering engine (Bootstrap or Kendo), filtering candidate templates by color, and saving the chosen template IDs onto the site config. It does not edit which pages/links appear in the menu; the item list is driven by the site's pages elsewhere.

## How to get there
- **Sidebar:** Left manage sidebar > Menu Manager (เลือกรูปแบบเมนู) — the `#!/Menu` link in `_SlideBarHomeNew.cshtml`, sitting between Banner Manager (`#!/Banner`) and Page Setting (`#!/WebConfig`).
- **Route:** `https://demo110.itopplus.com/?manage=true#!/Menu`

## Fields on the screen
The screen is a chooser, not a form. It has two read-only "current selection" previews at the top, then a toggle that reveals a paginated gallery of template previews you select from.

| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Current Side Menu (เมนูด้านข้างที่ใช้ปัจจุบัน) | Read-only preview (iframe) | Shows the vertical menu template currently saved as `config.MenuVerticalStyleID`. | Rendered in an `<iframe>` via `/Menu/RenderPartialMenu`; not editable here, only reflects the saved choice. |
| Current Top Menu (เมนูด้านบนที่ใช้ปัจจุบัน) | Read-only preview (iframe) | Shows the horizontal/navbar template currently saved as `config.MenuStyleID`. | Same iframe-preview mechanism. |
| Select a new menu style / Cancel (เลือกรูปแบบเมนูใหม่ / ยกเลิก) | Toggle button (`toggleMenu()`) | Shows/hides the template-picker gallery. Label flips to "Cancel" (ยกเลิก, red) while open, back to "Select a new menu style" (เลือกรูปแบบเมนูใหม่, blue) when closed. | Button text + color are AngularJS state (`pickmenuText.Name` / `.Color`), hardcoded Thai strings in the controller; not driven by the language-file objects. |
| Color palette (no label) | Color picker (Kendo color palette) | `changeColorMenu(color)` filters the gallery to menu templates matching the picked color; resets to page 1. Fixed swatches: `#cccac3, #ffcc00, #aeff00, #ff3f3f, #ba00c1, #005e99, #43aeff`. | Looks up the color ID via `Theme/getColorFromCode`, then filters `MenuData`. If no template matches the color, it falls back to showing all (`MenuAll`). Also forces `menuType = 'bootstrap'`. |
| Previous / Next (ก่อนหน้า / หน้าถัดไป) + page counter | Pager buttons | Paginate the template gallery (`MenupageSize = 4` per page). Counter shows `{current}/{maxPage}`. | Two identical pager rows (above and below the gallery). |
| Select Side Menu (เลือกเมนูด้านข้างนี้) | Action button per template | `saveMenuVertical(menuvertical._id)` — sets `config.MenuVerticalStyleID` and saves. | Browser `confirm()` first ("Do you want to change the menu style?" / "ต้องการเปลี่ยน รูปแบบเมนู หรือไม่ ?"). On success sets `$rootScope.RefreshCmpLoad = true` and closes the picker. |
| Select Main Menu (เลือกเมนูหลักนี้) | Action button per template | `saveMenuNavbar(menu.id)` — sets `config.MenuStyleID` (the top/navbar menu) and saves. | Same confirm dialog and post-save behavior as Select Side Menu. |

### Menu engine note (horizontal vs vertical, Bootstrap vs Kendo)
- Each gallery template carries a `MenuType` of `bootstrap` or `kendo`; `menuType` (default `'bootstrap'`) filters which previews render. `changemenuType(e)` maps `1 → bootstrap`, `2 → kendo` (no visible UI control wired on this screen for that toggle in `6Menu.cshtml` — only the color picker forces bootstrap).
- "Top/Main menu" = horizontal navbar (`MenuStyleID`, rendered by `MenuBootstrap.cshtml` / `MenuKendo.cshtml`). "Side menu" = vertical (`MenuVerticalStyleID`, rendered by `MenuBootstrapVertical.cshtml` / `MenuKendoVertical.cshtml`).
- The five scoped `.cshtml` files (`MenuBootstrap`, `MenuBootstrapVertical`, `MenuKendo`, `MenuKendoVertical`) are **static preview markup** with placeholder links ("Link", "Products", "My Teammates"); they illustrate the style only. `MenuHeaderJSCSS.cshtml` injects the shared server CSS/JS the previews need. The live menu's actual items come from the site's pages, not from these previews.

## Common tasks
### Change the top (horizontal) menu style
1. Open `?manage=true#!/Menu`.
2. Click **Select a new menu style** (เลือกรูปแบบเมนูใหม่) to open the gallery.
3. (Optional) Click a color swatch to filter templates by color; use Previous/Next to browse.
4. Under a template's main/top preview, click **Select Main Menu** (เลือกเมนูหลักนี้).
5. Confirm the dialog. The new style saves and the picker closes; the "Current Top Menu" preview updates.

### Change the side (vertical) menu style
1. Open the picker as above.
2. Under a template's side preview, click **Select Side Menu** (เลือกเมนูด้านข้างนี้).
3. Confirm the dialog to save.

### Match the menu to a color
1. Open the picker and click a color swatch in the palette.
2. The gallery filters to templates of that color (falls back to all if none match); pick Main or Side as above.

## Menu with Image 12 — ลิงก์เมนูระดับ 3 (DEV-1790)

Menu template **Menu with Image 12** (`Menu_with_image12.cshtml`) รองรับการตั้ง URL ให้ menu item ระดับ 3 (sub-item ชั้นในสุด) ตั้งแต่ DEV-1790

### พฤติกรรม
| เงื่อนไข | ผลลัพธ์ |
|---|---|
| **`URLTarget` ว่างเปล่า** (`string.IsNullOrEmpty`) | item ทำงานแบบ slide — `ng-click="slideToContentTopic(...)"` เหมือนเดิม |
| **`URLTarget` มีค่า** | item กลายเป็น `<a href="...">` ลิงก์ตาม URL ที่กรอก รองรับ `bNewWindows` (open in new tab) ด้วย |

### วิธีตั้งค่า
1. เข้า layout editor ของหน้าที่วาง Menu with Image 12.
2. คลิก gear → ตั้งค่า เมนูระดับ 3 ที่ต้องการ → ใส่ **URL Target** ในช่อง Link / URLTarget.
3. ติ๊ก **New Window** ถ้าต้องการเปิดแท็บใหม่.
4. Save และ Apply.

> **Gotcha:** พฤติกรรมนี้เฉพาะ **Menu with Image 12** เท่านั้น (`Views/Component/Menu/MegaMenu/Menu_with_image12.cshtml`). Menu template อื่นอาจมีการจัดการ `URLTarget` ที่แตกต่างกัน

## Wired in (for developers)
- **View(s):** `Boy_Growth_a_Man/Boy_Growth_a_Man/Views/Theme/6Menu.cshtml` (the screen); preview partials `Views/Theme/MenuBootstrap.cshtml`, `MenuBootstrapVertical.cshtml`, `MenuKendo.cshtml`, `MenuKendoVertical.cshtml`, and shared head `Views/Theme/MenuHeaderJSCSS.cshtml`. Sidebar entry: `Views/LayoutManager/_SlideBarHomeNew.cshtml` (`#!/Menu`).
- **Route registration:** `ScriptRequire/MainSystem/Routing/Server.js` — `.when('/Menu/?:themeID?', …)` loads `6Menu.cshtml` via `FilesRender/RenderPartial` under controller **`BannerController`** (the Menu route reuses the Banner controller, not `ThemeController`).
- **Controller / script:** `ScriptRequire/System/BannerConfig/Banner/Controller.js` — holds `toggleMenu`, `changeColorMenu`, `changemenuType`, `saveMenuNavbar`, `saveMenuVertical`, and the `MenuData`/`MenuDataVertical`/`MenuAll` loading (via `ThemeService.getAllmenu()` / `getAllmenuVertical()`). Sidebar labels come from `ScriptRequire/domains/language/menu-by-language/menuSlideBarNameByLanguage.js` (`chooseMenuTemplate` = "Menu Manager" / "เลือกรูปแบบเมนู").
- **Save endpoint:** `ScriptRequire/System/BannerConfig/Banner/Service.js` → `saveMenuNavbar` and `saveMenuVertical` both `POST localconfig/saveConfigAsync` with `{ json: config }` (the whole config object, with the updated `MenuStyleID` / `MenuVerticalStyleID`). Color lookup uses `GET Theme/getColorFromCode?ColorCode=…`. Previews fetch `/Menu/RenderPartialMenu?id=<view>&StyleID=<id>` and CSS from `/MenuRender/getCssMenu` / `/MenuRender/getCssMenuVertical` (C# controllers `MenuController` / `MenuRenderController`).

## Gotchas / multi-tenant notes
- The screen mutates `$scope.config` (`MenuStyleID`, `MenuVerticalStyleID`) and persists the full config through the standard `localconfig/saveConfigAsync` pipeline — same path as WebConfig. Both `MenuStyleID` and `MenuVerticalStyleID` are also set automatically when picking a Theme (`ThemeController.PickTheme` copies `DefaultMenu`/`DefaultSideMenu` from the theme), so changing the theme will reset menu styles.
- Confirmation dialogs are plain browser `confirm()` and the toggle button text are hardcoded Thai strings in `Controller.js` (e.g. `'ยกเลิก'`, `'เลือกรูปแบบเมนูใหม่'`), bypassing the TH/EN language-file mechanism — the EN variant only appears via the `isEng` ternary on the confirm message, not on the toggle button. This is a localization gap, not a per-domain feature.
- No hardcoded-domain whitelist was found in this feature's code; the chooser works the same for every tenant via its `config` document.
- Color palette swatches are a fixed in-code list (no per-domain config), shared with the Theme color chooser.

## Uncertainties
- `6Menu.cshtml` does not expose a visible Bootstrap-vs-Kendo toggle; `changemenuType()` exists in the controller but no `ng-click` for it appears in this view, and the color picker hard-sets `menuType = 'bootstrap'`. Whether Kendo templates are reachable from this screen in practice is unclear from the markup alone.
- "How menu items map to pages" is not configured on this screen — only the template/style is chosen here. The actual link-to-page wiring lives elsewhere (page management / the live menu component), which is out of scope for these files.

---

## Feature: Menu with Image 39 (`feature/menu-navbar-with-image-39`)

เพิ่ม Mega Menu template ใหม่ **"Menu with image 39"** (type 40) — mega menu ที่มี image slot ใน column ต่อ menu item รองรับการวาง image ประกอบแต่ละ column ของ mega menu

### วิธีเข้าถึง

- **Route (เลือก template):** `https://demo110.itopplus.com/?manage=true#!/Menu` → คลิก **Select a new menu style** → เลือก template "Menu with image 39"
- **Route (เปิดใช้งาน):** `https://demo110.itopplus.com/?manage=true#!/WebConfig` → General tab → **"Enable other format menus"** → เลือก type 40 "Menu with image 39"

### พฤติกรรม / Fields

| ลักษณะ | รายละเอียด |
|---|---|
| Template type | Type 40 "Menu with image 39" |
| Image slot | แต่ละ column ของ mega menu มี image slot สำหรับวางรูปประกอบ menu item |
| ตั้งค่า image | เข้า Page Manager → gear ของหน้าที่ต้องการ → รูปภาพ menu |

### Gotchas

- Template นี้เป็น template ใหม่ — ต้อง Apply หลัง save เพื่อให้ live site อัพเดต
- image slot ตั้งค่าผ่าน Page Manager (gear icon) ไม่ใช่ใน Menu Manager โดยตรง

---

## Feature: Per-Page Mega Menu Toggle (`feature/menu-navbar-default-megamenu`)

เพิ่ม toggle เปิด Mega Menu mode แบบ **per-page** สำหรับ default navbar — แต่ละหน้าสามารถเปิด/ปิด mega menu layout ของ header ได้อิสระ

### วิธีเข้าถึง

- **Route:** `https://demo110.itopplus.com/?manage=true#!/PageManager` → เลือกหน้าที่ต้องการ → tab **Additional Settings**
- หรือ Page Properties modal (gear icon บน page row) → tab **Additional Settings**

### พฤติกรรม / Fields

| Field (EN / TH) | Type | Effect |
|---|---|---|
| Enable Mega Menu (เปิด Mega Menu สำหรับหน้านี้) | Checkbox | `ng-model: SelectPage.bMegaMenu` — เปิด = navbar ใน header ของหน้านั้นแสดงแบบ mega menu layout (connected boxes) |

- เมื่อเปิด: navbar ของหน้านั้นจะ render ในโหมด mega menu layout
- หน้าอื่นที่ไม่ได้เปิด toggle ยังคงใช้ navbar แบบปกติ

### Gotchas

- เป็น per-page setting — ต้องเปิดทีละหน้าที่ต้องการ; ไม่มี global toggle
- ต้อง Save และ Apply หลังเปลี่ยนค่า


---

# Batch 8 — ฟีเจอร์ที่ merge เข้า develop 22 ต.ค. – 17 ธ.ค. 2026

## Feature: เลื่อนดูรายการยาวใน Mega Menu template 7 (`feature/menu-template7-long-list-scroll`)

**What it does:** รายการด้านซ้ายของ mega menu template 7 เลื่อน (scroll) ได้เมื่อยาวเกินจอ ไม่มีอะไรต้องตั้งค่า

## Feature: ปุ่ม Logout ท้ายเมนู

เมื่อเปิด "ซ่อนเมนูจัดการข้อมูลสมาชิก (Manage Profile) และแสดงปุ่มออกจากระบบ (Logout) แทน" ปุ่ม Logout จะถูกเพิ่มท้ายเมนูของทุก menu template — ดู `reference/web-config.md`
