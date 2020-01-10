The core of configuration is `config.json`, which contains a JSON array of Config objects. Each of these yields a single skin, allowing multiple skins to be created in one run.

## Structure

Optional parameters are marked with a question mark (?).

| Property | Type | Description |
| - | - | - |
| `folder` | string | The folder name of this skin. In osu!stable, this will be the display name of the skin. |
| `hd` | boolean | If the skin should be generated in HD (`@2x`). |
| `animation_framerate` | integer | The framerate of most animations in the skin (in frames per second). If `0`, animations will be disabled. |
| `scorebar_name` | string | The name which should be displayed on the score bar. If empty, no name will be displayed. |
| `scorebar_flag` | string | The two-letter [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code of the country whose flag should be displayed on the scorebar. Flags are dynamically fetched from *osu!*'s servers ([e.g.](https://osu.ppy.sh/images/flags/US.png)). |
| `followpoint_width` | float | How thick followpoints should be (in pixels). |
| `judgement_length` | float | How long the judgement animation should last (in seconds). |
| `parameters` | [Parameters](Parameters) | The fine-tuned parameters for this skin. This may be empty. |