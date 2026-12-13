### Table of Contents

- [About](#about)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Folder Structure](#folder-structure)
- [Adding or Changing Hairstyle](#adding-or-changing-hairstyle)
- [Credits](#credits)
- [Contributing](#contributing)
- [Support the Project](#support-the-project)

---

### About

**FiveM Hairs** is a pack of **replacement** hairstyles for GTA V / FiveM. It overwrites the **default hairstyles of the female freemode character** (`mp_f_freemode_01`), giving your female characters far better hair options within the clothing/appearance menu you already use.

---

### Features

- Women's hairstyles covering the entire hair catalog
- Works by replacement
- Drag, drop, and play

---

### Installation

1. Go to your server's resources directory:

   ```bash
   cd YOUR-FOLDER
   ```

2. Clone the repository into that directory:

   ```bash
   git clone https://github.com/Katana-Scripts/katana_hairs/
   ```

3. Add the resource to your `server.cfg`:

   ```cfg
   ensure katana_hairs
   ```

4. Restart the server.

---

### Usage

Once the server has restarted, open your clothing/appearance menu with a female freemode character (`mp_f_freemode_01`). The default hairstyles will have been replaced by the ones in this pack.

---

### Folder Structure

Each folder is named after the **numeric ID** of the item in the server's clothing menu:

- **Format:** 3 digits (e.g. `001`, `012`, `038`)
- **Correspondence:** the folder number matches the position/ID in the menu.

| Folder | ID | Description |
|:--|:--|:--|
| `001` | **1** | Asset corresponding to position 1 |
| `038` | **38** | Asset corresponding to position 38 |
| `105` | **105** | Asset corresponding to position 105 |

### Adding or Changing Hairstyle

1. Look up the numeric ID of the hairstyle in your appearance menu.
2. Pad it with zeros to 3 digits (ID `5` → `005`).
3. Place the corresponding files (drawables, textures, etc.) inside that folder.

> [!NOTE]
> Keeping this naming format ensures compatibility when indexing and updating files.

---

### Credits

The hairstyles in this pack come from community creators at **[GTA5-Mods](https://www.gta5-mods.com/)** and were converted to FiveM replacements using **[Pleb Masters](https://forge.plebmasters.de/)**.

---

### Contributing

They are welcome and greatly appreciated! It doesn’t matter if it’s your first PR. You can help with:

- **New hairstyles**
- **Fixes**
- **Documentation**
- **Testing**

### Pull Request Checklist

- [ ] The files are in the correct 3-digit folder.
- [ ] I've tested the hairstyle in-game (no clipping or broken textures).
- [ ] I've attached screenshot(s) of the result.

---

### Support the Project

If this pack has been useful to you:

- ⭐ **Give the repo a star**
