# svgdebug
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

A simple SVG drawing tool.

## Demo
https://code4fukui.github.io/svgdebug/

## Features
- Draw lines by clicking
- For a cubic Bézier curve, enable **Cubic Bézier** and choose a starting point if the path is empty. Click two control points, then the end point. Undo removes the last pending control point or the last complete segment. Switching modes discards pending points.
- Move the drawing by command/alt-clicking
- Undo drawing with Ctrl+Z
- Download the SVG drawing

## Usage
The tool is accessible through a web browser. Simply click or command/alt-click on the grid to draw lines and shapes. The generated SVG code is displayed in the textarea and can be downloaded by clicking the "download SVG" button.

## License
This project is licensed under the [MIT License](LICENSE).
