# This folder only

With **Settings > Browsing > Remember view for each folder** enabled, open the
folder you want to customize, open **View options** (the chevron beside the view
buttons), and turn on **This folder only**. Choose its view and sorting as usual.

The folder remembers those choices after a restart. Subfolders without saved
choices use the defaults in Settings. This also stops Details columns and folder
order from carrying down through that folder. A subfolder with its own saved
choices keeps them; it can pass them on to its descendants as usual.

Turn **This folder only** off to restore inheritance. Existing saved folders keep
the previous behavior until this option is turned on for them. Changes take
effect in subfolders the next time they are opened; tabs already showing them
keep their current view, as with other per-folder view changes.

Arke's normal defaults for Downloads and folders containing mostly pictures or
videos still apply when those folders have no saved view of their own.

The option is saved as `this_folder_only: true` in that folder's entry in
`folder_views.json`. Missing or invalid values keep the previous inheritance
behavior. Older Arke versions ignore the field.

This fork checks `fengzhuo-sudo/Arke-this-folder-only` for updates so an upstream
release does not replace the custom build.
