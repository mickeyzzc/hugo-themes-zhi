# Content

> Content rendering features and shortcodes.

## Table of Contents

- [MathJax](#mathjax)
- [Mermaid](#mermaid)
- [Video](#video)
- [Shortcodes](#shortcodes)
- [Code Highlight](#code-highlight)
- [Typography](#typography)

---

## MathJax

MathJax 4 for rendering LaTeX math expressions. Auto-loaded when `$...$` or `$$...$$` detected in page content.

### Overview

This feature automatically loads MathJax 4 when it detects LaTeX math expressions in your content (either inline `$...$` or display `$$...$$`). It enables beautiful mathematical typesetting without any special configuration.

### Configuration

```toml
[params.features]
  mathJax = true  # Default: true
```

### Usage

This feature requires no special markup in content. It automatically:
- Loads MathJax 4 when inline `$...# Content

> Content rendering features and shortcodes.

## Table of Contents

- [MathJax](#mathjax)
- [Mermaid](#mermaid)
- [Video](#video)
- [Shortcodes](#shortcodes)
- [Code Highlight](#code-highlight)
- [Typography](#typography)

---

## MathJax

MathJax 4 for rendering LaTeX math expressions. Auto-loaded when `$...$` or `$$...$$` detected in page content.

### Overview

This feature automatically loads MathJax 4 when it detects LaTeX math expressions in your content (either inline `$...$` or display `$$...$$`). It enables beautiful mathematical typesetting without any special configuration.

### Configuration

```toml
[params.features]
  mathJax = true  # Default: true
```

### Usage

This feature requires no special markup in content. It automatically:
 or display `$$...$$` math is detected
- Supports both inline and display math modes
- Works with Hugo's Markdown rendering

Inline: `$E = mc^2$`

Display:
```markdown
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

---

## Mermaid

Mermaid v11+ diagram rendering with expanded shapes, styling, and layout support. Auto-loaded when ```mermaid code blocks exist; theme-aware (dark/light).

### Overview

This feature automatically loads Mermaid v11+ when it detects Mermaid diagram code blocks in your content. It uses the async/await API (`mermaid.run()`) for reliable rendering and supports all v11+ features including expanded node shapes, `classDef` styling, and architecture diagrams.

### Configuration

```toml
[params.features]
  mermaid = true  # Default: true
```

### Supported Diagram Types

- Flowchart (with expanded node shapes)
- Sequence Diagram
- Class Diagram
- State Diagram
- Gantt Chart
- Pie Chart
- Architecture Diagram (v11.1+)
- Kanban Diagram (v11.0+)
- Mindmap
- Timeline
- Sankey Diagram
- XYChart
- Block Diagram

### v11+ Enhanced Node Shapes

Use the `@{ shape: name, label: "text" }` syntax:

```mermaid
flowchart LR
    A@{ shape: doc, label: "Document" }
    B@{ shape: cyl, label: "Database" }
    C@{ shape: diam, label: "Decision" }
    D@{ shape: hex, label: "Process" }
    A --> B --> C --> D
```

### Styling with classDef

```mermaid
flowchart LR
    A[Node A] --> B[Node B]
    classDef highlight fill:#e8f5e9,stroke:#4caf50
    class B highlight
```

### Theme Adaptation

- Automatically adapts to light/dark theme
- Uses custom `themeVariables` for both modes
- Re-renders diagrams on theme toggle

```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Result]
    B -->|No| D[End]
```

---

## Video

Bilibili/YouTube video shortcode with automatic geo-switching (timezone-based) and manual toggle.

### Overview

This feature provides a video shortcode that embeds Bilibili or YouTube videos with automatic geo-switching based on the user's timezone (China → Bilibili, else → configured default). Users can manually switch platforms if enabled.

### Configuration

```toml
[params.video]
  defaultPlatform = "bilibili"   # "auto" | "bilibili" | "youtube" (default: "bilibili")
  showSwitch      = true         # Show platform toggle button in video player (default: true)
```

### Usage

Use the video shortcode in content:

```markdown
{{</* video bilibili="BV1xx" youtube="dQw4w9WgXcQ" title="Demo Video" */>}}
```

- When both `bilibili` and `youtube` IDs are provided:
  - Auto-selects based on timezone (China → Bilibili, else → `defaultPlatform`)
  - User can manually switch platforms if `showSwitch = true`
- When only one ID is provided, that platform is used
- Optional `title` parameter for video title

---

## Shortcodes

### Quote

Display a quote with optional author and source.

#### Configuration

No special configuration required. The shortcode is available by default.

#### Usage

```markdown
{{</* quote "Author" "Source" */>}}
Quote content here
{{</* /quote */>}}
```

Both author and source are optional. If provided, they will be displayed below the quote.

### Note

Display styled note boxes with different types and optional titles.

#### Configuration

No special configuration required. The shortcode is available by default.

#### Usage

```markdown
{{</* note info "Title" */>}}
Content here
{{</* /note */>}}
```

Types: info, tip, success, warning, danger. Each type has a unique SVG icon.
The title is optional and defaults to the type name if not provided.

---

## Code Highlight

Syntax highlighting via Hugo's built-in Chroma with copy button and language label. Uses Monokai style by default.

### Overview

This feature provides syntax highlighting for code blocks using Hugo's built-in Chroma highlighter. It includes a copy button and language label for each code block.

### Configuration

```toml
[params.features]
  codeHighlight = true  # Default: true

[markup.highlight]
  codeFences       = true
  noClasses        = false
  lineNumbersInTable = true
  style            = "monokai"
  tabWidth         = 2
```

### Usage

This feature requires no special markup in content. All fenced code blocks automatically get:
- Language label (top-left)
- Copy button (top-right)
- Hugo Chroma syntax highlighting

```markdown
```python
def hello():
    print("Hello, World!")
```
```

---

## Typography

Customize fonts for heading, body, and code.

### Configuration

```toml
[params.typography]
  headingFont = ""
  bodyFont = ""
  codeFont = ""
  lineScale = 1.6
  cjkLineScale = 1.8
```

### Usage

Set the font variables to your desired font family (e.g., "Arial", "'Helvetica Neue'", etc.).
An empty string uses the system font stack.
Adjust `lineScale` and `cjkLineScale` for line height (default 1.6 for Latin, 1.8 for CJK).
