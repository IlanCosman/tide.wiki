# Custom Items
## Simple

1. Write your item with a particular naming scheme: `_tide_item_<ITEM NAME>`.

   ```fish
   function _tide_item_example
      _tide_print_item example 'Hello World!'
   end
   funcsave _tide_item_example # save it to ~/.config/fish/functions
   ```

2. Color your item by setting some variables:

   ```fish
   set -U tide_example_color yellow
   set -U tide_example_bg_color normal
   ```

You can also use hex colors, without the typical leading `#`:

   ```fish
   set -U tide_example_color CCFF00
   set -U tide_example_bg_color 000000
   ```

3. Add it to your prompt (only append once)
   ```fish
   echo $tide_right_prompt_items
   set --append tide_right_prompt_items example
   ```


## Advanced
1. Again, use the tide item naming scheme: `_tide_item_<ITEM NAME>`.

   ```fish
   function _tide_item_example2
      # print item     with this name  and this icon          given by this command substitution
      _tide_print_item example2        $tide_example2_icon' ' (some_command --version | string split ' ')[2]
   end
   funcsave _tide_item_example2
   ```

2. As before, color your item by setting some variables.

   ```fish
   set -U tide_example2_color CCFF00
   set -U tide_example2_bg_color normal
   ```

3. Set a corresponding icon for the item

   ```fish
   set -U tide_example2_icon ''

4. Finally, add it to your prompt

   ```fish
   echo $tide_right_prompt_items
   set --append tide_right_prompt_items example
   ```

5. If you've gotten this far, and your segment is working, Create a Pull Request!
- Add your new function to `/functions/tide/configure/_tide_item_{your item name}.fish`
- Add the variables for colors and icons to all the files in `/functions/tide/configure/configs`
- Add a test to `/tests`
- `make` sure everything is working. You may have to uninstall tide if you've previously installed it using fisher.