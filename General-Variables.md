| Variable                         | Description                           | Type    |
| -------------------------------- | ------------------------------------- | ------- |
| tide_print_newline_before_prompt | print an empty line before the prompt | boolean |

### prompt_connection

| Variable | Description                                                           | Type   |
| -------- | --------------------------------------------------------------------- | ------ |
| color    | color of prompt connection                                            | color  |
| icon     | repeated symbol that spans gap between left and right sides of prompt | string |

### left_prompt

| Variable                        | Description                                               | Type    |
| ------------------------------- | --------------------------------------------------------- | ------- |
| frame_color                     | color of the left prompt frame                            | color   |
| frame_enabled                   | display the left prompt frame                             | boolean |
| item_separator_diff_color       | string to separate items with different background colors | string  |
| item_separator_same_color       | string to separate items with the same background color   | string  |
| item_separator_same_color_color | color of the item_separator_same_color                    | color   |
| items                           | order of items to print in the left prompt                | list    |
| pad_items                       | add spaces to the ends of each item                       | boolean |
| prefix                          | string to put before the left prompt                      | string  |
| suffix                          | string to put after the left prompt                       | string  |

### right_prompt

| Variable                        | Description                                               | Type    |
| ------------------------------- | --------------------------------------------------------- | ------- |
| frame_color                     | color of the right prompt frame                           | color   |
| frame_enabled                   | display the right prompt frame                            | boolean |
| item_separator_diff_color       | string to separate items with different background colors | string  |
| item_separator_same_color       | string to separate items with the same background color   | string  |
| item_separator_same_color_color | color of the item_separator_same_color                    | color   |
| items                           | order of items to print in the right prompt               | list    |
| pad_items                       | add spaces to the ends of each item                       | boolean |
| prefix                          | string to put before the right prompt                     | string  |
| suffix                          | string to put after the right prompt                      | string  |
