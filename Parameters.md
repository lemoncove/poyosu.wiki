<!--
\s+?\[JsonProperty\("(.+?)"\)\]\n\s+?.+?public (.+?) .+?=[^;]+;
| `$1` | $2 | - |\n
-->

Parameters are individual values which control fine aspects of the generation of graphics.

## Structure

All parameters are optional.

| Property | Type | Description |
| - | - | - |
| `hd` | boolean | If the skin should be generated in HD (`@2x`). |
| `animation_enabled` | boolean | If animations should be enabled. |
| `animation_framerate` | integer | The framerate of most animations in the skin (in frames per second). |
| `combo_colors` | Color[] | A list of combo colors. |
| `cursor_inner_color` | Color | The color of the inside part of the cursor. |
| `cursor_outer_color` | Color | The color of the outside part of the cursor (ring or border). |
| `cursor_outer_color` | Color | The color of the cursor glow. |
| `cursor_glow_enabled` | boolean | If the cursor should have a glow. |
| `cursor_radius` | float | The radius of the cursor (in pixels). |
| `cursor_border_enabled` | boolean | If the cursor should have a sharp border. |
| `cursor_trail_enabled` | boolean | If the cursor trail should be enabled. |
| `cursor_trail_color` | Color | The color of the cursor trail. |
| `cursor_trail_radius` | float | The radius of the cursor trail. |
| `cursor_trail_smooth` | boolean | If the cursor should be smooth (as opposed to segmented). |
| `cursor_trail_ultrasmooth` | boolean | If the cursor trail should be extra smooth. This will decrease the cursor size to half its original size. This should be compensated for by setting the "Cursor size" option in *osu!* to 2x. |
| `scorebar_label_enabled` | boolean | If the scorebar should have a label above it. |
| `scorebar_label_name` | string | What the scorebar's label, if enabled, should read. |
| `scorebar_label_flag_enabled` | boolean | If the scorebar should have a flag beside it. |
| `scorebar_label_flag` | string | Which flag, if enabled, should be displayed beside the scorebar. |
| `followpoint_enabled` | boolean | If followpoints should be visible. |
| `followpoint_width` | float | The thickness of followpoints (in pixels). |
| `judgement_length` | float | The length of judgement animations (in seconds). |
