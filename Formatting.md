# Formatting SOP for authors and contributors

<!-- Formatting.md is generated from Formatting.qmd Please edit that file -->

# Textbook versions

- Major: physical copy editions
- Minor: new chapters, deletion of chapters, chapter reordering.
- 3rd level: significant edits to existing chapters
- Version number doesn’t change with typo (I.e., spelling and grammar)
  corrections.

# Module (chapter) authoring process

Whether adapting the existing content or creating new content, start
with PowerPoint slides. It’s easiest to rough out ideas with slides. \*
It’s much easier to add in visualizations with slides. \* If I ever do
make videos for the R course, I’ve got a foundation of slides already
created. \* PowerPoint has more capabilities and is just less risky than
Google Slides. \* PowerPoint slides

Initially, write text in the notes section of slides. \* I’m trying to
reduce the number of files I need to maintain. \* In the past, I used a
Word document because I needed to write out narration for screen
recordings of me using SAS software. I’m not going to do that with R —
even if I eventually make videos. It’s just much easier to use
screenshots.

Where do I store the PowerPoint slides? Well, there are three different
types of PowerPoint Slides and each is stored in a different place. This
has become more complicated now that all the material from the book
doesn’t just come from the intro to R class. \* Slide decks that were
used for videos or presentations for class. Those will get stored in the
materials for whatever class they were used for (e.g., Epi III or Intro
to R). \* Slide decks that were used just to create images for R4Epi.
Those get stored in R4Epi. For example, img \>
04_part_descriptive_analysis \> descriptive_analysis_graphics.pptx. \*
Slide decks created for the R4Epi book, but not just images. You may
possibly want to present them at some point in the future or create a
video from them. For example, the Git and GitHub slides. For now, I
think I will go ahead and put them in the image file in the R4Epi repo
too.

Make gifs \* Gifs are a great in-between static text and videos. \* Make
screen recordings in Camtasia and export them as gifs. The Camtasia
files go in the modules folder. The gif files go in the R4Epi folder. \*
Export PowerPoint slides as gifs. The PowerPoint files go in the modules
folder. The gif files go in the R4Epi folder. \* Embed the gif in the
Rmd file for bookdown.

Next, convert to book content. \* Book content is much easier to get up
and running than videos and it is also much easier to edit if there is a
problem or update. \* Videos and chapters may not overlap perfectly.
That’s ok.

Finally, you may want to make videos. \* I think students appreciate
these, but wait until the content is relatively stable.

## Pictures

Create graphics in PP. \* PP is more future-proof than Adobe or
something. \* Only keep the slides that you actually use in the book
chapter. \* Don’t keep text in the notes. We don’t want to maintain text
in two different places. \* Do put the informative name that the image
will have after export in the notes. For example, “seq_function”

Save the PP in the img folder in the R4Epi project. \* I want it to be
all self-contained.

Export slides as png files. \* Export them as 1800 x 1013. Used to be
2160 x 1215, but 1800 x 1030 seems to be a better balance between
quality and load time. \* Save them to the img folder in the R4Epi
directory \* Give them informative names.

Add them into the R chapters in a code chunk using
knitr::include_graphics(“img/path_to_file.png”). \* Set echo=FALSE \*
Give the figure a caption using fig.cap=”Caption” if appropriate. \*
Label the code chunk if you plan to cross-reference them. \*
Cross-reference in text using @ref(label) \* [R Notes section on
images](https://brad-cannell.github.io/r_notes/book-chapters.html#text-conventions)

Notes: \* Why have separate folders for Modules and R4Epi? Because
modules will likely be more expensive than textbook chapters. The R4Epi
textbook chapters will be the centerpiece of each module, but there may
also be supplementary videos and readings. So, all materials that go
into a module live in the modules folder. Only materials that go into an
R4Epi book chapter live in that folder.

## Use PowerPoint, Word, Rmd, Google Docs?

- You do not want to try to maintain content in all these different
  document types.
- Do initial drafting in PowerPoint.
- In the first draft of the book, you will have to move over some of the
  content from the existing Word document scripts. However, don’t store
  any Word documents in the R course modules folder. We don’t want them
  hanging around and we don’t want to maintain them.
- Eventually, the Rmd documents become the source of truth for the book.
- We will keep the PowerPoint files for graphics and as a foundation for
  videos if we ever decide to make them.

## Converting PowerPoint to a chapter in R markdown

- Open /Users/bradcannell/Dropbox/Teaching/Courses/Introduction to R
  Programming for Epidemiologic Research/R4Epi
- Open R4Epi.Rproj
- Create or select the appropriate Rmd file.

## Previewing chapters

- Supposed to use “bookdown::preview_chapter(”03_what_is_r.Rmd”)” to
  preview chapters.
- I can’t get this to work for some reason. I created a new project that
  I can use as a test environment.
- It’s in “R4Epi chapters in progress/bookdown_test_environment”. You
  have to build the whole book, but it should go fast because I don’t
  have all the chapters.
- Use this approach instead of branches in the main R4Epi project
  because it will still take a long time to build and preview the book
  on a test branch.

## Language

- Use informal language (I, we, us, etc.)

## Font Awesome

Add to markdown:
https://stackoverflow.com/questions/63913973/how-can-i-put-fontawesome-icons-in-markdown-readme
GitHub repository: https://github.com/FortAwesome/Font-Awesome R font
awesome package: https://github.com/rstudio/fontawesome

<img src="https://raw.githubusercontent.com/FortAwesome/Font-Awesome/6.x/svgs/solid/crown.svg" width="50" height="50">

## Citations

To change the citation style, change the csl: argument in the YAML
header of index.Rmd

## Headers

- Always add a single space in between the pound sign (#) and the header
  text.

- Each level one header should have a single, high-level theme, but not
  high-level enough to (currently) warrant its own Chapter. Over time,
  we may find that what we originally thought of as a single, high-level
  theme was really more appropriate to break into multiple themes.

- Level one headers should be written in [title
  case](https://en.wikipedia.org/wiki/Title_case). All other headers
  should be written in [sentence
  case](https://en.wiktionary.org/wiki/sentence_case).
