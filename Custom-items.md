Creating a custom item for Tide is pretty simple:

1. Write your item with a particular naming scheme: `_tide_item_<ITEM NAME>`.

   ```fish
   function _tide_item_example
      _tide_print_item example 'Hello world!'
   end
   ```

2. Color your item by setting some variables:

   ```fish
   set -U tide_example_color yellow
   set -U tide_example_bg_color normal
   ```
