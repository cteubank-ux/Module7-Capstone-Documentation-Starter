# TRON Capstone — Independent Code Defense Notes

**Project:** TRON: Welcome to the Grid  
**Repository:** https://github.com/cteubank-ux/Module7-Capstone-Documentation-Starter  
**Published Website:** https://cteubank-ux.github.io/Capstone/

## Decision 1: Semantic HTML and Navigation

### Code example

```html
<header id="top">
    <div class="container">
        <img src="Images/Tron-Logo.jpg"
             alt="Tron Logo"
             class="logo"
             width="200"
             height="100">

        <h1>Welcome to the Grid</h1>

        <nav>
            <a href="index.html" class="tron-button">Home</a>
            <a href="films.html" class="tron-button">The Films</a>
            <a href="explore.html" class="tron-button">Explore the Grid</a>
        </nav>
    </div>
</header>
```

### Important decisions

- Used the `<header>` element for the introductory content.
- Used the `<nav>` element to identify the main navigation area.
- Used anchor (`<a>`) elements because the controls navigate to separate pages.
- Gave each link a descriptive label.
- Added alternative text to the TRON logo.

### What I will explain

1. The goal was to create consistent navigation across the three pages.
2. Semantic HTML helps browsers and assistive technologies understand the page structure.
3. Anchor elements provide functional page navigation and keyboard access.
4. I tested the navigation links and checked that they could be reached and activated using the keyboard.
5. The result is a consistent navigation area that visitors can use to move between the pages.


## Decision 2: Responsive Design and CSS

### Code example

```css
@media (max-width: 1100px) {
    .films-grid,
    .films-grid.vehicles-grid,
    .films-grid.characters-grid {
        grid-template-columns: minmax(0, 1fr);
    }

    .films-grid .film-content {
        flex-direction: column;
        align-items: center;
    }

    .films-grid .film-poster {
        width: 100%;
        max-width: 180px;
        box-sizing: border-box;
    }

    .films-grid .film-content p {
        width: 100%;
        box-sizing: border-box;
        text-align: center;
    }
}
```

### Important decisions

- Used a media query to change the layout at narrower viewport widths.
- Changed the film, vehicle, and character grids to a single column.
- Stacked each film poster and its description vertically.
- Limited poster width to 180px so images remain a manageable size.
- Centered the posters and descriptions for a consistent layout.
- Used `box-sizing: border-box` to keep the declared widths within their available space.

### What I will explain

1. At 200% browser zoom, I found that film posters and vehicle descriptions overlapped.
2. The original multi-column layout did not have enough room at the narrower effective viewport width.
3. I used a media query to switch the grids to one column and stack the content vertically.
4. I retested the layout at 200% zoom.
5. The overlap was corrected, and the posters and descriptions became easier to read.

### Testing evidence

- Before: Film posters and vehicle descriptions overlapped at 200% zoom.
- Repair: Updated the responsive CSS to use a single-column layout.
- After: Retested and confirmed the overlap was corrected.


### Coding used before finding final fix 

```css
@media (max-width: 900px) {
    .films-grid,
    .vehicles-grid,
    .characters-grid {
        grid-template-columns: 1fr;
    }

    .film-content {
        flex-wrap: wrap;
    }

    .films-grid .film-poster,
    .vehicles-grid .film-poster {
        width: min(100%, 180px);
    }
}
```

### Why this was used 

1. Stack the cards into one column when the available viewport gets narrow.
2. Allow poster and text content to wrap instead of overlap.
3. Keep posters from exceeding their available space.


```css
@media (max-width: 900px) {
    .films-grid .film-content {
        flex-direction: column;
        align-items: center;
    }

    .films-grid .film-poster {
        width: 100%;
        max-width: 180px;
        box-sizing: border-box;
    }

    .films-grid .film-content p {
        width: 100%;
        box-sizing: border-box;
        text-align: center;
    }
}
```
### Why this was used 

1. Posters move above their descriptions.
2. Descriptions get the full available width.
3. Posters cannot exceed 180px.

### Final fix

Removed:

```css
@media (max-width: 900px) {
    .films-grid,
    .vehicles-grid,
    .characters-grid {
        grid-template-columns: 1fr;
    }

    .film-content {
        flex-wrap: wrap;
    }

    .films-grid .film-poster,
    .vehicles-grid .film-poster {
        width: min(100%, 180px);
    }
}

@media (max-width: 900px) {
    .films-grid .film-content {
        flex-direction: column;
        align-items: center;
    }

    .films-grid .film-poster {
        width: 100%;
        max-width: 180px;
        box-sizing: border-box;
    }

    .films-grid .film-content p {
        width: 100%;
        box-sizing: border-box;
        text-align: center;
    }
}

@media (max-width: 950px) {
    .films-grid,
    .vehicles-grid,
    .characters-grid {
        grid-template-columns: 1fr;
    }

    .films-grid .film-content,
    .vehicles-grid .film-content,
    .characters-grid .film-content {
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    .films-grid .film-poster,
    .vehicles-grid .film-poster,
    .characters-grid .film-poster {
        width: 100%;
        max-width: 180px;
        box-sizing: border-box;
        margin: 0 auto;
    }

    .films-grid .film-content p,
    .vehicles-grid .film-content p,
    .characters-grid .film-content p {
        width: 100%;
        box-sizing: border-box;
        text-align: center;
    }
}
```

Replaced with final coding at top of Decision 2

### Why was this done

Had three overlapping responsive media queries, and the last one used a 950px breakpoint. At 200% browser zoom, the CSS viewport was still slightly wider than 950px, so the three-column layout stayed active. Coding was changed to not stick to a three column viewpoint at 200% zoom. 


### Video

<video controls src="Capstone Code Defense.mp4" title="Title"></video>