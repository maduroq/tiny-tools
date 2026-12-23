# Tiny Flow

**Turn diagrams into motion.** Show how a document moves through an approval process or how data travels between systems. Build and animate a flowchart in one HTML file.

## Open the tool

[Open Tiny Flow in your browser](https://htmlpreview.github.io/?https://github.com/maduroq/tiny-tools/blob/main/tools/tiny-flow/index.html) using third-party HTML Preview, or [download Tiny Flow](https://github.com/maduroq/tiny-tools/raw/refs/heads/main/tools/tiny-flow/index.html) and open it locally in a modern browser. You can rename [index.html](index.html) to `TinyFlow.html`. The downloaded file works offline without an account or installation.

## Animate your first diagram

1. Under **Project**, choose **Example projects → Conditional approval** to try a branching flowchart, or choose **New blank**.
2. Choose **New → Node** to add a step. Drag it into place and select it to edit its label, shape, and colour.
3. Choose **New → Connect**, then select the starting node and the destination. Select the line to change its path and animation.
4. Set the loop length under **Project**. Drag the sliders in **Reveal timeline** to choose when each item appears. Select **Preview** to watch the result.

Open **Help** for the guided tour and keyboard shortcuts. **Settings** lets you switch between English and Dutch, change the theme, and move the timeline.

## Save and export

Choose **Settings → Save JSON** to keep an editable copy with the layout and animation intact. Use **Settings → Open** to reopen it.

For presentations or documentation, choose a **Canvas resolution**, then select a format in **Settings** and choose **Export**.

- **PNG** captures the current frame. Pause and move the playback slider to pick the moment you want.
- **Animated SVG** keeps the animation and embeds the nodes as raster images. PNG and SVG both support transparent backgrounds.
- **Video** records one loop in real time. Keep the tab visible until recording finishes. The browser determines whether the file is MP4 or WebM.

## Mermaid and privacy

Under **Settings → Interoperability**, paste a basic Mermaid flowchart or project JSON, select **Validate**, then **Import**. Import replaces the canvas. **Undo** restores it. Mermaid export keeps labels and connections. Save JSON to preserve timing and layout.

The downloaded tool processes diagrams locally. Autosave keeps one draft in the browser when storage is available. Save a JSON copy before switching projects.

AI prompts are optional. Tiny Flow never contacts an AI service or asks for an API key. If you choose to share a project, **Mask labels and strip icons** hides the labels and icons but leaves the diagram structure visible. Review the text before sharing it.

## License

Covered by the repository's [MIT license](../../LICENSE).
