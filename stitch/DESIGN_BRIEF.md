# SETFARM_STITCH_V3_GENERATION_CONTRACT

contract_schema: setfarm.design-generation-targets.v1
product_spec_hash: 79f1c0a01721ced3c2e5cf603ec5bd438ffa4194525b3da990a297d2bbc49f73
stage_id: all-targets-preview
Generate exactly 3 screens and no others in this response.
Target device type: DESKTOP.
All visible user-facing text must be in en.

## EXACT_SCREEN_TARGETS
SCREEN_TARGET_1:
- target_ref: TARGET_GAME_CANVAS
- surface_ref: SURF_GAME_CANVAS
- exact_screen_title: Game Canvas - Play Canvas Game
- exact_surface_attribute: data-surface-id="SURF_GAME_CANVAS"
- surface_kind: canvas
- exact_actions:
  - action_ref: ACT_START_GAME
    visible_intent: Start Game
    exact_action_attribute: data-action="ACT_START_GAME"
    exact_input_mappings: none
    exact_observable_selectors: [{"observableRef":"OBS_START_GAME_ROUTE_REMAINS_PLAY","selector":{"actionRef":"ACT_START_GAME","kind":"control"}},{"observableRef":"OBS_START_GAME_START_CONTROL_VISIBLE_ENABLED","selector":{"actionRef":"ACT_START_GAME","kind":"control"}}]

SCREEN_TARGET_2:
- target_ref: TARGET_PLAY_PAGE
- surface_ref: SURF_PLAY_PAGE
- exact_screen_title: Play Page - Play Canvas Game
- exact_surface_attribute: data-surface-id="SURF_PLAY_PAGE"
- surface_kind: page
- exact_actions:
  - action_ref: ACT_START_GAME
    visible_intent: Start Game
    exact_action_attribute: data-action="ACT_START_GAME"
    exact_input_mappings: none
    exact_observable_selectors: [{"observableRef":"OBS_START_GAME_ROUTE_REMAINS_PLAY","selector":{"actionRef":"ACT_START_GAME","kind":"control"}},{"observableRef":"OBS_START_GAME_START_CONTROL_VISIBLE_ENABLED","selector":{"actionRef":"ACT_START_GAME","kind":"control"}}]

SCREEN_TARGET_3:
- target_ref: TARGET_STATUS_PANEL
- surface_ref: SURF_STATUS_PANEL
- exact_screen_title: Status Panel - Play Canvas Game
- exact_surface_attribute: data-surface-id="SURF_STATUS_PANEL"
- surface_kind: panel
- exact_actions:
  - action_ref: ACT_START_GAME
    visible_intent: Start Game
    exact_action_attribute: data-action="ACT_START_GAME"
    exact_input_mappings: none
    exact_observable_selectors: [{"observableRef":"OBS_START_GAME_HIGH_SCORE_PERSISTED_RELOAD","selector":{"actionRef":"ACT_START_GAME","kind":"accessibility","name":"High score","role":"status","surfaceRef":"SURF_STATUS_PANEL"}},{"observableRef":"OBS_START_GAME_ROUTE_REMAINS_PLAY","selector":{"actionRef":"ACT_START_GAME","kind":"control"}},{"observableRef":"OBS_START_GAME_START_CONTROL_VISIBLE_ENABLED","selector":{"actionRef":"ACT_START_GAME","kind":"control"}},{"observableRef":"OBS_START_GAME_STATUS_TEXT_CURRENT_VALUE_ZERO","selector":{"actionRef":"ACT_START_GAME","kind":"accessibility","name":"0","role":"status","surfaceRef":"SURF_STATUS_PANEL"}},{"observableRef":"OBS_START_GAME_STATUS_TEXT_GAME_STARTED","selector":{"actionRef":"ACT_START_GAME","kind":"accessibility","name":"Game started","role":"status","surfaceRef":"SURF_STATUS_PANEL"}}]

## MACHINE_READABLE_COMPLETENESS_RULES
- The returned screen title must equal exact_screen_title byte-for-byte. Do not abbreviate, translate, normalize, decorate, or rename it.
- Return exactly one screen for each SCREEN_TARGET and no style-guide, assistant, summary, moodboard, PRD, or extra canvas.
- Every returned screen must preserve exact_surface_attribute byte-for-byte on exactly one root product-surface wrapper. Do not place a different SURF_* value in that screen.
- For every exact_actions entry, render exactly one actionable HTML element and preserve the exact data-action="ACT_*" attribute on that same button, link, or input element.
- Do not put ACT_* only in prose, labels, nearby wrappers, comments, scripts, or a different DOM element; the actionable element itself owns data-action.
- For every exact_input_mappings entry, exactly one value-providing element must preserve data-action-input="ACT_*.field". A checkbox/action element may carry both data-action and data-action-input when it supplies its own value.
- For every exact_observable_selectors entry, preserve the exact selector contract: control selectors bind the same data-action element, surface selectors require one wrapper with data-surface-id equal to the exact SURF_* ref, and accessibility selectors require the exact role plus an explicit aria-label equal to the declared name byte-for-byte on one element. The Setfarm converter assigns semantic observable IDs only after this exact match.
- Do not emit any button, link, input, textarea, select, checkbox, tab, menu item, or other actionable control that is not declared by exact_actions or exact_input_mappings.
- Disabled-looking, placeholder, icon-only, overflow, breadcrumb, navigation, and decorative controls are still controls and are forbidden unless declared above.
- Custom data-action and data-action-input attributes are contractual source, not visual copy. Preserve their exact case and spelling in exported HTML.

## PRODUCT_SCOPE
Product: Play Canvas Game
Goals: Expose a /play route that hosts the browser canvas game as the application entry point. | Provide a Start control whose activation transitions application state to the playing phase. | Persist the current high score to local storage so it survives page reloads. | After Start, display the text 'Game started' alongside the value 0 in the status panel. | Keep the Start control visible and enabled after activation. | After Start, remain on the /play route without navigation.
Do not invent product behavior outside the typed targets above.