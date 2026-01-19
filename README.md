# Documentary Funding Opportunities Database

A simple, filterable database of documentary funding opportunities that can be embedded in Squarespace.

## Files in This Project

- **index.html** - The main page with the filterable interface
- **opportunities.json** - Your database of funding opportunities (edit this to add/remove opportunities)
- **README.md** - This instruction file

---

## How to Edit the JSON File (Adding/Removing Opportunities)

The `opportunities.json` file contains all your funding opportunities. You can edit it with any text editor (Notepad on Windows, TextEdit on Mac, or download a free editor like [VS Code](https://code.visualstudio.com/)).

### Basic Structure

Each opportunity looks like this:

```json
{
  "name": "Sundance Documentary Fund",
  "organization": "Sundance Institute",
  "deadline": "2026-04-15",
  "amount": "$50,000 - $75,000",
  "type": "Grant",
  "eligibility": "International documentary filmmakers at any stage of production",
  "link": "https://www.sundance.org/programs/documentary-fund"
}
```

### Field Explanations

- **name**: The name of the funding opportunity (text)
- **organization**: Who offers this funding (text)
- **deadline**: Deadline in YYYY-MM-DD format (e.g., 2026-04-15 for April 15, 2026)
- **amount**: Funding amount (can be a range, single number, or description)
- **type**: Must be one of: "Grant", "Fellowship", or "Lab"
- **eligibility**: Who can apply (text description)
- **link**: Website URL (must start with http:// or https://)

### To Add a New Opportunity

1. Open `opportunities.json` in a text editor
2. Find the last opportunity entry (before the closing `]`)
3. Add a comma after the closing `}` of the last entry
4. Copy and paste this template:

```json
  {
    "name": "NAME HERE",
    "organization": "ORGANIZATION HERE",
    "deadline": "2026-MM-DD",
    "amount": "AMOUNT HERE",
    "type": "Grant",
    "eligibility": "ELIGIBILITY DESCRIPTION",
    "link": "https://website.com"
  }
```

5. Fill in your information
6. Save the file

### To Remove an Opportunity

1. Open `opportunities.json`
2. Find the opportunity you want to remove (the entire block in `{ }`)
3. Delete the entire block INCLUDING the comma after it
4. Save the file

### Important JSON Rules

- Keep all text in "double quotes"
- Separate entries with commas (but NO comma after the last entry)
- Dates must be in YYYY-MM-DD format
- Type must be exactly "Grant", "Fellowship", or "Lab" (capitalized)
- The file must start with `[` and end with `]`

### Common Mistakes to Avoid

❌ Forgetting the comma between entries
❌ Adding a comma after the last entry
❌ Using 'single quotes' instead of "double quotes"
❌ Wrong date format (use 2026-04-15, not 04/15/2026)
❌ Misspelling the type field

---

## How to Test Your Database Locally

1. Open the `documentary-funding-db` folder
2. Double-click `index.html` - it will open in your web browser
3. Test the filters and make sure everything works
4. If you see an error, check your JSON file for typos

---

## How to Embed in Squarespace

### Option 1: Upload Both Files (Recommended)

1. **Upload your files to Squarespace:**
   - Log into Squarespace
   - Go to Pages → Not Linked
   - Click the `+` button → File
   - Upload `index.html`
   - Upload `opportunities.json`
   - After uploading, click each file and copy its URL (should look like: `/s/index.html` and `/s/opportunities.json`)

2. **Create a Code Block on your page:**
   - Go to the page where you want the database
   - Add a new block → Code
   - Paste this code:

```html
<iframe src="/s/index.html" width="100%" height="800px" frameborder="0" style="border: none; min-height: 800px;"></iframe>
```

3. **Adjust the iframe:**
   - Change `800px` to make it taller or shorter as needed
   - Save and preview your page

### Option 2: Use a Single HTML File (All-in-One)

If you have trouble with Option 1, I can create a version where the data is embedded directly in the HTML file. This means you'd edit the HTML file to update opportunities, but it's simpler to upload.

**To request this option:** Let me know and I'll create an `index-standalone.html` file with the data built-in.

---

## Updating Your Database After It's Live

1. Edit `opportunities.json` on your computer
2. Test it by opening `index.html` in your browser
3. Log into Squarespace
4. Go to Pages → Not Linked
5. Click on `opportunities.json`
6. Delete the old version
7. Upload your new `opportunities.json` file
8. Your live page will automatically update!

---

## Customization Tips

### Changing Colors

Open `index.html` in a text editor and find the `<style>` section. Look for these color codes:

- **Primary blue**: `#3498db` (buttons and links)
- **Red deadline text**: `#e74c3c`
- **Purple for fellowships**: `#9b59b6`
- **Background**: `#f5f5f5`

Change these to your preferred colors (use a [color picker tool](https://htmlcolorcodes.com/color-picker/)).

### Adjusting the Size

In the Squarespace embed code, change `height="800px"` to make it taller or shorter.

---

## Troubleshooting

**Problem: "Error loading opportunities" message**
- Make sure both `index.html` and `opportunities.json` are uploaded to Squarespace
- Check that the file names are exactly correct (lowercase, no extra spaces)

**Problem: Page is blank**
- Open `opportunities.json` and check for typos (missing quotes, commas, brackets)
- Use a [JSON validator](https://jsonlint.com/) to check your JSON file

**Problem: Filters don't work**
- Make sure the "type" field in your JSON exactly matches "Grant", "Fellowship", or "Lab"
- Check that dates are in YYYY-MM-DD format

**Problem: The page doesn't fit in Squarespace**
- Adjust the iframe height in the embed code
- Try adding `style="min-height: 1000px;"` to make it expand automatically

---

## Need Help?

If you run into issues:
1. Double-check your JSON file with [JSONLint](https://jsonlint.com/)
2. Test the files locally by opening `index.html` in your browser
3. Make sure both files are uploaded to Squarespace and accessible

---

## Example: Adding Your First Custom Opportunity

Let's say you want to add "DocMaker Grant" from "Film Foundation":

1. Open `opportunities.json`
2. Go to the bottom, after the last entry's `}`
3. Add a comma and this block:

```json
  ,
  {
    "name": "DocMaker Grant",
    "organization": "Film Foundation",
    "deadline": "2026-10-01",
    "amount": "$15,000",
    "type": "Grant",
    "eligibility": "Emerging filmmakers worldwide",
    "link": "https://filmfoundation.org/docmaker"
  }
```

4. Save the file
5. Open `index.html` in your browser to test
6. Upload the new `opportunities.json` to Squarespace

That's it! Your new opportunity will appear in the database.
