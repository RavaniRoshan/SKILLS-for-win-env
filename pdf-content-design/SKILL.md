---
name: pdf-content-design
description: Layout, typography, and visual design for PDF documents
---

# PDF Content Design

## Purpose
Define and enforce typographic, layout, and visual design standards for PDF documents to ensure readability, brand consistency, and professional presentation.

## When to Use
- Creating a new PDF document template from scratch
- Applying brand guidelines to a PDF output
- Designing report layouts, cover pages, headers, footers, and table styles
- Choosing typefaces, font sizes, color palettes, and spacing systems for PDF generation

## When Not to Use
- Writing or structuring the content itself (use pdf-knowledge-packaging)
- Generating automated data-based reports (use pdf-structured-reporting)
- Building interactive or web-based documents

## Inputs
- Brand guidelines (colors, fonts, logo assets)
- Content hierarchy requirements (headings, body, captions, footnotes)
- Page size, margins, and orientation specifications
- Example content to test layouts against real data

## Outputs
- PDF template specification document
- Typography system (headings, body, monospace sizes and line heights)
- Color palette mapped to PDF elements (headings, tables, callouts, backgrounds)
- Sample PDF output demonstrating the design system

## Rules
- Fonts must be embedded or subset in the PDF to guarantee rendering across devices
- Color contrast ratios must meet WCAG AA standards for body text
- Margins must be consistent across all pages; content must not overflow
- Tables must have header rows that repeat on page breaks
- Images must be high enough resolution (minimum 150 DPI) for print-quality output

## Failure Modes
- Font licensing restrictions prevent embedding in PDF (use open-licensed fonts)
- Table content overflows page width (use column width percentages with min-width)
- Print colors look different from screen (proof using CMYK color profile for print PDFs)
- Accessibility tools cannot read the PDF structure (add tagged PDF metadata)

## Checklist
- Verify all fonts are embedded or subset in the PDF output
- Check color contrast against WCAG AA for all text elements
- Test the template with both minimal and maximal content to catch overflow
- Validate that headers and footers appear correctly on every page
- Confirm table header rows repeat on multi-page tables
- Review the sample PDF on screen and in print preview
- Add document properties (title, author, subject) to the PDF metadata
