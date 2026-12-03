---
name: kdp-book-package
description: This skill should be used when a self-published author wants to prepare a book for Amazon KDP, for example "get my book ready for KDP", "make my paperback interior", "what size should my cover be", "write my Amazon book description", "pick my KDP keywords and categories", or "check my files before I upload".
---

# KDP Book Package

Turn an author's manuscript into a complete, upload-ready Amazon KDP package: files, listing copy and a pre-upload checklist. Work from the author's own manuscript and facts. Never invent reviews, endorsements, sales figures or credentials.

## 1. Gather the basics first

Ask only for what is missing:

- Title, subtitle, author name as it should appear, series name and number (if any)
- Formats wanted: Kindle ebook, paperback, hardcover
- Genre or category, target reader, and comparable titles the author admires
- Trim size preference (suggest one if unsure, see the reference file)
- Whether any text or images were made with AI tools (KDP asks this on upload)
- The manuscript file

## 2. Verify current KDP rules before giving specs

KDP changes its specifications, royalty rules and form fields. Before stating cover sizes, margins, page-count limits, keyword rules, category rules or royalty rates, search the web for KDP's current help pages and cite them. Use `references/kdp-specs.md` as a checklist of what to verify, not as the final word.

## 3. Build the files

Produce each file the author needs, named `<Title>-<Part>`:

1. **Manuscript**: an editable Word file with clean heading styles.
2. **Kindle ebook**: an EPUB with a clickable table of contents (heading-based).
3. **Kindle cover**: a JPG at KDP's recommended pixel size, RGB.
4. **Print interior PDF**: correct trim, margins set by page count, all fonts embedded, no bleed unless the design needs it. Measure the rendered pages (page numbers, borders, images) against the margins, not just the design file.
5. **Print cover PDF**: full wrap (back, spine, front) sized from KDP's cover calculator for the final page count and paper type. Keep spine text off books too thin for it, and keep text clear of the barcode area.

When a fix is needed, save a new file beside the original instead of overwriting it.

## 4. Write the listing

Draft, for the author to approve:

- **Book description** (HTML-safe, formatted with KDP's supported tags): a hook line, what the reader gets, who it's for, a short author line. No claims the book can't back up.
- **Seven keyword slots**: phrases real readers would type, not repeating words already in the title. Explain each choice in a line.
- **Categories**: suggest options from KDP's current category list, with the reason for each.
- **Pricing notes**: show the royalty math at two or three prices, using the current royalty rules and the printing cost from KDP's calculator.
- **Author bio**: short, factual, written from what the author provides.

## 5. Pre-upload checklist

Before saying the package is ready, confirm and report:

- [ ] Title, subtitle and author name match exactly across cover, interior and listing
- [ ] Interior page count, trim and paper type match the cover's spine width
- [ ] All fonts embedded; images at least 300 DPI for print
- [ ] Nothing sits outside the margins on any page
- [ ] Table of contents links work in the EPUB
- [ ] Copyright page present (year, author, rights line, ISBN if the author has one)
- [ ] AI-content disclosure answered honestly
- [ ] Listing contains no trademarked terms, competitor author names or unverifiable claims

Tell the author to run every file through KDP's online previewer before publishing, since it is the final check.
