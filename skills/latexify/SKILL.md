---
name: latexify
description: Convert images of handwritten notes (PNG, JPG, PDF) into LaTeX source code and compiled PDF output
invocation: user
model: inherit
argument-hint: "[-h] [-t] [-o <output>] [file1 file2 ...]"
allowed-tools:
  - Read
  - Write
  - Bash
  - AskUserQuestion
---

# Latexify

Convert images of handwritten notes into LaTeX documents.

## Step 0: Parse Arguments

Check the provided arguments for flags:

- `-h`: Print the following help text and stop:

```
Usage: /latexify [-h] [-t] [-o <output>] [file1 file2 ...]

Convert images of handwritten notes into LaTeX source and compiled PDF.

Arguments:
  file1, file2, ...   Image files (.png, .jpg, .jpeg, .pdf) to convert.
                       If omitted, you will be prompted to provide files.

Options:
  -h                   Show this help message and exit
  -t, --tex-only       Generate the .tex file only; skip PDF compilation
  -o <output>          Set the output base name (without extension).
                       Default: derived from the first input filename.

Examples:
  /latexify notes.png
  /latexify page1.jpg page2.jpg -o combined_notes
  /latexify scan.pdf -t
  /latexify                         (will prompt for files)
```

- `-t` or `--tex-only`: Set tex-only mode (skip PDF compilation).
- `-o <output>`: Use `<output>` as the base name for output files.

## Step 1: Gather Input Files

If no file arguments were provided (after parsing flags), use AskUserQuestion to ask the user to provide the image file path(s) they want to convert.

Validate that each file exists and is a supported format (.png, .jpg, .jpeg, .pdf). If any file is missing or unsupported, report the error and stop.

## Step 2: Read the Images

Use the Read tool to read each input file. For PDF files with multiple pages, read all pages (use the `pages` parameter if needed for large PDFs — read in batches of 20 pages).

Carefully examine all handwritten content: text, equations, diagrams, mathematical notation, tables, and any other written elements.

## Step 3: Generate LaTeX Code

Create a complete, compilable LaTeX document that faithfully reproduces the handwritten content:

- Use `\documentclass{article}` with appropriate packages (`amsmath`, `amssymb`, `amsfonts`, `geometry`, `graphicx`, etc.)
- Preserve the logical structure and ordering of the original notes
- Use appropriate LaTeX environments: `equation`/`align` for numbered equations, `$...$` or `\[...\]` for inline/display math
- Reproduce text content with proper sectioning and formatting
- If multiple input files or pages are provided, combine them into a single coherent document in the order given
- Prioritize accuracy of mathematical notation — get every symbol, subscript, superscript, and operator right
- If something is ambiguous or illegible, make your best interpretation and add a LaTeX comment noting the ambiguity

## Step 4: Write the .tex File

Determine the output base name:
- If `-o <output>` was specified, use that
- Otherwise, derive from the first input filename (e.g., `notes.png` → `notes.tex`)

Write the LaTeX source to `<basename>.tex` in the current working directory.

## Step 5: Compile to PDF (unless --tex-only)

If `-t`/`--tex-only` was NOT set:

1. Run `pdflatex -interaction=nonstopmode <basename>.tex` via Bash (run twice to resolve cross-references)
2. If compilation fails, read the log, fix the LaTeX errors, and retry
3. Clean up auxiliary files (.aux, .log, .out) after successful compilation
4. Confirm that `<basename>.pdf` was created

## Step 6: Report Results

Tell the user:
- The path to the generated `.tex` file
- The path to the generated `.pdf` file (if compiled)
- Any ambiguities or uncertainties encountered during transcription
- A brief summary of what was converted (e.g., "3 pages of notes with 12 equations")
