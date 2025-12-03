# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a GitHub Pages site for the research project **SEEA-R1: Tree-Structured Reinforcement Fine-Tuning for Self-Evolving Embodied Agents**. It serves as a static project page showcasing research results, methodology, and visual demonstrations of embodied AI agents.

## Architecture

### Single-Page Static Site

The site is built as a single HTML page (`index.html`) with no build process. Content is displayed using:

- **Bulma CSS framework** for layout and styling
- **jQuery** for interactive elements
- **Bulma Carousel** and **Bulma Slider** plugins for interactive components
- **Font Awesome** for icons

### Directory Structure

```
/
├── index.html                    # Main and only HTML page
├── static/
│   ├── css/                     # Stylesheets (Bulma + custom)
│   │   ├── bulma.min.css
│   │   ├── bulma-carousel.min.css
│   │   ├── bulma-slider.min.css
│   │   ├── fontawesome.all.min.css
│   │   └── index.css            # Custom styles for this project
│   ├── js/                      # JavaScript files
│   │   ├── bulma-carousel.min.js
│   │   ├── bulma-slider.min.js
│   │   ├── fontawesome.all.min.js
│   │   └── index.js             # jQuery initialization and carousel setup
│   ├── images/                  # Static images (PNG)
│   │   ├── teaser.png
│   │   ├── framework.png
│   │   ├── trees.png
│   │   ├── unseen_task.png
│   │   └── ablation.png
│   └── videos/                  # Video demonstrations
│       └── paired_videos/       # Task-categorized videos
│           ├── attribute_qa/
│           ├── navigation/
│           ├── object_interaction/
│           └── spatial_qa/
```

### Content Organization

The `index.html` file contains several key sections in order:

1. **Hero Section** - Project title and main heading
2. **Teaser Section** - Overview image and high-level description
3. **Abstract Section** - Research paper abstract
4. **Framework Section** - Technical approach with diagrams:
   - Main framework diagram
   - MCTS (Monte Carlo Tree Search) visualization
   - Comparison charts for unseen tasks
   - Ablation study results
5. **EmbodiedEval Gallery** - Video demonstrations organized by task type:
   - AttributeQA
   - Navigation
   - Object Interaction
   - SpatialQA

Each video demonstration includes task description and success/failure indicator.

## Development

### Local Testing

Since this is a static site, you can test locally using any HTTP server:

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then navigate to `http://localhost:8000`

### Deployment

This repository is configured for GitHub Pages. Changes pushed to the `main` branch are automatically deployed.

## Key Technical Details

### Video Grid Layout

The video gallery uses a CSS Grid layout (`.attribute-container`) with:
- 3 columns per row
- Fixed dimensions (320px width × 350px height per block)
- 24px gap between items
- Videos use `object-fit: cover` for consistent display

### Carousel Configuration

The Bulma Carousel in `static/js/index.js` is configured with:
- 3 slides visible at once
- Auto-scroll every 3 seconds
- Infinite loop enabled

Note: The carousel initialization is present in the code but may not be actively used on the current page layout.

### Styling Conventions

Custom styles in `static/css/index.css`:
- Uses Google Sans font for headings and Noto Sans for body
- Video blocks are flex containers with consistent spacing
- Success indicators use green text, failures use red text
- Left-aligned text for task descriptions within video blocks

## Modifying Content

### Adding New Videos

1. Place video files in appropriate subdirectory under `static/videos/paired_videos/`
2. Add video block HTML to corresponding section in `index.html`:
   ```html
   <div class="video-block">
     <video autoplay controls muted loop playsinline height="100%">
       <source src="static/videos/paired_videos/[category]/[filename].mp4" type="video/mp4">
     </video>
     <p class="left-align">Task: [task description]</p>
     <p class="left-align">Result:<span style="color: green;">Succeed</span></p>
   </div>
   ```

### Adding New Images

Place PNG files in `static/images/` and reference with:
```html
<img src="static/images/[filename].png" style="width: 80%; height: auto; display: block; margin: 0 auto;" />
```

### Updating Text Content

All text content is inline in `index.html`. No separate content files or templating system is used.
