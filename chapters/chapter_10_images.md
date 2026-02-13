# Chapter 10: Images and Graphics

## Including Images

### Loading the Package

```latex
\usepackage{graphicx}
```

### Basic Image Inclusion

```latex
\includegraphics{filename}
```

**Supported formats:** PNG, JPG, PDF

### Image with Options

```latex
\includegraphics[width=5cm]{image.png}
\includegraphics[height=3cm]{image.jpg}
\includegraphics[scale=0.5]{image.pdf}
```

### Common Options

| Option | Description | Example |
|--------|-------------|---------|
| `width` | Set width | `width=5cm` |
| `height` | Set height | `height=3cm` |
| `scale` | Scale factor | `scale=0.5` |
| `angle` | Rotation angle | `angle=90` |
| `keepaspectratio` | Maintain aspect ratio | `width=5cm, keepaspectratio` |

### Relative Sizing

```latex
\includegraphics[width=0.5\textwidth]{image.png}  % 50% of text width
\includegraphics[width=0.8\linewidth]{image.png}  % 80% of line width
\includegraphics[width=\textwidth]{image.png}     % Full text width
```

## The Figure Environment

### Basic Figure

```latex
\begin{figure}[placement]
    \centering
    \includegraphics[width=0.6\textwidth]{image.png}
    \caption{Image description}
    \label{fig:mylabel}
\end{figure}
```

### Placement Options

| Option | Meaning |
|--------|---------|
| `h` | Here (approximately) |
| `t` | Top of page |
| `b` | Bottom of page |
| `p` | Separate page |
| `!` | Override LaTeX rules |
| `H` | Exactly here (requires `float` package) |

**Common combinations:**
- `[h]` - Try here
- `[ht]` - Here or top
- `[htbp]` - Here, top, bottom, or separate page
- `[H]` - Force exactly here

### Figure Components

```latex
\centering              % Center the image
\includegraphics{...}   % The image
\caption{...}           % Caption (auto-numbered)
\label{fig:...}         % For cross-referencing
```

### Referencing Figures

```latex
As shown in Figure~\ref{fig:mylabel}...
See Figure~\ref{fig:mylabel} on page~\pageref{fig:mylabel}.
```

## Image Path Configuration

### Setting Image Directory

```latex
\usepackage{graphicx}
\graphicspath{{images/}{figures/}}
```

Now you can use:
```latex
\includegraphics{logo.png}  % Looks in images/ and figures/
```

Instead of:
```latex
\includegraphics{images/logo.png}
```

## Multiple Images

### Side-by-Side Images

```latex
\begin{figure}[h]
    \centering
    \begin{minipage}{0.45\textwidth}
        \centering
        \includegraphics[width=\textwidth]{image1.png}
        \caption{First image}
        \label{fig:img1}
    \end{minipage}
    \hfill
    \begin{minipage}{0.45\textwidth}
        \centering
        \includegraphics[width=\textwidth]{image2.png}
        \caption{Second image}
        \label{fig:img2}
    \end{minipage}
\end{figure}
```

### Using subfigure Package

```latex
\usepackage{subcaption}

\begin{figure}[h]
    \centering
    \begin{subfigure}{0.45\textwidth}
        \includegraphics[width=\textwidth]{image1.png}
        \caption{First subfigure}
        \label{fig:sub1}
    \end{subfigure}
    \hfill
    \begin{subfigure}{0.45\textwidth}
        \includegraphics[width=\textwidth]{image2.png}
        \caption{Second subfigure}
        \label{fig:sub2}
    \end{subfigure}
    \caption{Main caption for both images}
    \label{fig:main}
\end{figure}
```

Reference: `Figure~\ref{fig:sub1}` or `Figure~\ref{fig:main}`

## Wrapping Text Around Images

### Using wrapfig Package

```latex
\usepackage{wrapfig}

\begin{wrapfigure}{r}{0.4\textwidth}
    \centering
    \includegraphics[width=0.38\textwidth]{image.png}
    \caption{Wrapped image}
\end{wrapfigure}

Text flows around the image on the left side...
```

**Position options:**
- `r` - Right side
- `l` - Left side
- `i` - Inside (for two-sided documents)
- `o` - Outside (for two-sided documents)

## Image Borders and Frames

### Simple Frame

```latex
\fbox{\includegraphics[width=5cm]{image.png}}
```

### Custom Frame

```latex
\usepackage{xcolor}

\fcolorbox{blue}{white}{%
    \includegraphics[width=5cm]{image.png}
}
```

### Using tcolorbox

```latex
\usepackage{tcolorbox}

\begin{tcolorbox}[colback=white, colframe=blue]
    \includegraphics[width=\textwidth]{image.png}
\end{tcolorbox}
```

## List of Figures

### Generating List

```latex
\listoffigures
```

Place after table of contents:
```latex
\tableofcontents
\listoffigures
\newpage
```

### Custom Caption for List

```latex
\caption[Short caption for list]{Long detailed caption for figure}
```

## Complete Example

```latex
\documentclass[11pt, a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{graphicx}
\usepackage{subcaption}
\usepackage{wrapfig}

% Set image path
\graphicspath{{images/}}

\title{Image Demonstration}
\author{John Doe}
\date{\today}

\begin{document}

\maketitle
\tableofcontents
\listoffigures
\newpage

\section{Single Images}

\begin{figure}[h]
    \centering
    \includegraphics[width=0.6\textwidth]{example.png}
    \caption{A single centered image}
    \label{fig:single}
\end{figure}

As shown in Figure~\ref{fig:single}, the image is centered.

\section{Multiple Images}

\begin{figure}[h]
    \centering
    \begin{subfigure}{0.45\textwidth}
        \includegraphics[width=\textwidth]{image1.png}
        \caption{First image}
        \label{fig:first}
    \end{subfigure}
    \hfill
    \begin{subfigure}{0.45\textwidth}
        \includegraphics[width=\textwidth]{image2.png}
        \caption{Second image}
        \label{fig:second}
    \end{subfigure}
    \caption{Two images side by side}
    \label{fig:both}
\end{figure}

Figures~\ref{fig:first} and~\ref{fig:second} show different aspects.

\section{Wrapped Images}

\begin{wrapfigure}{r}{0.4\textwidth}
    \centering
    \includegraphics[width=0.38\textwidth]{small.png}
    \caption{Wrapped image}
    \label{fig:wrap}
\end{wrapfigure}

This text flows around the image on the right. Lorem ipsum dolor sit amet, 
consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et 
dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation.

\section{Rotated Image}

\begin{figure}[h]
    \centering
    \includegraphics[width=0.5\textwidth, angle=90]{landscape.png}
    \caption{Rotated 90 degrees}
\end{figure}

\end{document}
```

## Best Practices

1. **Use Vector Graphics When Possible:**
   - PDF for diagrams and charts
   - PNG/JPG for photos

2. **Optimize Image Size:**
   - Don't use huge images if displaying small
   - Compress images before including

3. **Consistent Sizing:**
   - Use relative sizes (`0.5\textwidth`)
   - Maintain aspect ratios

4. **Descriptive Captions:**
   - Explain what the image shows
   - Include relevant details

5. **Always Label Figures:**
   - Use consistent naming: `fig:description`
   - Makes referencing easy

6. **Image Resolution:**
   - 300 DPI for print
   - 72-96 DPI for digital/screen

## Practice Exercises

### Exercise 1: Basic Figure
Create a document with:
- One centered image
- Caption and label
- Reference it in text

### Exercise 2: Multiple Images
Create a document with:
- Two images side by side
- Individual captions
- Main caption
- Reference both in text

### Exercise 3: Wrapped Image
Create a document with:
- Image wrapped by text
- At least 2 paragraphs of text
- Proper caption

## Common Issues

### Issue 1: Image Not Found
**Problem:** `File 'image.png' not found`
**Solutions:**
- Check filename spelling
- Verify file is in correct directory
- Use `\graphicspath{{images/}}`

### Issue 2: Image Too Large
**Problem:** Image extends beyond page
**Solution:** Use relative sizing: `width=0.8\textwidth`

### Issue 3: Image in Wrong Place
**Problem:** Figure appears on different page
**Solutions:**
- Use `[h!]` or `[H]` placement
- Check if image is too large for current page
- Use `\clearpage` to force placement

### Issue 4: Poor Quality
**Problem:** Image looks blurry
**Solutions:**
- Use higher resolution image
- Use vector format (PDF) for diagrams
- Don't scale up small images

## Key Takeaways

- `\usepackage{graphicx}` for image support
- `\includegraphics[options]{filename}` to include images
- Use `figure` environment for captions and positioning
- `\caption{}` and `\label{}` for referencing
- `\ref{}` to reference figures in text
- `\graphicspath{{dir/}}` to set image directory
- Use relative sizing: `width=0.5\textwidth`
- `subcaption` package for multiple images
- `wrapfig` for text wrapping
- `\listoffigures` for list of figures

## Next Steps

In Chapter 11, you'll learn about:
- TikZ basics
- Drawing shapes
- Positioning elements
- Creating diagrams

---

**Continue to:** [Chapter 11: TikZ Basics](chapter_11_tikz.md)
