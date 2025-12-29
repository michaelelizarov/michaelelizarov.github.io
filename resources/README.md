# Resources Directory

This directory contains the learning materials referenced on the Students Learning Area page.

## Required Files

Place your existing resource files in this directory with these exact names:

```
resources/
├── Cyber Bookmarks.html
├── Cyber Dictionary.md
├── Cyber Trivia.html
├── Cyber Summaries.html
├── Cyber Methodology Cyber Kill Chain.html
├── Cyber Methodology MITRE ATT&CK.html
├── Mr. Robot CTF Challenge.html
└── Splunk BOTSv1 CTF Challenge.html
```

## File Naming

**Important**: Keep the original filenames with spaces. Jekyll and GitHub Pages handle files with spaces correctly. The URLs will be automatically encoded (spaces become `%20`).

## Adding New Resources

To add a new resource:

1. **Add the file** to this `resources/` directory

2. **Update `students.html`** with a new card:
   ```html
   <a href="{{ '/resources/Your New Resource.html' | relative_url }}" class="resource-card card-newresource">
       <div class="resource-icon">
           <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
               <!-- Your icon SVG path here -->
           </svg>
       </div>
       <h3>Resource Title</h3>
       <p>Resource description here.</p>
   </a>
   ```

3. **Add CSS styling** in `assets/css/style.css`:
   ```css
   .card-newresource::before { background-color: #yourcolor; }
   .card-newresource:hover .resource-icon { color: #yourcolor; }
   ```

## File Formats

You can use either:
- **HTML files** (`.html`) - For formatted content with styling
- **Markdown files** (`.md`) - Jekyll will automatically convert to HTML

## Images and Assets

If your resource files reference images or other assets:

1. Create subdirectories as needed:
   ```
   resources/
   ├── images/
   ├── files/
   └── data/
   ```

2. Use relative paths in your resource files:
   ```html
   <img src="images/diagram.png" alt="Diagram">
   ```

## Testing

After adding resources:

1. **Test locally**:
   ```bash
   bundle exec jekyll serve
   ```

2. **Navigate to**: http://localhost:4000/students

3. **Click each card** to verify links work

4. **Check that** each resource displays correctly

## Troubleshooting

### Link doesn't work
- Verify filename matches exactly (including spaces and capitalization)
- Check file is in the `resources/` directory
- Ensure file extension is correct (.html or .md)

### Resource displays but styling is broken
- For HTML files: ensure they have proper HTML structure
- For Markdown files: Jekyll automatically applies site styling

### Images in resources don't load
- Check image paths are relative to the resource file
- Verify images exist in the correct location
- Use forward slashes `/` in paths, not backslashes

## Notes

- Keep resources organized and well-documented
- Update this README when adding new resource types
- Consider creating an index.html in this directory for direct access
- Regular maintenance: check for broken links and outdated content