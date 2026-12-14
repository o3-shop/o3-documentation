# Admin child theme

You can change single files of the admin theme without touching the shop files. A change then survives updates.

## Set it up

1. Create a folder with the name of your choice, for example `myadmin`, in `Application/views/` (templates, language files) and in `out/` (CSS, JavaScript, images). Put in it only the files that you want to change, with the same names and sub-paths as the stock admin files in `Application/views/admin/` and `out/admin/`.
2. Name the folder in `.env`:

   ```
   O3SHOP_CONF_ADMINCUSTOMTHEME="myadmin"
   ```

3. Clear the cache: `php o3 cache:clear`.

The setting is the shop parameter `sAdminCustomTheme`. A value stored in the database works too. Updated shops that still use an old `config.inc.php` must move to `.env` anyway, see [Update from 1.7 to 2.0](../Installation/UpdateTo2.md).

## Rules

- A file in your folder replaces the stock file with the same name. Other files come from the stock admin theme.
- This covers templates, CSS, JavaScript, images and language files.
- The stock admin templates ask for their CSS, JavaScript and images by file name, so a child folder can replace each of them.
- In CSS, `@import` and `url()` resolve relative to your folder. A `main.css` in your folder must import the stock files, for example `../../admin/src/main_facelift.css`, or bring all rules itself.

Check after each shop update that your copied files still match the stock ones.
