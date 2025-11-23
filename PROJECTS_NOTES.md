# Projects Notes

## Projects Currently Displayed
All projects with available images are included in the portfolio:

1. ✅ **USTART** - UI/UX Design (Figma)
2. ✅ **OUR PODCAST** - UI/UX Design (Figma)
3. ✅ **PEACEPAGES** - UI/UX Design (Figma)
4. ✅ **READY REMEDY** - UI/UX Design (Figma)
5. ✅ **MRITYUNJAYA TSHIRT** - Graphic Design (Canva)
6. ✅ **SCIMAT TSHIRT** - Graphic Design (Canva)
7. ✅ **TFW POSTER** - Graphic Design (Canva)

## Projects from Figmaz.txt (Not Yet Added - Missing Images)

The following projects are listed in `Projects/Figmaz.txt` but don't have corresponding images in `assets/projects/`:

1. ⚠️ **MAD FIGMA** - No image available
   - Link: https://www.figma.com/design/younr0zwTbZXxbzRFwxjCx/MAD-figma?node-id=0-1&t=Dkz0PcEYUtcyaQLt-1

2. ⚠️ **PORTFOLIO** - No image available
   - Link: https://www.figma.com/design/TsGktugTOwq8MUEOKmq9ms/Untitled?m=auto&t=r9unEKa9gCPJgmwB-1

## To Add Missing Projects

1. Export thumbnail images from Figma/Canva
2. Save them in `assets/projects/` folder with appropriate names:
   - `MAD FIGMA.png`
   - `PORTFOLIO.png`
3. Add project cards in `index.html` following the existing pattern in the projects section

## Project Card Template

```html
<div class="project-card">
  <div class="project-image-wrapper">
    <img src="assets/projects/PROJECT_NAME.png" alt="Project Name" class="project-image" loading="lazy" width="400" height="300">
    <div class="project-overlay">
      <a href="PROJECT_LINK" target="_blank" rel="noopener noreferrer" class="project-link">View on Figma</a>
    </div>
  </div>
  <h3 class="project-name">PROJECT NAME</h3>
  <p class="project-type">UI/UX Design</p>
</div>
```

