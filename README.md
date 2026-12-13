# Deckloom

**Same chapters. Different audience. New talk.**

Deckloom turns a folder of plain Markdown files into presentations you can run offline in your browser. Reuse chapters across talks, drag them into order, and let Deckloom fit images and videos to each slide.

[Website](https://deckloom.github.io/) · [Open Deckloom](https://deckloom.github.io/Deckloom/) · [Interactive demo](https://deckloom.github.io/demo/)

![Deckloom homepage](preview.png)

## Why I built Deckloom

I used reveal-md and reveal.js because I liked writing slides in Markdown. But every time a photo spilled off a slide, I found myself tweaking things like `height: 80vh`. Then I’d add a heading or switch screens and have to adjust it again.

I built Deckloom as a modern replacement for reveal-md in my own workflow. I wanted to drop a photo into the editor and keep writing. Now I drag an image from my presentation folder into the Markdown pane. Deckloom inserts the relative path and fits the image into the space available, keeping its proportions.

Every time I switched laptops, I had to look up how to install reveal-md all over again. I wanted to take my presentation to another computer and just open it. Deckloom is a single HTML file. I can copy it along with my presentation folder to a Windows, Mac, or Linux laptop, open it in a browser, and present offline without installing anything.

I also reuse chapters across talks. Keeping one Markdown file per chapter means I can fix a mistake once and every presentation that uses it gets the correction.

## Preview the website locally

Open `index.html` in your browser. Scroll or use the five navigation buttons. For the app and tour links to work locally, keep the application and demo repositories in sibling folders named `Deckloom` and `demo`.
