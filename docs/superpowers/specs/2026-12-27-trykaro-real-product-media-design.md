# TryKaro Real Product Media Design

## Intent
Give visitors to the public TryKaro repository clear proof of what the live product does, using authentic UI captures to make the project easier to understand and try.

## Goals
- Capture useful desktop views of the live site with Browser MCP: home/deals, searchable results, a deal detail, and Find Cheaper.
- Create an animated GIF only from actual captured browser frames.
- Create a 1200×630 social preview derived from an actual product screenshot, with no AI-generated or programmatically drawn UI.
- Store media in the repository and feature it in the README.

## Non-goals and anti-goals
- Do not generate, reconstruct, or simulate product screens.
- Do not modify or deploy the live website; this public repository has only a README and license, not its source.
- Do not claim site-level Open Graph metadata was changed. The social image can be used as the repository's GitHub social preview, which is configured separately.
- Do not leave capture navigation or changed state in the user's existing browser tabs.

## Constraints
- Use Browser MCP for all product screenshots.
- Use one temporary browser tab at a time; reload after each screenshot and close the temporary tab at the end.
- Use FFmpeg only to encode genuine frames into a GIF and crop/resize a genuine screenshot for social preview.
- Capture the live public site; show useful labels, prices, and controls without overlays hiding product UI.
- Keep outputs in `assets/`, with meaningful filenames, and link them from the README.

## Approaches
- **Browser captures + FFmpeg packaging (chosen):** capture actual screen states with Browser MCP; FFmpeg packages selected frames and adapts one real screenshot to 1200×630. This best preserves the real product and the user's requested workflow.
- **Generated mockups or graphics:** rejected because these would not be genuine screenshots.
- **README-only description:** rejected because it would not provide the visual proof requested.

## Design
Capture four polished product views in a single sequential browser tab: home deals, search results, a deal detail, and Find Cheaper. Capture a small sequence of real frames for a concise workflow GIF, and use a real home/deals screenshot for the social preview. Save source screenshots under `assets/screenshots/`, the GIF as `assets/trykaro-demo.gif`, and the preview as `assets/social-preview.jpg`. Add clear captions and embeds to the README. Validate file dimensions, animation, and relative links. Leave GitHub social-preview configuration and publishing for the repository owner to approve after reviewing the assets.

## Builder decisions
- Use desktop viewport captures at Browser MCP's available resolution; do not fabricate a mobile viewport.
- Keep the GIF short and legible, focused on search/filter to a useful product result rather than a long page tour.
- Do not commit or push until the user has reviewed the finished files.
