---
layout: post
title: "Give me a font choice. OpenDyslexic is one worth trying."
permalink: /2026/12/03/opendyslexic.html
---

A few years ago I wrote about how much concentration it can take me to read a page. The part I still want people to understand is that I can read the whole thing and you’ll have no idea how much work it took. [My earlier post on dyslexia]({% post_url 2022-11-02-dyslexia %})

OpenDyslexic is a free font that gives letters a little more weight at the bottom. Look at the lowercase **b**, **d**, **p** and **q** on the font’s website. Pay attention to where each shape gets thick. The idea is to give your eye another clue about which letter you’re looking at. You can see what that feels like just by reading the page. [Try OpenDyslexic](https://opendyslexic.org/)

Does it help? Depends on the reader. In one study, elementary students with dyslexia read letters and words just as well or better in familiar fonts. A later UK doctoral study found that children reading passages in OpenDyslexic read faster and more accurately than they did in Arial. Those are different reading tasks. For the person picking a font for tonight’s homework, there’s also a question neither score can answer: *Which version would you rather read for the next ten pages?* [Wery and Diliberto](https://pubmed.ncbi.nlm.nih.gov/26993270/) · [Liz Broadbent’s study](https://discovery.ucl.ac.uk/id/eprint/10173561/)

Here’s how I’d try it. Take a paragraph you actually need to read. Make a second copy, switch that copy to OpenDyslexic, and leave the size and line spacing alone. Read both. Which one would you keep? “I like my usual font” is a perfectly good answer.

And if you build software, put that choice somewhere people can find it and remember what they picked. Nobody should have to explain their reading history to change a font.


## See the difference

<style>
@font-face {
  font-family: 'OpenDyslexic';
  src: url('https://cdn.jsdelivr.net/npm/@fontsource/opendyslexic@5.2.5/files/opendyslexic-latin-400-normal.woff2') format('woff2');
  font-weight: 400;
  font-display: swap;
}
.od-comparison p { font-size: 1.25rem; line-height: 1.7; }
.post-content > p { line-height: 1.75; }
.post-content > p,
.od-comparison .od-sample { font-family: 'OpenDyslexic', sans-serif; }
</style>

<div class="od-comparison">
<strong>Usual site font</strong>
<p>Pack the blue quilt and drop the bag by the door.</p>
<strong>OpenDyslexic</strong>
<p class="od-sample">Pack the blue quilt and drop the bag by the door.</p>
</div>
