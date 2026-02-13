# Chapter 11: TikZ Basics

## What is TikZ?

TikZ is a powerful package for creating graphics and diagrams directly in LaTeX.

### Loading TikZ

```latex
\usepackage{tikz}
```

## Basic TikZ Picture

```latex
\begin{tikzpicture}
    % Drawing commands here
\end{tikzpicture}
```

## Drawing Basic Shapes

### Lines

```latex
\begin{tikzpicture}
    \draw (0,0) -- (2,0);  % Horizontal line
    \draw (0,0) -- (0,2);  % Vertical line
    \draw (0,0) -- (2,2);  % Diagonal line
\end{tikzpicture}
```

### Rectangles

```latex
\begin{tikzpicture}
    \draw (0,0) rectangle (3,2);
\end{tikzpicture}
```

### Circles

```latex
\begin{tikzpicture}
    \draw (0,0) circle (1cm);  % Circle with 1cm radius
\end{tikzpicture}
```

### Ellipses

```latex
\begin{tikzpicture}
    \draw (0,0) ellipse (2cm and 1cm);
\end{tikzpicture}
```

## Coordinates

TikZ uses (x,y) coordinates:

```latex
(0,0)    % Origin
(2,3)    % 2 units right, 3 units up
(-1,2)   % 1 unit left, 2 units up
```

Units: `cm`, `mm`, `pt`, `in`

```latex
(2cm,3cm)   % 2cm right, 3cm up
(1in,0.5in) % 1 inch right, 0.5 inch up
```

## Styling

### Line Width

```latex
\draw[thin] (0,0) -- (2,0);
\draw[thick] (0,0.5) -- (2,0.5);
\draw[very thick] (0,1) -- (2,1);
\draw[ultra thick] (0,1.5) -- (2,1.5);
```

Custom width:
```latex
\draw[line width=2pt] (0,0) -- (2,0);
```

### Colors

```latex
\draw[red] (0,0) -- (2,0);
\draw[blue, thick] (0,0.5) -- (2,0.5);
\draw[green!50!black] (0,1) -- (2,1);  % 50% green, 50% black
```

### Line Styles

```latex
\draw[dashed] (0,0) -- (2,0);
\draw[dotted] (0,0.5) -- (2,0.5);
\draw[dash dot] (0,1) -- (2,1);
```

### Fill Colors

```latex
\draw[fill=blue] (0,0) rectangle (2,1);
\draw[fill=red!30] (3,0) circle (0.5cm);
```

### Fill and Draw

```latex
\draw[fill=blue!20, draw=blue, thick] (0,0) rectangle (2,1);
```

## Nodes (Text and Labels)

### Basic Node

```latex
\node at (0,0) {Text};
```

### Node with Styling

```latex
\node[color=red] at (1,1) {Red text};
\node[font=\Large] at (2,2) {Large text};
```

### Node Shapes

```latex
\node[circle, draw] at (0,0) {Circle};
\node[rectangle, draw] at (2,0) {Rectangle};
\node[ellipse, draw] at (4,0) {Ellipse};
```

### Node with Fill

```latex
\node[circle, draw=blue, fill=blue!20] at (0,0) {Node};
```

## Positioning

### Absolute Positioning

```latex
\begin{tikzpicture}
    \node at (0,0) {Origin};
    \node at (2,1) {Point A};
    \node at (4,2) {Point B};
\end{tikzpicture}
```

### Relative Positioning

```latex
\begin{tikzpicture}
    \node (A) at (0,0) {A};
    \node (B) at (2,0) {B};
    \draw[->] (A) -- (B);  % Arrow from A to B
\end{tikzpicture}
```

### Anchors

```latex
\node[anchor=north] at (0,0) {Text};  % Top of text at (0,0)
\node[anchor=south] at (0,0) {Text};  % Bottom at (0,0)
\node[anchor=east] at (0,0) {Text};   % Right side at (0,0)
\node[anchor=west] at (0,0) {Text};   % Left side at (0,0)
```

## Page Positioning with remember picture and overlay

### Positioning on Page

```latex
\begin{tikzpicture}[remember picture, overlay]
    \node at (current page.center) {Center of page};
    \node at (current page.north) {Top of page};
    \node at (current page.south) {Bottom of page};
\end{tikzpicture}
```

### Page Anchors

- `current page.center` - Center
- `current page.north` - Top center
- `current page.south` - Bottom center
- `current page.east` - Right center
- `current page.west` - Left center
- `current page.north west` - Top left corner
- `current page.north east` - Top right corner
- `current page.south west` - Bottom left corner
- `current page.south east` - Bottom right corner

### Shifting from Anchors

```latex
\begin{tikzpicture}[remember picture, overlay]
    \node[anchor=north west, xshift=1cm, yshift=-1cm] 
        at (current page.north west) {Logo};
\end{tikzpicture}
```

- `xshift` - Move horizontally (positive = right)
- `yshift` - Move vertically (positive = up)

## Including Images in TikZ

```latex
\begin{tikzpicture}[remember picture, overlay]
    \node at (current page.center) {
        \includegraphics[width=5cm]{logo.png}
    };
\end{tikzpicture}
```

### With Opacity

```latex
\node[opacity=0.1] at (current page.center) {
    \includegraphics[width=10cm]{watermark.png}
};
```

## Complete Examples

### Example 1: Simple Diagram

```latex
\begin{tikzpicture}
    % Boxes
    \node[rectangle, draw, fill=blue!20, minimum width=2cm, minimum height=1cm] 
        (box1) at (0,0) {Input};
    \node[rectangle, draw, fill=green!20, minimum width=2cm, minimum height=1cm] 
        (box2) at (4,0) {Process};
    \node[rectangle, draw, fill=red!20, minimum width=2cm, minimum height=1cm] 
        (box3) at (8,0) {Output};
    
    % Arrows
    \draw[->, thick] (box1) -- (box2);
    \draw[->, thick] (box2) -- (box3);
\end{tikzpicture}
```

### Example 2: Cover Page Layout

```latex
\begin{tikzpicture}[remember picture, overlay]
    % Background
    \fill[blue!10] (current page.south west) rectangle (current page.north east);
    
    % Top left logo
    \node[anchor=north west, xshift=1cm, yshift=-1cm] 
        at (current page.north west) {
        \includegraphics[width=3cm]{logo1.png}
    };
    
    % Top right logo
    \node[anchor=north east, xshift=-1cm, yshift=-1cm] 
        at (current page.north east) {
        \includegraphics[width=3cm]{logo2.png}
    };
    
    % Center title
    \node[align=center] at (current page.center) {
        {\Huge\bfseries\color{blue} Document Title}\\[0.5cm]
        {\Large Subtitle}
    };
    
    % Bottom info
    \node[anchor=south, yshift=1cm] at (current page.south) {
        \small Contact Information
    };
\end{tikzpicture}
```

### Example 3: Flowchart

```latex
\begin{tikzpicture}[
    node distance=2cm,
    box/.style={rectangle, draw, fill=blue!20, minimum width=2.5cm, minimum height=1cm},
    decision/.style={diamond, draw, fill=yellow!20, aspect=2}
]
    \node[box] (start) {Start};
    \node[box, below of=start] (process1) {Process 1};
    \node[decision, below of=process1] (decision) {Decision?};
    \node[box, below of=decision, yshift=-1cm] (process2) {Process 2};
    \node[box, right of=decision, xshift=2cm] (process3) {Process 3};
    \node[box, below of=process2] (end) {End};
    
    \draw[->] (start) -- (process1);
    \draw[->] (process1) -- (decision);
    \draw[->] (decision) -- node[left] {Yes} (process2);
    \draw[->] (decision) -- node[above] {No} (process3);
    \draw[->] (process2) -- (end);
    \draw[->] (process3) |- (end);
\end{tikzpicture}
```

## Practice Exercises

### Exercise 1: Basic Shapes
Draw:
- A rectangle
- A circle
- A line connecting them

### Exercise 2: Styled Diagram
Create a diagram with:
- 3 colored boxes
- Arrows connecting them
- Labels on arrows

### Exercise 3: Cover Page
Design a cover page with:
- Two logos (top corners)
- Centered title
- Bottom contact info

## Key Takeaways

- `\usepackage{tikz}` to load TikZ
- `\begin{tikzpicture}...\end{tikzpicture}` for drawings
- `\draw` for lines and shapes
- `\node` for text and labels
- `[remember picture, overlay]` for page positioning
- `current page.anchor` for page locations
- `xshift`, `yshift` for fine positioning
- Styling: colors, line width, fill
- Coordinates: `(x,y)` with units

## Next Steps

In Chapter 12, you'll learn about:
- Creating custom environments
- Using tcolorbox
- Reusable components
- Advanced customization

---

**Continue to:** [Chapter 12: Custom Environments](chapter_12_custom_environments.md)
