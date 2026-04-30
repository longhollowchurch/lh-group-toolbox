# Rock RMS Group Toolbox Customizations

## Overview

This repository contains customizations to the Long Hollow Church Rock RMS external Group Toolbox (page 680). These changes were made to improve the group leader experience by surfacing inactive member visibility, enabling leader notes, and creating a dedicated group member detail page on the external site.

---

## Changes

### 1. Group Detail Lava Template (`GroupDetail_Updated.lava`)

**File:** `GroupDetail_Updated.lava`  
**Block:** Group Detail Lava (Block ID: 1136)  
**Page:** Group Toolbox (Page ID: 680)

#### What Changed

**Inactive Members Well**
- Inactive group members now display in a styled `well` box on the group roster, matching the existing Pending Members well
- Visible to leaders and managers only (`AllowedActions.Edit` or `AllowedActions.ManageMembers`)
- Includes contact info, edit (pencil), and delete (X) controls — same as Active and Pending members
- The old `-999` trick that permanently hid inactive members has been removed

**Member Display Order**
- Roster now displays in this order:
  1. Active Members (well)
  2. Pending Members (well)
  3. Inactive Members (well)

**Pencil Icon — Links to Group Member Detail Page**
- Previously the pencil icon on member cards fired an inline postback edit form
- Now links to the dedicated Group Member Detail page (Page ID: 3229) with `?GroupMemberId={{ member.Id }}`
- Applies uniformly across all three sections (Active, Pending, Inactive)

---

### 2. Group Member Detail Page (Page ID: 3229)

**Page:** Group Member Detail  
**Parent Page:** Group Toolbox (Page ID: 680)  
**URL:** `/page/3229?GroupMemberId={Id}`

#### Purpose
A dedicated external-facing page for leaders to view and edit a specific group member's details and leave notes. Replaces the inline postback edit form that previously existed on page 680.

#### Blocks on This Page

| Block | Type | Purpose |
|---|---|---|
| Group Member Detail | `~/Blocks/Groups/GroupMemberDetail.ascx` | Edit Person, Member Status, Communication Preference, and quick Note field |
| Leader Comments | `~/Blocks/Core/Notes.ascx` (Notes Legacy) | Threaded, timestamped, author-tracked notes scoped to the Group Member entity |

#### Page Context
- **Entity Type:** `Group Member`
- **Parameter Name:** `GroupMemberId`

#### Notes Block Configuration
- **Heading:** `Leader Comments`
- **Entity Type:** `Group Member`
- **Note Types:** None selected (shows all)
- **Add Always Visible:** Yes
- **Display Order:** Descending
- **Show Private Checkbox:** Yes
- **Show Alert Checkbox:** Yes

#### Data Sharing
Notes entered on the external toolbox (page 3229) are stored in Rock's core Notes system and are immediately visible on the internal Rock admin site under the same group member record, and vice versa.

---

## Scope

These changes apply to the following Group Types that have access to the external Group Toolbox:

| Group Type ID | Group Type Name |
|---|---|
| 23 | Serving Team |
| 25 | Life Group |
| 65 | D-Group |
| 69 | Care and Support |
| 129 | Student Life Groups (Group Membership Not Required) |
| 142 | Onramp Class |

---

## What Was Not Changed

| Feature | Status | Notes |
|---|---|---|
| Inactive members on attendance entry screen | Not implemented | Core Obsidian block (`Rock.Blocks.Group.GroupAttendanceDetail`) filters inactive members at the C# level — not modifiable without a custom block rewrite. Workaround: leaders edit member status to Active/Pending from the roster before taking attendance. |
| Notification badge for inactive members | Not implemented | Requires further investigation into badge count source |
| Auto-reactivate on attendance | Not implemented | Superseded by the roster edit workaround |

---

## Testing

A test group was created for validating these changes:

- **Group ID:** `1113659`
- **Group Toolbox URL:** `my.longhollow.com/page/680?GroupId=1113659`
- **Contains:** Active, Pending, and Inactive members; Leader role; Takes Attendance enabled

A fake leader person record (`Ztest Leader`) was also created for impersonation testing of the external leader experience.

---

## Rock Version

These customizations were developed and tested on **Rock RMS v17.5.1.0**.

---

## Files in This Repository

| File | Description |
|---|---|
| `GroupDetail_Updated.lava` | Full updated Lava template for the Group Detail Lava block (Block ID 1136, Page 680) |
| `README.md` | This file |

---

## Notes for Future Developers

- The `GroupDetail_Updated.lava` file is pasted directly into the **Lava Template** field of the Group Detail Lava block settings on page 680 — it is not a file on the Rock server filesystem
- Rock updates do not affect this Lava template since it lives in the database, not on disk
- Page 3229 and its blocks were created through the Rock admin UI and are part of the Rock database — they will persist through Rock updates
- The Notes (Legacy) block (`~/Blocks/Core/Notes.ascx`) is a WebForms block. Monitor Rock release notes for any deprecation of legacy blocks in future versions
