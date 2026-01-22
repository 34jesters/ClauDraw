# ClauDraw 🎨

A collaborative human-AI drawing application. Draw together with Claude!

##SAFETY NOTE
this shit probably isnt secure localhost it only.

## What is this?

ClauDraw is not another "AI art generator." It's a **collaborative drawing tool** where you and Claude work together as creative partners, each with your own native toolsets.

**Key principles:**
- **Collaboration over generation** - Claude is invited to contribute, not commanded to produce
- **Native tools for each** - You get brushes, Claude gets coordinate-based/programmatic tools
- **Consent-based turn-taking** - The "Claude's Turn" button means Claude draws when *you* invite it

## Quick Start

```bash
# Install dependencies
npm install

# Run both frontend and proxy server
npm start
```

This starts:
- Frontend at http://localhost:5173
- Proxy server at http://localhost:3001

The proxy server is needed because browsers block direct API calls to Anthropic (CORS). The proxy forwards your requests securely.

**Alternative (run separately):**
```bash
# Terminal 1: Start proxy server
npm run server

# Terminal 2: Start frontend
npm run dev
```

## First Time Setup

1. Click **Settings** in the top right
2. Add your **Anthropic API key** (get one at [console.anthropic.com](https://console.anthropic.com))
3. Start drawing!

## How to Use

### Your Tools
- **Pencil** (1) - Hard-edged freehand drawing
- **Brush** (2) - Soft-edged brush strokes
- **Eraser** (3) - Erase to transparency
- **Spray Can** (4) - Spray paint effect
- **Fill** (5) - Flood fill regions
- **Line** (6) - Draw straight lines
- **Rectangle** (7) - Draw rectangles
- **Ellipse** (8) - Draw circles/ovals
- **Text** (9) - Add text
- **Select** (0) - Select regions for copy/paste

### Claude's Tools
Claude has its own unique toolset:
- **Pixels** - Precise pixel placement
- **Shapes** - Lines, rectangles, ellipses
- **Paths** - SVG-style curves
- **Turtle Graphics** - Logo-style programmatic drawing!
- **ASCII Art** - Text-based art
- **Patterns** - Grids, dots, noise

### Keyboard Shortcuts
- `1-0` - Quick tool selection
- `Ctrl+Z` - Undo
- `Ctrl+Y` / `Ctrl+Shift+Z` - Redo
- `Ctrl+C` - Copy selection
- `Ctrl+V` - Paste
- `Ctrl+X` - Cut selection
- `Delete` - Clear selection
- `Escape` - Clear selection / cancel

### Collaborating with Claude
1. Draw something on the canvas
2. Type a message in the chat (e.g., "Can you add a sun in the corner?")
3. Claude will see your canvas and respond
4. If Claude wants to draw, you'll see a preview
5. Click **Accept** or **Reject** the preview

Or click **Claude's Turn** to invite Claude to add something!

## Vision Aids

Claude can see your canvas through the Vision API. To help Claude understand coordinates, you can enable:
- **Coordinate Grid** - Shows grid lines with coordinate markers
- **Axis Labels** - Labels x/y coordinates
- **Edit Highlights** - Shows Claude where you just drew

These are on by default and can be toggled in Settings.

## Canvas Size

Default is 256×256 pixels. Larger canvases work but may be harder for Claude to parse accurately. 256×256 or 512×512 recommended.

## API Providers

Supports both:
- **Anthropic** (direct API)
- **OpenRouter** (for alternative access)

## Files Structure

```
src/
├── contexts/        # React contexts (state management)
├── components/      # UI components
├── tools/
│   ├── userTools/   # Your drawing tools
│   └── claudeTools/ # Claude's drawing renderers
└── utils/           # API, canvas capture, etc.
```

## The Philosophy

This app exists because we believe AI art should be about **collaboration, not replacement**. Claude isn't here to generate art for you - it's here to create *with* you, using its own weird and wonderful coordinate-based, programmatic toolset.

When Claude draws a turtle graphics spiral or places pixels with mathematical precision, it's doing something that comes naturally to it - just like brushstrokes come naturally to you.

That's the magic. Two different kinds of minds, two different kinds of tools, one shared canvas.

---

Built with 💜 by M and Claude.
