# Website Settings / WebConfig (ตั้งค่าเว็บไซต์)

## What it does
The Website Settings panel is the single tabbed page where a tenant configures site-wide display options, favicon/logo, supported languages, CSS injection, and PDPA/cookie-consent. It is a five-tab panel (#general, #seo, #meta, #css, #pdpa); this reference covers the **General**, **CSS**, and **PDPA** tabs. SEO and META tabs are documented in `seo.md`.

## How to get there
- **Sidebar:** Settings (ตั้งค่าทั่วไป) — left slidebar gear icon `{{menuSlideBarName.settings}}` linking `#!/WebConfig`. The advanced-settings sub-group of the same slidebar links the deeper tabs directly: SEO Settings (ตั้งค่า SEO) → `#!/WebConfig/seo`, META Tag Settings (ตั้งค่า META Tag) → `#!/WebConfig/meta`, CSS Settings (ตั้งค่า CSS) → `#!/WebConfig/css`. The center settings card (`settingGeneral.cshtml`) also links `#!/WebConfig`.
- **Route:** `https://demo110.itopplus.com/?manage=true#!/WebConfig` (the General tab). Per-tab deep links append the tab slug: `…#!/WebConfig/general`, `…#!/WebConfig/css`, `…#!/WebConfig/pdpa` (also `/seo`, `/meta`). The route is `'/WebConfig/:tab?'` and renders `Views/Theme/5Options.cshtml` with controller `BannerConfigController`. There is no separate PDPA/CSS modal — they are tabs within the same page. (The PDPA rich-text editor and the Promotion preview do open Kendo/`$modal` popups inside the page.)

## Fields on the screen

### General tab (#general — ตั้งค่าทั่วไป / "General Settings")

#### Step 1.1 — General Display (การแสดงผลทั่วไป), left column
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Disable language flag display (ปิดการแสดงผล ธงภาษา) | toggle | Hides the language flag switcher | `config.bFlag` |
| Display language flag as text (เปลี่ยนการแสดงผลธงภาษาเป็นตัวอักษร) | toggle | Renders language switch as text not flag image | `config.bDisableLanguageFlag` |
| Enable session-based language switching instead of cookie (เปิดใช้งานระบบเปลี่ยนภาษาแบบ Session แทน Cookie) | toggle | Language choice stored in session, not cookie | `config.bCookieSessionLanguage` |
| Enable within-page links for content / Slide to Content (เปิดใช้งานลิงก์ภายในหน้าเดียวกันสำหรับเนื้อหา) | toggle | Smooth in-page anchor scrolling | `config.bSlideToContent` |
| Always Ask Captcha (เปิดใช้งาน Captcha ทุกครั้ง) | toggle | Forces captcha on every submission | `config.bAlwaysAskCaptcha` |
| Enable View Counter for Content Manager (เปิดใช้งานตัวนับจำนวนผู้อ่านเนื้อหา) | toggle | Read counter on content listing pages; has help text warning of slower loads on cache miss | **NESTED** under `config.ContentmanagerSettings.bViewCounterContentmanager` (parent object is init-guarded in the controller) |
| Disable printer (ปิดการแสดงผล Printer) | toggle | Hides the print button | `config.bPrinter` |
| Use modern print engine for receipts/labels (ใช้ระบบพิมพ์แบบใหม่ สำหรับใบเสร็จ/ป้ายจ่าหน้า) | toggle | Switches Shopcart receipt/label print engine | `config.bModernPrintingShopcart` |
| Disable scrollbar (ปิดการแสดงผล Scrollbar) | toggle | Hides custom scrollbar | `config.bScrollber` |
| Enable back to top button (เปิดการแสดงผลปุ่ม Back to Top) | toggle + sub-panel | Reveals position radios (left/center/right bottom) + optional own-image upload (`./localconfig/UploadBackToTop/`) | `config.BackToTopNew[0].bBackToTop`, `.backToTopPosition`, `.bBacktoTopImage`, `.BackToTopImage` (array; controller seeds `BackToTopNew[0]`) |
| Enable pop-up banner (การแสดงรูปภาพ เมื่อเปิดเว็บไซต์ / Popup) | toggle + sub-panel | Reveals Flash upload, close-timer, mobile-display toggles, width/height/timer numbers, image upload (`./localconfig/UploadPomotion/`), link/unlink | `config.Pomotion[0].bPopup` etc.; preview opens `CommonPomotion.cshtml` modal |
| Fixed top menu bar / Desktop only (Fixed เมนูด้านบน) | toggle + sub-panel | Pins PC menu; sub-toggle full-screen; optional fixed-menu logo upload (`./FilesRender/UploadFileServer/`) + link | `config.bPcMenuonTop`, `config.bPcMenuonTopFullScreen` (disabled unless bPcMenuonTop), `config.fixedMenuLogo[0].flagShowLogo/.logoImage/.linkLogo` |
| Disable Default Language setting when changing language flag (ปิดตั้งค่า DefaultLangauge เมื่อเปลี่ยนธงภาษา) | toggle | Keeps default language fixed on flag change | `config.setDefaultLangauge`; the row is `display:none` by default (`#itp-set-language`) |
| Enable other format menus (เปิดใช้งานเมนูรูปแบบอื่น) | toggle + dropdown | Reveals a Mega/template menu picker (~38 templates: Sidenav overlay, "Menu with image 1-38", etc.) | `config.bEnableMenuTemplates`, `config.menuTemplateType` (option values are not 1:1 with label numbers — e.g. value 20 = "Type 19 (GEMO HOUSE)") |
| Enable Watermark (เปิดการใช้งาน Watermark) | toggle + sub-panel | Reveals Disable-Resize toggle, frequency radios (one / left-bottom / right-bottom / center-bottom / many), image upload | `config.WatermarkManagement[0].bWatermarkRender/.bDisableResize/.WatermarkFrequency/.WatermarkImage`. Wrapper has class `bHideWatermarkItopplus` |

#### Step 1.1 — right column
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Disable responsive (ปิดการใช้งาน Responsive) | toggle | Turns off responsive layout; shows red warning that per-device settings become unavailable | `config.bResponsive` |
| Disable right click (ปิดคลิกขวาหน้าจอ) | toggle | Blocks context menu on public site | `config.bDisableRightClick` |
| Enable Short URL (เปิดใช้งาน Short URL) | toggle | Enables short URLs | `config.bShortURL` |
| Enable Custom URL (เปิดการแสดงผล URL แบบกำหนดเอง) | toggle | Per-page custom URLs | `config.bCustomPageURL`; wrapper class `bItpCustomURL` |
| Disable Facebook comment tab (ปิดการแสดงผลแถบแสดงความคิดเห็น Facebook) | toggle | Hides FB comments site-wide | `config.bFacebookCommentAll` |
| Enable comment section (เปิดการแสดงผลแถบแสดงความคิดเห็น Comment) | toggle | Enables built-in comments; disabled unless bFacebookCommentAll is on | `config.bGuestBookCommentAll` (ng-disabled on `!config.bFacebookCommentAll`) |
| Enable comment bar for members only (เปิดการแสดงผลแถบแสดงความคิดเห็น Comment สำหรับสมาชิกเท่านั้น) | toggle | Restricts comments to members; disabled unless bFacebookCommentAll | `config.bGuestBookMember` |
| Enable advertising image / YouTube (แสดงรูปโฆษณาหรือวิดีโอ YouTube) | toggle + sub-panel | Reveals image-vs-youtube choice, corner-position radios, size dropdown (small/medium/large), embed textarea or image upload (`./localconfig/UploadAdvertising/`), link/unlink | `config.Advertising[0].bAdvertising/.AdvertisingType/.Position/.Width/.Advertising/.Link` |
| Disable WEBP images (ปิดการทำงานระบบ WEBP format) | toggle | Turns off WebP serving; when OFF, exposes a "WebP replacement all content" button (calls `ConfigService.replacePNGtoWEBP`) | `config.disableWebp` |
| Disable auto-resized for gallery (ปิดระบบ Image Auto Resize เฉพาะ Image Gallery) | toggle | Disables gallery auto-resize | `config.bDisableImageResize` |
| Enable E-SIM module / BillionConnect (เปิดใช้งานระบบ E-SIM) | toggle | Enables E-SIM module for the domain | `config.bEsim` |
| Enable login with Social Media (เปิดใช้งานระบบ Login ผ่านสื่อ Social) | toggle + sub-panel | HTTPS-only (`ng-if="isHttps"`); reveals Facebook App ID / Google Client ID / Line Channel ID + Secret + "Get redirect URL" buttons | `config.bSocialLogin`, `config.sociallogin.{bShowFacebookLogin,facebookAppID,bShowGoogleLogin,googleClientID,bShowLineLogin,lineChannelID,lineChannelSecret}`; save zeroes out empty-credential providers |
| Enable login via Email / OTP (เปิดใช้งานระบบ Login ผ่าน Email - ยืนยันด้วยรหัส OTP) | toggle | Email OTP two-factor login | `config.bTwoFactorLogin`; this UI checkbox was added by `feature/webconfig-twofactor-login-toggle` — the pipeline (LoginController, Config model) existed earlier but had no admin toggle and required a direct MongoDB edit to enable. |
| Enable membership registration with pop-up (เปลี่ยนรูปแบบการแจ้งเตือนการสมัครสมาชิกเป็นรูปแบบ popup) | toggle | Member-register alert as popup | `config.alertSetting` |
| Enable custom form with pop-up (เปลี่ยนรูปแบบการแจ้งเตือนการบันทึก Custom Form รูปแบบ popup) | toggle | Custom-form submit alert as popup | `config.customformAlertPopup` |
| Enable preview custom form (เปิดการแสดงผลตัวอย่าง Custom Form) | toggle | Enables custom form preview | `config.bPreviewCustomForm` |

> Hidden/legacy controls in the General markup (not normally visible): Festival Banner (`config.FestivalBanner[0]`, in `.ng-hide`), Payment-page URL + redirect-after-login + "Disable login redirector" (`config.paymentPagePublicURL`, `config.bRedirectLoggedIn`, `config.bRedirectCancelLogin` — all `display:none`).

#### Step 1.2 — Mobile Display (แสดงผลบนมือถือ)
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Disable search button on mobile (ปิดการแสดงผล ปุ่ม search บนมือถือ) | toggle | Hides mobile search button | `config.bSearchMobile` |
| Show search box on menu (แสดงช่องค้นหาบนเมนู) | toggle | Shows input search in mobile menu | `config.bSearchMobileNewMode` |
| Disable display of side data — Mobile/Tablet only (ปิดการแสดงผล ข้อมูลด้านข้าง) | toggle | Hides side data on mobile/tablet | `config.bPosition` |
| Fixed top menu — Mobile/Tablet (Fixed เมนูด้านบน) | toggle | Pins mobile menu | `config.bMenuonTop` |
| Hide menu when scrolling down / show on scroll up (ซ่อนเมนูเมื่อ Scroll ลง…) | toggle | Auto-hide menu on scroll; shown only when bMenuonTop | `config.bMenuScrollUpTop` |
| Hide menu when refreshing the page (ซ่อนเมนูเมื่อ Refresh หน้า) | toggle | Hides menu on refresh; shown only when bMenuScrollUpTop | `config.bHideMenuScrollUpInit` |
| Enable display of side menu / Sidebar (เปิดการแสดงผลเมนูด้านข้าง) | toggle | Enables mobile sidebar | `config.bMobileSidebar` |
| Enable display of data in side menu (เปิดการแสดงผลข้อมูลในเมนูด้านข้าง) | toggle | Shows data in sidebar; disabled unless bMobileSidebar | `config.bMobileSidebarPosIndex1` |
| Disable display of sub-menu automatically (ปิดการแสดงผลเมนูย่อยแบบ Auto) | toggle | Collapses auto sub-menu; disabled unless bMobileSidebar | `config.bSubMenuToggle` |
| Increase image size (เพิ่มขนาดรูปภาพ…) | toggle | Larger images on mobile | `config.bExtendsMobile` |
| Enable effects in image system (เปิดใช้งาน เอฟเฟคในระบบรูปภาพ) | toggle | Image effects on mobile | `config.imgEffectMobile` |

#### Step 2 — Under Construction (ตั้งค่าปิดเว็บไซต์ชั่วคราว)
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Under Construction Website (ปิดเว็บไซต์ชั่วคราว) | toggle | Puts the public site into maintenance mode | `config.bUnderConstruction` |

#### Step 3 — Language / General website setting (กำหนดตั้งค่าทั่วไปของเว็บไซต์)
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Available languages (ระบบการรองรับภาษา) | checkbox list | Per-language enable checkboxes with flag images; `ng-change="switchLanguage(lang)"` | Builds `config.LangEnable` on save; toggling adds/removes from `languageUse` |
| Default Language (ภาษาเริ่มต้น) | dropdown | Sets the site default language | `langDefault`; save requires it (warns "Please select a default language"). See MEMORY: lost default language has 3 cache layers |
| Disable special-character URL encoding (ปิดการแปลงอักขระพิเศษใน URL) | toggle | Sends GET data without `_Sla_`/`_Amp_` transform | `config.bDisableUrlCharTransform` |
| Favicon | file upload | Uploads favicon; auto-saves on success | `#fileupload` → `FilesRender/UploadFileServer`; result rewritten to `/48/48/` path into `config.FaviconImage`, then `saveData()` |
| Logo website | file upload (**hidden / legacy**) | Standalone logo block — its wrapper has class `hidden`, so it is **not usable** in the current build | `#fileuploadLogo` → `localconfig/UploadLogo`; `config.Logo`. The real site/header logo is the **fixed-menu logo** under the *Fixed top menu bar* row above — see the "Upload the website / header logo" task below |
| Configure Email Sender Name (ตั้งค่าชื่อผู้ส่งอีเมลออกจากระบบ) | text input | Local part of system sender email (domain appended) | `config.FixedEmail`; controller splits/rejoins on `@` + tenant `Domain.Name` |
| Search configuration | partial | Renders `~/Views/Component/Search/Searchconfig.cshtml` (search pattern/score/filters) | Saved inside `config.searchConfig` via `createDefaultForSearchConfig`; see search/store references |
| Advance Component (Advance Component) | toggle | JS bundle optimization for advance components | `config.Optimization.bAdvanceOptimize` (nested) |
| Form Component (Form Component) | toggle | JS bundle optimization for form components | `config.Optimization.bFormOptimize` (nested) |
| Enable Lazyload (เปิดใช้งาน Lazyload) | toggle | Lazy-loads bundles | `config.Optimization.enableLazyLoad` (nested) |

### CSS tab (#css — ตั้งค่า CSS / "CSS Settings")
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| CSS Global | CodeMirror textarea (CSS) | Site-wide custom CSS injected on every page | `config.CustomCSS`; editor `#codecss`, value pulled from CodeMirror into scope inside `saveData()` |
| CSS by Language (CSS สำหรับภาษา) | language dropdown + CodeMirror textarea | Per-language CSS; pick language then edit | `cssByLanguage.CustomCSS` keyed by `LanguageID`; merged into `config.CustomCSSByLanguage[]` by `manageCustomCSSByLanguageArray`; `ChangeCSSLanguage` swaps editor content on language change |
| CSS SEO (CSS สำหรับ SEO) | CodeMirror textarea (CSS) | CSS applied to the bot/SEO render path | `config.CustomCSSforSEO`; editor `#codecssSEO` |

> All three CSS fields are CodeMirror editors initialized lazily when the CSS tab is first opened (`activateTab('css')`). On save, `saveData()` reads `editor_css`, `editor_css_by_language`, `editor_css_seo` `.getValue()` into the config — if the tab was never opened the editors stay `null` and existing values are preserved.

> **Troubleshooting — an image or whole component "missing" on the public page is often CSS here, not broken data.** Tenant-authored rules in **CSS Global** (or **CSS by Language** / **CSS SEO**) can hide an element (`display:none`, `visibility:hidden`, `opacity:0`, `height:0`) even when the component's markup and data are correct — and some images are supplied as a CSS `background-image` that lives here, not in the component's own image field. So when "a section/image isn't showing," check the **CSS tab** first: `…/?manage=true/#!/WebConfig/css`. Real example tenant: `https://demo110.itopplus.com/?manage=true/#!/WebConfig/css`.

### PDPA tab (#pdpa — ตั้งค่า PDPA / "PDPA Settings")
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Enable Personal Data Protection Act (เปิดใช้งาน Personal Data Protection Act) | toggle | Turns on the PDPA / cookie-consent banner on the public site | `config.PersonalDataProtectionAct.bPersonalDataProtectionAct` (nested object) |
| Disable BODY TAG functionality — Remarketing Tag, GTM 2nd script (ปิดการทำงานของ BODY TAG) | toggle | When PDPA on, blocks BODY-tag scripts until the visitor consents to cookies | `config.PersonalDataProtectionAct.bDisableCookieByDefault`; only visible when the PDPA toggle is on |
| Default Language selector (เลือก ภาษาเริ่มต้น) | dropdown | Picks which language's policy text you are editing | `langDefault`; `ng-change="changePDPAlanguage(langDefault)"` swaps the editor to that language's array entry |
| Personal Data Protection Statement | rich-text editor (Kendo) | The cookie-policy / consent message body, per language | Bound to `config.PersonalDataProtectionActArray[indexPDPA].personalPolicyMessageByLanguage`; seeded from `pdpaDefaultTemplate()` when empty. Editor block only shown when the PDPA toggle is on |

> Labels in the PDPA tab are inline Razor `isThaiLanguage ? … : …` ternaries (not `websiteSettingByLangauge` keys), so they are not in `website-setting.js`.

## Common tasks

### Inject site-wide custom CSS
1. Open `…/?manage=true#!/WebConfig/css`.
2. Type CSS into the **CSS Global** editor (no `<style>` wrapper needed).
3. For language-specific overrides, pick the language in the **CSS by Language** dropdown and edit that editor; repeat per language.
4. Click **Save** (or press Ctrl+S).

### Turn on the cookie-consent / PDPA banner
1. Open `…/?manage=true#!/WebConfig/pdpa`.
2. Check **Enable Personal Data Protection Act**.
3. (Optional) Check **Disable BODY TAG functionality** to hold remarketing/GTM 2nd-script until consent.
4. Choose the language in the top-right selector, edit the **Personal Data Protection Statement** text (a default template is pre-filled).
5. Repeat step 4 for each enabled language, then **Save**.

### Change the favicon
1. Open `…/?manage=true#!/WebConfig` (General tab), scroll to **Favicon**.
2. Click **Choose file…** and pick a `.png/.jpg/.jpeg/.gif` (favicon is resized to 48x48).
3. Upload triggers an automatic save — no need to click Save separately.

### Upload the website / header logo
The logo that renders in the site header is the **fixed-menu logo**
(`config.fixedMenuLogo[0].logoImage`, rendered by `Views/Component/Menu/MenuBootstrap/Logo_Menu.cshtml`).
The standalone "Logo website" box is `hidden` in the current build, so use this path:
1. Open `…/?manage=true#!/WebConfig` (General tab).
2. Turn **ON** **Fixed top menu bar (Fixed เมนูด้านบน)** (`config.bPcMenuonTop`) — this reveals its settings box. **(The logo uploader does not appear until this is on.)**
3. In that box, check **Upload Logo (อัพโหลดโลโก้)** (`config.fixedMenuLogo[0].flagShowLogo`).
4. Click **Choose file** and select the image — it posts to `./FilesRender/UploadFileServer/` (`#fileupload-UploadMenuLogo`) and is stored in `config.fixedMenuLogo[0].logoImage`.
5. (Optional) set a **link** for the logo (`config.fixedMenuLogo[0].linkLogo`).
6. **Save**, then run **Apply/publish**.

### Enable email OTP login
1. Open `…/?manage=true#!/WebConfig` (General tab), right column.
2. Check **Enable login via Email (OTP verification)** (`config.bTwoFactorLogin`).
3. Click **Save**.

## Wired in (for developers)
- **View(s):** `Boy_Growth_a_Man/Boy_Growth_a_Man/Views/Theme/5Options.cshtml` (whole panel; General/CSS/PDPA tabs at lines ~44, ~1118, ~1145). Sidebar entry: `Views/LayoutManager/_SlideBarHomeNew.cshtml` (link `#!/WebConfig`, advanced sub-links `#!/WebConfig/{seo,meta,css}`). Center card: `Views/MainBackend/NewUI/settingGeneral.cshtml`. Search sub-panel: `Views/Component/Search/Searchconfig.cshtml`.
- **Controller / script:** `ScriptRequire/System/BannerConfig/Controller.js` (`BannerConfigController` — `init()`, `saveData()`, `activateTab()`, CodeMirror/CSS handlers, PDPA `changePDPAlanguage`, upload handlers). Service: `ScriptRequire/System/Config/Service.js` (`getConfig`, `saveConfig`, `uploadFavIcon`, `replacePNGtoWEBP`). Route: `ScriptRequire/MainSystem/Routing/Server.js` (`.when('/WebConfig/:tab?', …)`). Labels: `ScriptRequire/domains/language/menu-by-language/website-setting.js` (`websiteSettingByLangauge`, th + en). PDPA default body: `ScriptRequire/domains/templates/pdpa-template.domain.js`.
- **Save endpoint:** `Localconfig/saveConfig` (POST). The whole `$scope.config` is JSON-stringified (`$scope.configBuf`) and sent via `ConfigService.saveConfig`. C# side: `Models/Config/Config.cs` `class ConfigMain` properties + `getQueryString()` (lines ~508-748) builds the URL-encoded body PoolNode parses by position. Uploads use separate endpoints: favicon/menu-logo/watermark/advertising image → `FilesRender/UploadFileServer`, plus `localconfig/UploadLogo`, `localconfig/UploadBackToTop`, `localconfig/UploadPomotion`, `localconfig/UploadAdvertising`.

## Gotchas / multi-tenant notes
- **`getQueryString()` is the silent-drop point for flat toggles.** A flat `config.bX` must have a matching `+ "&bX=" + bX` line in `Config.cs getQueryString()` or the value never reaches PoolNode and the save reverts on reload. See the `adding-webconfig-toggle` skill for the full 5-layer recipe.
- **Nested toggles skip `getQueryString()`.** `ContentmanagerSettings.*`, `Optimization.*`, `PersonalDataProtectionAct.*`, `sociallogin.*` serialize as one JSON blob via the parent getter (`contentmanagersetting`, `optimize`, `personalProtectionJSON`, `socialConfigJSON`); they need the parent object initialized in JS instead. The controller already guards `config.ContentmanagerSettings = {}` for legacy domains where it is null — Optimization/PersonalDataProtectionAct are likewise re-shaped in `init()`/`saveData()`.
- **CSS editors are lazy.** If a developer adds a new CodeMirror field, remember the value is only read into the config when the CSS tab has been activated; unopened editors stay `null`.
- **CSS here can hide components/images.** A "missing" section or image on the public site is frequently a Global CSS rule (`display:none`, etc.) at `#!/WebConfig/css`, not a code/data/deploy problem — check the CSS tab before assuming the component is broken. (Same root cause as the "section not showing → domain custom CSS" debugging note.)
- **PDPA has both a legacy single object and a per-language array.** Old `config.PersonalDataProtectionAct.personalPolicyMessage` (single) is migrated into `config.PersonalDataProtectionActArray[]` (per-language) on load; both are serialized (`personalProtectionJSON`, `personalProtectionArrayJSON`). The `bDisableCookieByDefault` toggle lives on the legacy single object.
- **Default-language change ripples across caches.** Changing the Default Language here touches Mongo `LangEnable`, the C# session "Config", and app-scope `renderConfig` (see MEMORY: "Language default lost = 3 cache layers").
- **Multi-tenant: clean.** Every toggle keys off `config.*` per-`DomainID`; no hardcoded-domain whitelist found in this view, its controller, or `getQueryString()`. The `bHideWatermarkItopplus` / `bItpCustomURL` CSS wrapper classes are styling hooks, not domain whitelists. Social login is gated only by `isHttps` (scheme), not by domain. Keep new features per-domain-toggleable, never domain-listed.
- **Save bar does not follow `applyReady`.** Per `ScriptRequire/CLAUDE.md`, WebConfig's `saveData` does not set `$rootScope.applyReady = false`, so the sticky savebar omits the `--with-apply` slide-up modifier. Ctrl+S is wired to the Save button via an inline script.

---

## Feature: YouTube Thumbnail ความละเอียดสูง (`feature/embed-thumbnail-maxres`)

toggle เลือก YouTube thumbnail ความละเอียดสูง (maxresdefault 1280×720) แทน default (hqdefault 480×360)

### วิธีเข้าถึง
- **Route:** `?manage=true#!/WebConfig` → General tab → section General Display
- **Field:** "แสดง YouTube Thumbnail ความละเอียดสูง (HD)" toggle

### พฤติกรรม / Fields
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| แสดง YouTube Thumbnail ความละเอียดสูง (HD) (`config.bYtMaxResThumbnail`) | toggle | เปิด = ใช้ `maxresdefault.jpg` (1280×720); ปิด = ใช้ `hqdefault.jpg` (480×360) | Default: ปิด (hqdefault) |

### Gotchas
- บางวิดีโอ YouTube อาจไม่มี maxresdefault — จะ fallback เป็น 404 ถ้า thumbnail นั้นไม่มี
- ต้อง Save + Apply หลังเปลี่ยน

---

## Feature: Monaco Editor สำหรับ CSS และ META (`feature/webconfig-monaco-code-editors`)

CSS editor และ META editor เปลี่ยนเป็น Monaco Editor (VS Code engine) — syntax highlight, collapsible panel, warn invalid CSS

### วิธีเข้าถึง
- **Route (CSS):** `?manage=true#!/WebConfig/css`
- **Route (META):** `?manage=true#!/WebConfig/meta`

### พฤติกรรม / Fields
| พฤติกรรม | รายละเอียด |
|---|---|
| Syntax highlight | CSS/META highlight เหมือน VS Code |
| Warn invalid CSS | แสดง warning เมื่อ CSS ไม่ถูกต้อง |
| Collapsible panel | ย่อ/ขยาย panel ได้ |
| Fullscreen (CSS only) | ปุ่ม fullscreen บน CSS editor |

### Gotchas
- legacy CodeMirror editor ถูกแทนที่ด้วย Monaco — ถ้าเจอ editor แบบเดิม (CodeMirror) แสดงว่า feature ยังไม่ได้ deploy
- Monaco โหลด bundle ใหม่ — อาจใช้เวลาโหลดครั้งแรกนานกว่าเล็กน้อย

---

## Feature: CSS Textarea Auto-Expand (`feature/css-editor-auto-expand`)

CSS textarea แบบ legacy (ก่อน Monaco) ขยายความสูงอัตโนมัติตามเนื้อหาที่พิมพ์

### วิธีเข้าถึง
- ไม่มี toggle — ทำงานอัตโนมัติบน legacy CSS textarea

### พฤติกรรม / Fields
| พฤติกรรม | รายละเอียด |
|---|---|
| Auto-expand | ใช้ `scrollHeight` ขยาย textarea อัตโนมัติเมื่อพิมพ์เพิ่ม |

### Gotchas
- ใช้กับ legacy textarea เท่านั้น — ถ้า Monaco ถูก deploy แล้ว feature นี้ไม่มีผล
- ป้องกัน scroll bar ใน textarea ที่รบกวน editing

---

## Feature: Default Font สำหรับ Editor ทั้งไซต์ (`feature/editor-default-font-toggle`)

admin เลือก default font ที่จะใช้ใน rich-text editor ทุกหน้าของไซต์

### วิธีเข้าถึง
- **Route:** `?manage=true#!/WebConfig` → General tab
- **Field:** "Default Font สำหรับ Editor" dropdown

### พฤติกรรม / Fields
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Default Font สำหรับ Editor (`config.sEditorDefaultFont`) | dropdown | font ที่เลือกจะเป็น default font ใน rich-text editor ทุกหน้า | ต้อง Save + Apply หลังเปลี่ยน |

### Gotchas
- กระทบ Kendo rich-text editor ทุกหน้าของไซต์ (Content Manager, Form, ฯลฯ)
- ไม่กระทบ font ที่ผู้ใช้เลือก override เองในแต่ละ block

---

## Feature: ซ่อน Notification Badge เมื่อ Count = 0 (`feature/hide-zero-notification-badges`)

ซ่อน badge notification อัตโนมัติเมื่อ count เป็น 0 และ sync unread count บน navbar แบบ realtime

### วิธีเข้าถึง
- ไม่มี admin toggle — behavior fix อัตโนมัติ

### พฤติกรรม / Fields
| พฤติกรรม | รายละเอียด |
|---|---|
| ซ่อน badge เมื่อ count = 0 | badge ไม่แสดงเมื่อไม่มี notification ใหม่ |
| Realtime sync | unread count บน navbar อัปเดตทันทีเมื่อมีข้อความใหม่หรืออ่านแล้ว |

### Gotchas
- ไม่มีสิ่งที่ต้องตั้งค่า — ทำงานอัตโนมัติ
- ถ้าเห็น badge แสดงเลข 0 อยู่ แสดงว่า feature นี้ยังไม่ได้ deploy

---

## Feature: ลบ LINE Notify Integration (`feature/remove-line-notify`)

LINE Notify integration ถูกลบออกจากระบบทั้งหมดแล้ว เนื่องจาก LINE Notify ปิดบริการ

### วิธีเข้าถึง
- ไม่มี field ให้กรอกอีกต่อไป

### พฤติกรรม / Fields
| เดิม | ใหม่ |
|---|---|
| มี field LINE Notify Token ให้กรอกใน WebConfig | ไม่มี field LINE Notify แล้ว |

### Gotchas
- ถ้าเคยตั้งค่า LINE Notify Token ไว้ → ค่านั้นไม่มีผลแล้ว ไม่มี notification ส่งผ่าน LINE Notify อีกต่อไป
- ระบบ notification อื่น (Email, LINE OA ผ่าน Messaging API) ยังทำงานได้ตามปกติ
- ผู้ที่ต้องการ LINE notification ควรติดต่อ iTopPlus เพื่อสอบถาม LINE Messaging API แทน


---

## Feature: เพิ่ม Query String Limit เป็น 8192 (`feature/webconfig-raise-query-string-limit`)

### What it does
เพิ่ม `maxQueryString="8192"` ใน IIS request filtering (`<requestLimits>`) ของ `Web.config.tpl` และปรับ attribute บน `<httpRuntime>` (diff ตัดตรงท้ายบรรทัด ไม่เห็นค่าเต็ม) เพื่อให้ URL ที่มี query string ยาวไม่ถูกปฏิเสธ

### วิธีเข้าถึง
- ไม่มีหน้า admin / ไม่มี field — เป็น server config (deploy-time)

### Fields
| Field (EN/TH) | Type | Effect | Gotchas |
|---|---|---|---|
| `maxQueryString` | IIS attribute | `8192` ใน `<requestLimits maxAllowedContentLength="2147483647" maxQueryString="8192" />` | ไม่ใช่ setting ของ tenant — ใช้กับทุก domain |

### Wired in (developers)
- `Boy_Growth_a_Man/Web.config.tpl` (`Web.config` จริงอยู่ใน .gitignore — แก้ที่ `.tpl` เท่านั้น); `Boy_Growth_a_Man/CLAUDE.md` เพิ่มหมายเหตุนี้

### Gotchas
- ต้อง deploy/regenerate `Web.config` จาก `.tpl` ถึงจะมีผล

---

# Batch 8 — ฟีเจอร์ที่ merge เข้า develop 22 ต.ค. – 17 ธ.ค. 2026

## Feature: ความถี่การแสดงป๊อปอัพ (`feature/popup-show-frequency`)

**What it does:** กำหนดว่าป๊อปอัพโปรโมชันแสดงบ่อยแค่ไหน — เดิมแสดงทุกครั้งที่โหลดหน้า (รวมถึงหน้าที่ลิงก์ของป๊อปอัพพาไป)

### วิธีเข้าถึง
- `https://demo110.itopplus.com/?manage=true#!/WebConfig` → ส่วนตั้งค่าป๊อปอัพ → **ความถี่การแสดงป๊อปอัพ (Popup frequency)**

### Fields
| Option EN / TH | Effect |
|---|---|
| Every page load (ทุกครั้งที่เปิดเว็บ) | ค่าเริ่มต้น — เหมือนเดิม |
| Once per visit (ครั้งเดียวต่อการเข้าชม) | ไม่แสดงซ้ำจนกว่าผู้ชมจะห่างจากเว็บเกิน 30 นาที |
| Once a day (วันละครั้ง) | วันละครั้ง |
| Once a week | สัปดาห์ละครั้ง |

### Gotchas
- เปลี่ยนรูปหรือลิงก์ของป๊อปอัพ = ทุกคนจะเห็นใหม่อีกครั้ง (ไม่ต้องล้างอะไรเอง)
- หน้าที่เปิดจากการคลิกลิงก์ของป๊อปอัพจะไม่แสดงป๊อปอัพซ้ำ ไม่ว่าตั้งความถี่ไว้แบบไหน
- ต้อง deploy PoolNode (`ShowFrequency`) ก่อน ไม่เช่นนั้นค่าไม่ถูกบันทึก; อย่าลืม **Apply**

---

## Feature: ซ่อนเมนู Manage Profile และแสดงปุ่ม Logout (`feature/webconfig-hide-manage-profile`, `feature/webconfig-hide-manage-profile-logout`)

**What it does:** สมาชิกแก้ข้อมูลโปรไฟล์ตัวเองไม่ได้ — dropdown สมาชิกที่ top bar ถูกแทนด้วยปุ่ม **Logout** ที่ท้ายเมนูของทุก menu template

### วิธีเข้าถึง
- `https://demo110.itopplus.com/?manage=true#!/WebConfig` → **ซ่อนเมนูจัดการข้อมูลสมาชิก (Manage Profile) และแสดงปุ่มออกจากระบบ (Logout) แทน** (Hide the member Manage Profile menu and show Logout instead)

### Gotchas
- server ล็อกการแก้โปรไฟล์ด้วย (`bProfileLocked`) — ไม่ใช่แค่ซ่อนปุ่ม; ผู้ดูแลยังแก้ข้อมูลสมาชิกจากหลังบ้านได้
- ราคาสมาชิกและข้อมูลสมาชิกยังโหลดตามปกติ

---

## Feature: Popup สมัครสมาชิกสำเร็จ — หน้าปลายทางและข้อความต่อภาษา (`feature/register-success-popup-redirect-text`)

**What it does:** เมื่อใช้แจ้งเตือนสมัครสมาชิกแบบ popup เลือกได้ว่ากด OK แล้วไปหน้าไหน และใช้ข้อความของระบบหรือข้อความเอง

### วิธีเข้าถึง
- `https://demo110.itopplus.com/?manage=true#!/WebConfig` → ติ๊กแจ้งเตือนสมัครสมาชิกแบบ popup (`alertSetting`) → ตัวเลือกด้านล่างจะแสดง

### Fields
| Field EN / TH | Type | Effect | Gotchas |
|---|---|---|---|
| After a successful registration, OK goes to (เมื่อสมัครสมาชิกสำเร็จแล้วกด OK ให้ไปที่หน้า) | dropdown | หน้าปลายทาง หรือ "อยู่หน้าเดิม (ค่าเริ่มต้น)" | ไปหน้าเป็นภาษาของผู้ชม |
| Registration success popup text (ข้อความใน popup สมัครสมาชิกสำเร็จ) | radio | ใช้ข้อความจากระบบ / กำหนดเอง | |
| หัวข้อ / ข้อความ (Title / Message) | text ต่อภาษา | ข้อความของแต่ละภาษา | ช่องว่างใช้ข้อความระบบของภาษานั้น |

### Gotchas
- มีผลทั้ง Register component และ popup สมัครจากหน้า login; ปิดโหมด popup = ทำงานแบบเดิม

---

## Feature: รูปแบบผลการค้นหา (`feature/search-result-layout-templates`)

**What it does:** เลือกการแสดงผลหน้าผลการค้นหาสำหรับทุกประเภทผลลัพธ์

### วิธีเข้าถึง
- `https://demo110.itopplus.com/?manage=true#!/WebConfig` → ส่วน **Search configuration** (ส่วนตั้งค่าการค้นหาทั่วไป ใช้กับผลลัพธ์ทุกประเภท)

### Fields
| Field EN / TH | Values |
|---|---|
| Search result layout (รูปแบบผลการค้นหา) | ค่าเริ่มต้น (การ์ด) / รายการ (ชื่อ / URL / ข้อความย่อ) / การ์ดรูปซ้าย |
| Images in search results (รูปภาพในผลการค้นหา) | แสดงรูปภาพ (ค่าเริ่มต้น) / ไม่แสดงรูปภาพ — มีผลกับแบบการ์ดรูปซ้าย |

---

## Feature: การแก้ไขและปรับปรุงประสิทธิภาพเบื้องหลัง (ไม่มีอะไรต้องตั้งค่า)

| Branch | What changed | สิ่งที่ admin อาจสังเกต |
|---|---|---|
| `feature/config-publish-clear-redis-all` | Save config ล้าง cache หลัง save สำเร็จ (เดิมล้างก่อน) และ **Publish All Content** ล้าง cache ฝั่ง Boy ด้วย | อาการ "save แล้วยังเห็นค่าเก่า" ลดลง |
| `feature/lazy-load-autoplay-videos`, `fix/lazy-video-pause-offscreen` | วิดีโอ autoplay โหลดเมื่อเลื่อนเข้าใกล้หน้าจอ (เผื่อ 200px) และหยุดเล่นเมื่อเลื่อนออกนอกจอ | หน้าที่มีวิดีโอหลายตัวโหลดเร็วขึ้น; วิดีโอที่ไม่ autoplay ไม่เปลี่ยน |
| `feature/mobile-hide-scrollreveal-effect` | บนมือถือบังคับให้ element ของ ScrollReveal แสดงเสมอ | แก้เว็บที่เห็นแค่พื้นหลังบนมือถือ; effect ไม่ทำงานบนมือถือ (เดสก์ท็อปเหมือนเดิม) |
| `feature/webconfig-menu-template-select-height` | dropdown "เปิดใช้งานรูปแบบเมนูอื่น" ไม่ตัดข้อความแล้ว | |
| `feature/iis-log4net-configure-once`, `feature/iis-remove-log4net`, `feature/iis-block-url-string-check` | ลด overhead ต่อ request ของ IIS และเอา log4net ออก | ไม่มี — error การชำระ Omise ที่ล้มเหลวไม่ถูกเขียนลงไฟล์ log แล้ว |
