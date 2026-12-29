# Must Have Advance for Workplace AI: Documentation Standards

![Documentation Standards](images/ai-article-thumbnail-advance-0.png)

## Summary

Documentation standards give AI-facing work, consistent context, format and readability. This article will go over hierarchy, lists, links, YAML frontmatter, orientation, governance, knowledge, and operation. All provides standard formatting a project and AI can benefit and adopt.

## Index

- [1. Markdown files](#1-markdown-files)
  - [Simple syntax](#simple-syntax)
  - [Common format](#common-format)
    - [Token efficient](#token-efficient)
    - [Predictability](#predictability)
  - [Hierarchy and structure](#hierarchy-and-structure)
  - [Document and header linking](#document-and-header-linking)
  - [Example of Essential Markdown Syntax](#example-of-essential-markdown-syntax)
- [2. YAML frontmatter](#2-yaml-frontmatter)
  - [Purpose](#purpose)
  - [Basic formatting](#basic-formatting)
  - [Scalability with AI](#scalability-with-ai)
- [3. Types of files](#3-types-of-files)
  - [Orientation](#orientation)
  - [Governance](#governance)
  - [Knowledge](#knowledge)
  - [Operation](#operation)

## 1. Markdown files

![Syntax, hierarchy, and links](images/ai-article-thumbnail-advance-1.png)

My prior Article [Beginners Guide to Prompt Engineering](../article-1/beginners_guide_prompt_engineering.md) introduced Markdown as a basic prompt design element. Here it takes on a larger role: Markdown is the standard syntax for AI-facing documentation. It is effectively a **dual-use audience** format: equally easy for a person to read and edit, and for an AI to parse.

### Simple syntax 

Markdown is basically plain text with a handful of symbols. There are no proprietary editors, or complex code process. A person opens the file and understands it; an AI ingests the same file and understands it. That dual-use audience quality is what makes it a natural container for documentation or instructions.

### Common format

AI models are trained on vast quantities of text, and a great deal of that text (READMEs, documentation sites, wikis, and code comments) is written in Markdown. Effectively, Markdown functions as a *native* syntax for AI: a familiar dialect it doesn't need explained. Two benefits follow:

#### Token efficient

Markdown encodes hierarchy in a handful of characters. A `#` says "this is a top-level heading" in a single token; a bullet marker can indicate "a set". Structure costs almost nothing.

#### Predictability

Fixed syntax means a predictable structure an AI can easily parse, matching the writer's intent without adding complex coding syntax that can cause AI to drift toward a more technical domain. There are no interpretation gaps between what a document *looks like* to a person and what it *means* to an AI model.

### Hierarchy and structure

Headers (`#`, `##`) create natural hierarchy; bullet points (`- `) and ordered lists (`1. `) express sets and sequences; code blocks (```` ``` ````) fence off verbatim content, with inline code (`` ` ``) marking useful references inside a sentence or paragraph.

### Document and header linking

Markdown links work in two directions: *within* a file (in-document headers, `[Linked Header](#header)`) and across files (`[external_document](path/external_document.md)`). Internal links let an AI navigate a document's own structure without needing the content described. Cross-file links knit separate documents into one navigable body of knowledge. This is especially useful when building complex instructions or workflows: an AI can use existing links to move naturally through related material and isolate the relevant section, rather than reading hundreds of documents to guess what applies.

### Example of Essential Markdown Syntax:

````markdown
# Header

## Sub-header

[Linked Header](#header)

- Bullet point

1. Number list

**bold**

*italic*

`In-line code block`

```markdown
Code block
```

horizontal separator
---

````

### To summarize

Markdown is a syntax where structure and format costs almost nothing. Hierarchy lives in a few characters, it is readable by anyone and AI alike, and links turn scattered files into a single navigable body of knowledge. Everything else in this article builds on this foundation.

## 2. YAML frontmatter

![Metadata, nesting, and continuity](images/ai-article-thumbnail-advance-2.png)

What is YAML frontmatter? It is a small structured metadata block at the top of a Markdown file, set between two --- delimiters, containing a short list of labels written in YAML, a simple format of `key: value` pairs. As a convention, **YAML frontmatter** has become the standard way to attach machine-readable metadata to a Markdown document.

**Example of Frontmatter**:

````markdown
---
title: "Markdown standard"
description: "Landing README, directory-index README, and the minimum frontmatter for a kit document. Purpose stays in ARCHITECTURE.md."
version: "1.1.0"
status: current
doc_type: rule
related:
  - path: RULES.md
  - path: rules/directory-index.md
  - path: rules/contracts.md
last_updated: "2026-11-01"
---

# Markdown standard
````

*Everything between the two `---` markers is YAML syntax (metadata), and everything below is regular Markdown syntax (content).*

### Purpose

Frontmatter gives each file machine-readable data before the Markdown content. Two basic use cases.

- **Fundamentals**: store document metadata, such as title, author, date, version, and description. Any person or AI-assistant can determine what a file is, its status, and how it relates to other files before engaging with its content.
- **Organization**: give sorting, filtering, navigation, and search a consistent data layer to work from, whether the tool is a static site generator, a documentation tool, or a note-taking app.

### Basic formatting

Similar to Markdown syntax, YAML frontmatter is deliberately simple (see **Example of Frontmatter** above). The rules worth knowing are few.

- **Data pair**: a label followed by a colon and a value (`key: "value"`). Values may be quoted or left plain for data types; both are valid, and what matters is staying consistent within a project.
- **Nested data**: values can sit under their label in a list, one entry per line. The `related:` entries in the example above are a single list of three paths.
- **Whitespace**: YAML is strict about indentation. Nested values align under their label with spaces, never tabs, and a misplaced space breaks the whole block. When a frontmatter block errors, check indentation first.
- **Consistency**: syntax such as keys, values, and labels that remain consistent from file to file become reliable data points.

### Scalability with AI

In AI-assisted work, frontmatter does more than sort.

- **Metadata**: AI can read the labels to know a file's type, status, and recency before reading the file itself.
- **Context mapping**: documents can be checked against each other, stale ones flagged, and **related** entries followed the way a person would follow links.
- **Continuity**: metadata turns a folder of files into structured data an AI can reason about, not just a stack of text to read.

Understanding YAML frontmatter is a fundamental for documentation scalability. Consistent labels turn a standard Markdown file into a structured, predictable document. A well structured document with metadata on top turns a stack of files into a framework. The next step is applying that treatment to a standard set of files, each with its own defined role.

## 3. Types of files

![Orientation, governance, knowledge, and operation](images/ai-article-thumbnail-advance-3.png)

As the last part of **Documentation Standards**, there are essential file type categories, **Orientation**, **Governance**, **Knowledge**, and **Operation**. The file types are drawn from what I've learned building the AI-Toolkit: it is the essentials which allow continuity at a relatively low token cost. A small project needs fewer files, whereas a large project needs more files as its framework grows.

**Standard file types**, grouped by the function they serve:

### Orientation
- `README.md`: this is commonly the standard landing point for any project. In fact it's so common, I will refer you to read an article on GitHub [About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes). To keep it general, it defines what a repository is, what it contains, where to start, and more. It's the first file a person or AI will read.
- `AGENTS.md`: an instruction document which has become the standard entry point for AI. It contains operating information in a project: behavioral expectations, session conventions, and / or pointers to **governance**, **knowledge** or **operation** files.

### Governance
- `RULES.md`: a guiding document that establishes project or domain standards. The name itself does enforcement work with AI: rules are what it intuitively reaches for. The [AI-Toolkit](https://github.com/shainemeister/ai-toolkit) treats this as the core governing body for all things AI, making use of contract and law conventions to strengthen compliance.

### Knowledge
- `ARCHITECTURE.md`: a foundational document which is built exclusively on the [AI-Toolkit](https://github.com/shainemeister/ai-toolkit) framework. It receives a pointer from **AGENTS.md** and tells AI how a repository or project is structured. Refer to [Architecture Article](pending-link) in the next Article, as it will provide further guidance.  
- `MEMORY.md`: an increasingly common standard file type defined across most AI programs, so AI intuitively knows what **MEMORY.md** means. However **AGENTS.md** points to this file with instruction for AI to use freely as **User Intent Notes**. This allows multiple AI agents to reference the same document. This subsequently frees up **AGENTS.md** to be the core project instruction file.

### Operation
- `WORKBOARD.md`: basically this is a **plan** document which is commonly used with AI agents for carrying out long running or developing tasks. However this is exclusively built for the [AI-Toolkit](https://github.com/shainemeister/ai-toolkit), created as a modular and expanding framework live within the repository. Using this framework lets AI agents see **current tasks**, **progress**, and **what is next**. Regardless if an AI session is terminated or restarted, AI can resume where it left off.
- `SKILLS.md`: an increasingly standard file name which catalogs operational instructions, leveraging the capabilities AI can apply. **SKILLS** grew out of prompt engineering: a carefully crafted document AI reads and understands how to carry out specific tasks and / or shift personas for adaptation.  

Each category within this section is formed specifically to provide an understanding of each file type and its working order. Together they let a project scale its documentation to fit its need, and add files only when the work demands them. Working without the [AI-Toolkit](https://github.com/shainemeister/ai-toolkit) can result in several continuity issues such as drifting, improvised structure or framing.

Of these files, **ARCHITECTURE.md** carries the most weight. It is the file that keeps a project shaped correctly over time, and it is where this article turns next.