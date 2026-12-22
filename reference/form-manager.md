# Form Manager (จัดการแบบฟอร์ม)

## What it does
Builds custom data-entry / contact forms (drag-and-drop fields, layouts, themes) that can be placed on a page, and manages where each submission goes: a per-form list of notification email recipients plus a printable / Excel-exportable submission history.

## How to get there
- **Sidebar:** Website Settings (ตั้งค่าเว็บไซต์, the left settings rail) > Form Manager (จัดการแบบฟอร์ม). Sidebar key is `manageforms` (EN "Form Manager" / TH "จัดการแบบฟอร์ม"), rendered in `Views/LayoutManager/_SlideBarHomeNew.cshtml` and only shown when `bFormOptimize` is false. The legacy `_MainMenu.cshtml` link is labelled "Manage Data Forms" (จัดการรูปฟอร์มกรอกข้อมูล).
- **Route (form list):** `https://demo110.itopplus.com/?manage=true#!/FormManagement`
- **Route (form builder, opened from "Create new form" / "Edit form"):** `https://demo110.itopplus.com/?manage=true#!/generateForm/<formId>`
- The list page's other panels (Config recipients, History, Rename, Conversion) are **in-page overlays** toggled by `ng-click` (e.g. `config_Form`, `viewhistory`, `editFormName`, `addConversion`) inside `ViewFormControl.cshtml`, not separate routes.

## Fields on the screen

### Form list page (`#!/FormManagement`, `ViewFormControl.cshtml`)
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Create new form (สร้างฟอร์มใหม่) | button | Opens the "Add a data-entry form" panel | — |
| Manage table form / Table Form (จัดการแบบฟอร์มตาราง) | link button | Goes to `#!/TableComponent` | Only shown when `Config.Optimization.bAdvanceOptimize` is **false** |
| Manage Comment form (จัดการฟอร์ม Comment) | link button | Goes to `#!/ManageComment` | Only shown when `bAdvanceOptimize` is false |
| Search forms (ค้นหาฟอร์มกรอกข้อมูล) | text input | Client-side filter of the form list (`ChangeForm`) | Clear button resets and reloads the list |
| Form name (ชื่อฟอร์ม) | table column | Read-only display of `Formname` | Paged 10 per page |
| History | button (per row) | Opens the submission-history overlay (`viewhistory`) | Toast "No history" if empty |
| Config | button (per row) | Opens the notification-email overlay (`config_Form`) | — |
| Rename form (เปลี่ยนชื่อฟอร์ม) | button (per row) | Opens the rename overlay (`editFormName`) | — |
| Edit form (แก้ไขฟอร์ม) | button (per row) | Navigates to the drag-and-drop builder `#!/generateForm/<id>` (`editForm`) | — |
| Conversion | button (per row) | Opens the Conversion Tracking overlay (`addConversion`) | — |
| Delete (ลบทิ้ง) | button (per row) | Confirm dialog, then deletes the form (`removeForm`) | — |

### Add form panel (`#addFrom` overlay)
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Form / Form name (แบบฟอร์ม / ชื่อฟอร์ม) | text input (required) | New form's `Formname` | Save disabled while empty; on save it auto-seeds the recipient list from the site-owner email(s), creates the form, then jumps straight into the builder (`#!/generateForm/<newId>`) |

### Rename panel (`#editFormName` overlay)
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Form / name (แบบฟอร์ม) | text input (required) | Updates `Formname` (`saveEditFormName`) | — |

### Config / recipients panel (`#configFrom` overlay — "Manage Form")
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Contact name / email (ชื่อผู้ติดต่อ) | email input (required) | Adds an email to this form's notification recipient list (`addFormConfig`) | `type="email"`, validated; "Save" disabled while empty. Each add/remove immediately persists via `SetFormConfig` |
| Contact email list (รายการ อีเมลล์ผู้ติดต่อ) | table | Lists recipient emails; each row has Delete (ลบทิ้ง) (`removeConfig`) | These are the addresses that receive each form submission |

### History panel (`#viewhistory` overlay — submissions)
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Start / End date (date pickers) | date inputs | Date range for filtering submissions | Used by Search / Print all / Export-Excel |
| Search (ค้นหา) | button | Client-side filters loaded history by date range (`filterCustomForm`) | — |
| Reset (รีเซ็ต) | button | Restores the unfiltered history (`resetHistory`) | — |
| Print all (พิมพ์ทั้งหมด) | button | Server-builds and prints all submissions in range (`printFormFilterByDate` → `printCustomFormByDateRange`) | — |
| Export-Excel | button | Downloads `.xlsx` of submissions in range (`exportFilterByDate` → `ExportCustomFormByRangeDate`) | Filename `exportCustomform<Formname>.xlsx` |
| Usage date (วันที่ใช้งาน) | table column | Submission timestamp | Server-side paged via `<pageginbackend>` |
| View / Print (เรียกดู / พิมพ์) | buttons (per row) | View one submission's saved HTML, or print it | — |
| Owner Name | text input (per row) | Optional "owner/salesman" tag saved to a submission (`saveCustomOwnerToHistory`) | Column hidden by default (`custom_forsaleman_itp` is `display:none`) — a per-tenant/custom feature; field locks once a name is saved |

### Conversion Tracking panel (`#conversionCustomFormItp` overlay)
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Enable (เปิดใช้งาน) | checkbox | Toggles `bConversionScript` for the form | — |
| Conversion tracking script (javascript) | textarea (CodeMirror) | Custom JS fired on submit (`saveConversion`) | Saving also auto-creates the `ItopplusCustomFormThankyou` master page if missing |

### Form builder (`#!/generateForm/<id>`, `generateForm.cshtml` + `GenerateFormCtrl`)
Left rail = draggable items. Each is dropped into a layout column on the canvas, then double-clicked/configured via its own popup. `formid` is the element type id.

| Element (EN / TH) | `formid` / type | Notes |
|---|---|---|
| 1 / 2 / 3 column format (รูปแบบ N คอลัมน์) | layoutid 1/2/3 | LAYOUT row — drop a layout first, then drop fields into it |
| Header | 0 | Rich-text heading (Kendo editor) |
| Paragraph | 1 | Rich-text paragraph |
| Shot Input 1 / Short Input 2 | 2 / 15 | Single-line text input |
| Long Input | 3 | Textarea |
| Dropdown | 4 | Select box |
| Multiple Choice 1 / 2 | 6 / 14 | Checkbox group |
| Single Choice 1 / 2 | 5 / 13 | Radio group |
| Confirmation text box (กรอบข้อความยืนยัน) | 12 | Confirmation input |
| Date Picker | 10 | Date input |
| Address | 11 | Address block (province/district/etc.) |
| File Upload | 7 | File upload control |

**Builder toolbar / per-element config popups:**
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| Padding | button | Opens Control spacing slider (`#heightManage`, `configheight`) | Persisted as `height` (px) on the form |
| Theme | button | Opens background-color swatch picker (`#selecttheme`, `selectthemeFunction`) | none/white/lightgray/yellow/lightblue/black |
| Submit button settings (ตั้งค่าปุ่ม Submit) | link → `#btnManage` | Pick button style (7 Bootstrap variants) + Button Text | — |
| Save | button | Serializes layout + all fields and POSTs to `FormManager/SetForm`, then returns to the list | Note: after switching layout the UI warns "save every time" before continuing |
| Cancel (back) | button | Returns to `#!/FormManagement` without saving | — |
| **Textbox popup** (`#textboxManage`): Icon after text, Data type (Text/Number/Email/Phone — ตัวหนังสือ/ตัวเลข/อีเมล/เบอร์โทรศัพท์), Placeholder text, Required (บังคับใส่ข้อมูล), Use this as the email subject (ใช้ข้อมูลนี้เป็นชื่อหัวข้ออีเมล), Font color | radios / text / checkboxes / color | Configures a Short Input | `subjectEmail` makes this field's value the notification email's subject line |
| **Textarea popup** (`#textareaManage`): Icon, Placeholder, Required, Use as email subject, Font color, Height slider | mixed | Configures a Long Input | — |
| **SelectBox popup** (`#selectboxManage`): Items (one per line — 1 บรรทัดต่อ Item), Required, Use as email subject | textarea / checkboxes | Configures a Dropdown's options | — |
| **Radio popup** (`#radioManage` / `radioManage2`): Display Width, Item Default (Yes/No), Required | slider / radios / checkbox | Configures a Single Choice group | — |
| **Checkbox popup** (`#checkboxManage` / `checkboxManage1`): Display Width, Required | slider / checkbox | Configures a Multiple Choice group | — |
| **Upload popup** (`#uploadManage`): Required | checkbox | Configures the File Upload field | Width slider is commented out / disabled |

## Common tasks

### Create a new form
1. Go to `?manage=true#!/FormManagement`.
2. Click **Create new form** (สร้างฟอร์มใหม่).
3. Enter a **Form name** and click **Save** — you land in the drag-and-drop builder.
4. Drag a **column layout** (1/2/3) onto the "Layout drop area" first.
5. Drag **Form Elements** (Short Input, Dropdown, File Upload, etc.) into the layout columns.
6. Double-click each field to set its popup options (Required, data type, placeholder, options, email-subject).
7. Optionally set **Padding**, **Theme**, and **Submit button** style/text.
8. Click **Save** (confirm the dialog). You return to the form list.

### Add / configure fields on an existing form
1. From the form list, click **Edit form** (แก้ไขฟอร์ม) on the row → builder opens at `#!/generateForm/<id>`.
2. Drag new elements in, or click an existing field to open its config popup.
3. Tick **Required** (บังคับใส่ข้อมูล) in the field's popup to make it mandatory.
4. **Save**.

### Choose where submissions are emailed
1. From the form list, click **Config** on the row.
2. Type a recipient address in **Contact name / email**, click **Save** (adds + persists immediately).
3. Remove unwanted addresses with **Delete**. These are the notification recipients for every submission of this form. New forms are pre-seeded with the site-owner email.
- To control the email **subject**, open a text/textarea/select field's popup in the builder and tick **Use this as the email subject** (ใช้ข้อมูลนี้เป็นชื่อหัวข้ออีเมล).

### View / export submissions
1. From the form list, click **History** on the row.
2. Pick a date range and click **Search**, or **View**/**Print** an individual submission.
3. Use **Export-Excel** to download all in-range submissions as `.xlsx`, or **Print all** to print them.

### Rename / delete a form
- **Rename:** click **Rename form**, edit the name, **Save**.
- **Delete:** click **Delete** and confirm.

## Wired in (for developers)
- **View(s):** `Boy_Growth_a_Man/Boy_Growth_a_Man/Views/Management/ViewFormControl.cshtml` (list + overlays); `Boy_Growth_a_Man/Boy_Growth_a_Man/Views/Component/Form/generateForm.cshtml` (drag-and-drop builder). Sidebar: `Views/LayoutManager/_SlideBarHomeNew.cshtml`; top bar: `Views/Shared/_TopMenuBar.cshtml`.
- **Controller / script (admin):** `ScriptRequire/System/Formmanager/Controller.js` (`FormmanagerCtrl`) + `ScriptRequire/System/Formmanager/Service.js` (`FormmanagerService`). Builder: `ScriptRequire/Component/Form/Backend/index.js` (`GenerateFormCtrl`, with `Main/`, `DragInput/`, `DrawOnLoad/` submodules) + `ScriptRequire/Component/Form/Service.js` (`GenerateFormService`). Form-element render-by-type logic: `ScriptRequire/Component/Form/FrontEnd/DrawFormLayoutType/Type<N>.js`. Shared helpers: `ScriptRequire/domains/customform/form.domain.js` (imported as `domains/form/form.domain` — `createElementForPrint`, `convertDate`). Route table: `ScriptRequire/MainSystem/Routing/Server.js` (`/FormManagement`, `/generateForm/?:formid?`).
- **C# controller:** `Boy_Growth_a_Man/Boy_Growth_a_Man/Controllers/FormManagerController.cs` → `formRepo` (Repository → PoolNode LocalService).
- **Save endpoints (AJAX, relative URLs):**
  - `FormManager/AddForm` — create form
  - `FormManager/SetForm` — save the built form (layout + fields), called by the builder's Save
  - `FormManager/GetAllForm`, `FormManager/GetFormByID`, `FormManager/CopyFormByID`
  - `FormManager/EditFormName`, `FormManager/DelForm`
  - `FormManager/SetFormConfig` — save recipient emails + conversion script
  - `FormManager/GetFormHistoryByID`, `FormManager/countHistoryPage`, `FormManager/addFormHistoryOwner`
  - `FormManager/ExportCustomFormByRangeDate`, `FormManager/printCustomFormByDateRange`, `FormManager/printFormOneByOne`
  - Public submission side (placed form on a page) uses the separate `ManageForm/*` endpoints: `ManageForm/formSubmit`, `ManageForm/formSubmitByLayout`, `ManageForm/getFormByCmpID`, `ManageForm/setFormByCmpID`, `ManageForm/AddFormByCompID`, `ManageForm/createPreviewByLaout`.

## Job Number — ระบบเลขที่งาน (feature/form-manager-job-number + feature/form-manager-jobnumber-continuous-mode)

แต่ละฟอร์มสามารถเปิดใช้ระบบ **Job Number** (เลขที่งาน) ที่ auto-generate และแนบไปกับทุก submission ของฟอร์มนั้น

### วิธีเปิดใช้
1. ไปที่ `?manage=true#!/FormManagement`
2. คลิกปุ่ม **Job No.** ในแถวของฟอร์มที่ต้องการ → modal **ตั้งค่า Job Number** เปิดขึ้น
3. ติ๊ก **เปิดใช้งาน Job Number** toggle
4. ตั้งค่าตามต้องการ แล้วคลิก **บันทึก**

### Fields ใน Modal Job No.
| Field (EN / TH) | Type | Effect | Gotchas |
|---|---|---|---|
| เปิดใช้งาน Job Number | toggle / checkbox | `jobNoForm.enabled` → `bEnableJobNumber` บน model | ต้องเปิดก่อนถึงจะเห็น field อื่น |
| Prefix (ไม่บังคับ เช่น ITP, FH) | text input (max 5 ตัว) | `jobNoForm.jobNumberPrefix` | ถ้าว่างเปล่า format จะเป็น `YYYYMMDD-XXX` / ถ้ามี prefix จะเป็น `PREFIX-YYYYMMDD-XXX` |
| การนับเลข / Counting mode | radio 2 ตัวเลือก | `jobNoForm.continuous` → `jobNumberContinuous` | ดูรายละเอียดด้านล่าง |

### Counting Mode (feature/form-manager-jobnumber-continuous-mode)
| ตัวเลือก | ค่า `jobNumberContinuous` | พฤติกรรม |
|---|---|---|
| รายวัน — Daily | `false` (default) | นับเลขใหม่ทุกวัน: 001, 002, … → วันถัดไปเริ่ม 001 ใหม่ |
| ต่อเนื่อง — Continuous | `true` | นับต่อไปเรื่อยๆ ข้ามวัน: 001, 002, … → วันถัดไปนับต่อจากเลขสุดท้าย |

### Job Number ปรากฏที่ไหนบ้าง
- **Badge** บน message inbox list และ detail view ของฟอร์ม
- **Header** ของอีเมล notification ที่ส่งไปหา recipient
- ใน **Form History** แต่ละ submission

### Wired in (for developers)
- **View:** `Views/Management/ViewFormControl.cshtml` — modal `#jobNoModal` พร้อม toggle, prefix input, radio counting mode
- **Controller:** `ScriptRequire/System/Formmanager/Controller.js` — `$scope.openJobNoConfig(form)` เปิด modal; `$scope.saveJobNoConfig()` บันทึก
- **Service:** `ScriptRequire/System/Formmanager/Service.js` — `saveJobNumberConfig(formID, prefix, bEnableJobNumber, jobNumberContinuous)` POST ไปที่ `FormManager/SaveJobNumberConfig`
- **C# Model:** `Models/Form/form.cs` — field `jobNumberPrefix`, `bEnableJobNumber`, `jobNumberContinuous` ใน `getQueryString()`
- **Save endpoint:** `FormManager/SaveJobNumberConfig`

---

## Gotchas / multi-tenant notes
- The route name `FormManagement` must be in the `RouteConfig.cs` controller whitelist for the page to load, and any new `FormManager`/`ManageForm` controller endpoints must be registered there too (see repo `RouteConfig` rule) — otherwise the AJAX returns the SPA shell HTML instead of JSON.
- `FormManagerController` endpoints take a single parameter named `form` of type `form` (and `formDisplay` for `ManageForm`). Per the param-name-collision rule, keep the posted JSON wrapper key (`{ form: ... }`) matching the action's parameter name.
- The sidebar entry is hidden when `bFormOptimize` is true (an optimization/"advanced" mode), and the "Table Form" / "Manage Comment" shortcuts are hidden when `Config.Optimization.bAdvanceOptimize` is true. These are config flags, not domain whitelists — no hardcoded-domain logic was found in the scoped files. Good.
- The History "Owner Name" column is intentionally `display:none` (`custom_forsaleman_itp`) — a custom/per-tenant salesman-tagging feature surfaced only by custom CSS. Don't assume it's broken because it's invisible.
- Field types are numeric (`type` 0–15). The builder's Save (`GenerateFormCtrl.save`) hand-serializes each type's inner HTML; types share ids between two "flavours" (e.g. Short Input = 2 or 15, Single Choice = 5 or 13, Multiple Choice = 6 or 14) so changing the markup template for one variant won't affect the other.
- New forms auto-seed recipients from the site-owner email (`ManageAccountService.GetsiteOwner`), so a form created with no Config edits still emails the owner.
- `ViewFormControl.cshtml` / `generateForm.cshtml` are admin views (`?manage=true`); per project rules the UTF-8 BOM requirement applies to any full rewrite.

---

## Feature: Placeholder และ Force First Value บน Selectbox Field (feature/form-dropdown-placeholder)

เพิ่มสองตัวเลือกใน modal "Selectbox Manage" ของ Form Manager: (1) **Placeholder** — ข้อความ hint ที่ไม่ใช่ค่าจริง แสดงเป็น option แรกสีเทา (non-selectable) เพื่อแนะนำให้ user เลือก และ (2) **Force First Value** — บังคับเลือก option จริงแรกอัตโนมัติเมื่อ form render (mutually exclusive กับ Placeholder)

### วิธีเข้าถึง

- Route: `https://demo110.itopplus.com/?manage=true#!/FormManager`
- Sidebar: Form Manager → เลือก form ที่มี Dropdown/Selectbox field → คลิกไอคอน gear/แก้ไขบน field นั้น → modal **"Selectbox Manage"**

### Fields ที่เพิ่มใน Selectbox Manage modal

| Field (EN / TH) | Type | ng-model | หมายเหตุ |
|---|---|---|---|
| Placeholder | text input | `$scope.selectPlaceholder` | ข้อความ hint; เมื่อกำหนด model เริ่มเป็น `""` (ว่าง) |
| Force first value (บังคับใช้ค่าแรก) | checkbox | `$scope.selectForceFirst` | เมื่อ ON → Placeholder input ถูก disable; auto-select option แรกบน public form |

### พฤติกรรม

| กรณี | Placeholder | forceFirstValue | ผลบน public form |
|---|---|---|---|
| ไม่กำหนดทั้งคู่ | ว่าง | false | dropdown เริ่มที่ option แรก (พฤติกรรมเดิม) |
| กำหนด Placeholder | มีข้อความ | false | option แรกเป็น hint สีเทา; model = `""` จนกว่าเลือก |
| Force First Value | disabled | true | auto-select option แรกทันที; Placeholder ไม่ทำงาน |

### Wired in (for developers)

- **Admin JS:** `ScriptRequire/Component/Form/Backend/ManageInputOption.js`
  - `$scope.selectPlaceholder` — bound placeholder text input
  - `$scope.selectForceFirst` — bound force-first checkbox
  - `$scope.addSelectbox(textselectbox, require, subjectEmail, selectPlaceholder, selectForceFirst)` — save option list + write `placeholder` + `forceFirstValue` ลง `$scope.selectbox[index]`

- **Draw functions** (ทุก path รับ `placeholder` + `forceFirstValue` และ emit `<option value="" disabled selected>placeholder</option>` เมื่อ placeholder กำหนด):
  - `DrawFormType4.js` (backend draw)
  - `InLayout4.js` (backend in-layout)
  - `FrontEnd/DrawFormType/DrawFormType4.js`
  - `FrontEnd/DrawFormLayoutType/Type4.js`

- **C# model** (`Models/Form/form.cs`): `selectboxConfig` class เพิ่ม `public string placeholder` + `public bool forceFirstValue`
- **PoolNode schema** (`LocalService/src/connections/DB.js`): `selectboxConfig` Mongoose sub-schema เพิ่ม `placeholder: String` + `autoSelectFirst: Boolean` / `forceFirstValue: Boolean`

### Gotchas

- **AngularJS ng-options digest wipe:** หลัง `addSelectbox` ทำงาน AngularJS re-render `ng-options` จะลบ `<option>` ที่ inject ด้วยมือทิ้ง มีการใช้ `$timeout` / post-digest re-prepend เพื่อ restore placeholder option (หลายครั้งตาม fix commit)
- **Require validation bug (แก้แล้ว):** validator เดิม short-circuit บน `v == '0'` แต่ placeholder ทำ `v = ''` ทำให้ validation ผ่านโดยไม่ควร — ลบ guard `v=='0'` ออกแล้ว
- **Modal re-open state:** `$scope.require` และ `$scope.selectForceFirst` ต้องอ่านจาก live scope/DOM ทุกครั้งที่เปิด modal — หลาย fix commit ดูแล stale state กรณีเปิด modal ครั้งที่ 2
- **formModel override:** loop เดิมบน `i == 0` set `formModel[i].text = firstOption` ทับค่า; แก้ให้ skip เมื่อ placeholder active

---

# Batch 8 — ฟีเจอร์ที่ merge เข้า develop 22 ต.ค. – 17 ธ.ค. 2026

## Feature: ลิงก์เปิดฟอร์มเป็น Popup (`feature/linkmanager-form-popup`)

**What it does:** Link manager มีประเภทลิงก์ใหม่ **ฟอร์ม (Popup) / Form (Popup)** — คลิกลิงก์แล้วฟอร์มเปิดเป็น popup โดยไม่ต้องวาง Form component ในหน้านั้น

### วิธีเข้าถึง
- ในตัวแก้ไขข้อความ (Kendo editor) → สร้างลิงก์ → แท็บ **ฟอร์ม (Popup)** → เลือกฟอร์มทางซ้าย → ตั้งค่าเพิ่มเติมทางขวา

### Fields
| Field | Type | Effect | Gotchas |
|---|---|---|---|
| Form | list | ฟอร์มที่จะเปิด | ลิงก์ถูกเขียนเป็น `#form-popup-<formID>` |
| อ่านข้อความจาก (class / CSS selector) | text | ข้อความของ element นั้น (เช่น ชื่อแท็บที่เลือก) แสดงใต้ชื่อฟอร์มและต่อท้ายหัวข้ออีเมล | ว่าง = ไม่ใช้ |
| Prefix สำหรับ popup / Prefix สำหรับอีเมล | text | ข้อความนำหน้า (แยกกัน) | ข้อความในอีเมลถูกตัดที่ 200 ตัวอักษร |

### Gotchas
- แท็บนี้แสดงเฉพาะผู้แก้ไขเว็บ และซ่อนเมื่อเว็บปิดโค้ดฟอร์มใน Optimization

---

## Feature: เติมข้อมูลสมาชิกลงฟอร์มอัตโนมัติ (`feature/form-member-data-fields`, `feature/form-member-field-multiple`)

**What it does:** ช่อง Textbox / Textarea ของฟอร์มดึงข้อมูลของสมาชิกที่ login อยู่มาเติมให้ (เฉพาะเมื่อช่องว่าง และยังแก้ได้)

### วิธีเข้าถึง
- `https://demo110.itopplus.com/?manage=true#!/FormManagement` → แก้ฟอร์ม → ตั้งค่าช่อง Textbox/Textarea → ติ๊ก **ใช้ข้อมูลจากระบบสมาชิก (Use member data)** → เลือกฟิลด์

### Fields
| Field | Type | Effect | Gotchas |
|---|---|---|---|
| ฟิลด์สมาชิก | checklist (2 คอลัมน์) | ชื่อ, อีเมล, เบอร์โทร, เลขบัตรประชาชน, Line ID, บริษัท, สาขา, เลขผู้เสียภาษี, ที่อยู่, จังหวัด, อำเภอ, ตำบล, รหัสไปรษณีย์ | เลือกหลายฟิลด์ได้ — ต่อกันด้วยช่องว่างตามลำดับที่ติ๊ก; ช่องประเภท number/email/tel เลือกได้ฟิลด์เดียว |

### Gotchas
- ผู้ชมที่ไม่ได้ login จะได้ช่องว่างตามปกติ; ฟอร์มเดิมที่ตั้งไว้ฟิลด์เดียวยังทำงานได้

---

## Feature: แนบรายการที่มา (Source item) ในอีเมลฟอร์ม (`feature/form-content-source-label`)

**What it does:** ฟอร์มบอกได้ว่าผู้ชมกดลิงก์มาจากบทความ/สินค้าใน Content Manager รายการไหน เช่น "FDW00080AO05 : แก้วกระดาษ 2 ชั้น 8 ออนซ์" — แสดงในหัวข้ออีเมล, เนื้ออีเมล และประวัติฟอร์ม

### วิธีเข้าถึง
- `https://demo110.itopplus.com/?manage=true#!/FormManagement` → ปุ่ม **แนบรายการที่มา (Source item)** ในรายการฟอร์ม

### Fields
| Field | Type | Effect |
|---|---|---|
| เปิด/ปิด | toggle | ใช้ฟีเจอร์กับฟอร์มนี้ |
| CSS selector ชื่อเต็ม | text (ไม่บังคับ) | ดึงชื่อเต็มจากเนื้อหา; ว่าง = ใช้ชื่อบทความ |

### Gotchas
- ทำงานเมื่อผู้ชมคลิกลิงก์ในหน้ารายละเอียด Content Manager ไปยังหน้าที่มีฟอร์ม (จำไว้ใน sessionStorage — URL ไม่เปลี่ยน)
- ต้อง deploy PoolNode ก่อน

---

## Feature: ปุ่มคัดลอกฟอร์ม (`feature/form-manager-copy-button`)

**What it does:** หน้ารายการฟอร์มมีปุ่มคัดลอก (ถามยืนยันก่อน) — เดิมคัดลอกได้เฉพาะจาก popup เลือกฟอร์ม

### วิธีเข้าถึง
- `https://demo110.itopplus.com/?manage=true#!/FormManagement` → ปุ่มคัดลอกในแถวฟอร์ม

---

## Fix: ตรวจรูปแบบอีเมลและเบอร์โทรก่อนส่งฟอร์ม (`fix/customform-tel-email-validation`, `fix/customform-tel-no-length-limit`)

**What changed:** ฟอร์มที่สร้างจาก Form Manager ตรวจค่าก่อนส่ง — เดิมแค่ขึ้นกรอบแดงแต่ยังส่งได้
- **เบอร์โทร:** พิมพ์/วางได้เฉพาะตัวเลข **ไม่จำกัดจำนวนหลัก**
- **อีเมล:** ต้องมี `@` และโดเมน
- รูปแบบไม่ถูกต้อง = ส่งฟอร์มไม่ได้

### Gotchas
- ฟอร์มเก่าที่เคยบันทึก maxlength / ช่วง 9–10 หลักไว้ ถูกเอาออกให้แล้ว
