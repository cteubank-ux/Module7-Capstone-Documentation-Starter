# TRON Capstone — Independent Code Defense Notes

**Project:** TRON: Welcome to the Grid  
**Repository:** https://github.com/cteubank-ux/Module7-Capstone-Documentation-Starter  
**Published Website:** https://cteubank-ux.github.io/Module7-Capstone-Documentation-Starter/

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

**Code example to add:** The responsive media query in `style.css` that fixed the film poster and vehicle-description overlap.

### What I will explain

- What the layout problem was.
- What I observed at 200% browser zoom.
- Why I changed the responsive grid and card layout.
- How I retested the layout.
- How the change improved readability and usability.

## Recording Checklist

- [ ] Show the relevant HTML code.
- [ ] Explain the semantic structure and navigation decision.
- [ ] Show the responsive CSS code.
- [ ] Explain the layout problem and repair.
- [ ] Describe the testing evidence and results.
- [ ] Keep the recording between 3 and 5 minutes.
- [ ] Use my own words rather than reading an AI-written script.
- [ ] Upload the recording and copy its URL.
- [ ] Add the recording URL to the final capstone PDF.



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
