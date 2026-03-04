# Copilot Instructions for POPCAT CLASSIC

## Project Overview
This is a minimal web-based implementation of the POPCAT game. Currently consists of:
- **index.html**: Single-page HTML with a cat image and click counter display
- **imgs/**: Image assets (popcat.svg main graphic, p.png, op.png, bg.jpg)
- **pops/**: Audio effects (4 MP3 sound files for click feedback)

## Architecture Notes
- **Minimal structure**: No build process, no external dependencies, no frameworks
- **Assets organization**: 
  - Images in `imgs/` folder (includes main cat SVG)
  - Sound effects in `pops/` folder (4 variants for pop sounds)
- **Entry point**: `index.html` - simple HTML with inline structure

## Key Elements
1. **HTML Structure**:
   - `<img src="imgs/popcat.svg">` displays the main cat graphic (currently 400px width)
   - `<div id="p">0</div>` shows the click counter

2. **Asset Naming Convention**:
   - Images: descriptive names (popcat.svg, bg.jpg, p.png, op.png)
   - Sounds: sequential (pop1.mp3 through pop4.mp3)

## Development Patterns
- **Static files**: All assets are pre-built; no compilation needed
- **Web delivery**: Open index.html directly in browser or serve via HTTP server
- **Responsive assets**: SVG for main graphic (scalable), PNG/JPG for backgrounds and sprites

## Common Next Steps (if extending)
- Add CSS styling to `<style>` tag or external stylesheet
- Add JavaScript for game mechanics (click handling, counter increment, audio playback)
- Consider adding to `<meta name="viewport">` for mobile responsiveness
- Add CSS for `cat-img` class styling

## Notes for AI Agents
- This is a starter/template project with minimal implementation
- Focus is on clean asset organization and simple HTML structure
- When adding features, maintain the clear separation between content (HTML), styling (CSS), and behavior (JS)
- Audio files are split into variants for variety in game feedback
