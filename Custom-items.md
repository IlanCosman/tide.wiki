# This page is not yet up to date for version 5.0

Creating a custom item for Tide is pretty simple:

1. Write your item with a particular naming scheme: `_tide_item_<ITEM NAME>`.

   ```fish
   function _tide_item_example
       set_color yellow
       echo 'Hello world!'
   end
   ```

2. Give your item a background color with a particular naming scheme: `tide_<ITEM NAME>_bg_color`.

   ```fish
   set -U tide_example_bg_color normal
   ```
