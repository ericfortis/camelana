# Camelana (2026 Version)
Camelana is a proportional coding typeface. It's optimized for readability and legibility.

## Legibility vs. Readability
- _Legibility_ is the ease with which a reader can decode symbols. For example, 
distinguishable glyphs for similar characters such as `1 | I l`. [wiki](https://en.wikipedia.org/wiki/Legibility)
- _Readability_ is the ease with which a reader can understand a written text. For example,
spacing, contrast, and line length. [wiki](https://en.wikipedia.org/wiki/Readability)

For instance, these two lines are legible but the second one is more readable.

RETRYREQUESTRESPONSE 

retry, request, response

## Demo
Here‘s a side-by-side against one of the most legible monospace typeface.
On the picture, the IDE uses [Tabular Eye](https://github.com/ericfortis/tabular-eye)
for rendering code in columns without adding whitespace.

![](docs/camelana-vs-jetbrains-mono.png)

## Features
Besides common coding ligatures, this font has a little bit of left padding
on uppercase letters when they are part of a CamelCase identifier.
So to avoid confusion, the normal space glyph is much wider. It takes about
10 minutes to get used to that extra padding.

Also, `!`, `?`, and `:` are oversized so it's easier to spot them.
By the same token, `return`, `throw`, and `TODO` have a solid background. 

<img src="docs/demo-ligatures.png" style="width:600px">

Also, there are ligatures for ` * `, ` / `, and ` ** ` when surrounded by spaces,
so math operators resemble their precedence.

<img src="docs/demo-ligatures-math.png" style="width:300px">

### Weights
- Regular (currently, this is the only weight with ligatures)
- Italic
- SemiBold
- SemiBoldItalic


### Release notes
- This new version is based on Noto Sans, which is nearly identical to Verdana.
- The `return` and the new `throw` ligatures are now context aware, so words such as `returned` don't get the replacement.
- The left padding on uppercase letters is now context aware, e.g., SCREAMING_CASE identifiers don't get the replacement.
 
### Docs
The [docs/](/docs) folder explains how it was done.

---

## VerdanaCamel (2016 Version)


<img src="docs/verdana-camel-vs-jetbrains-mono.jpeg" style="width:560px" />


## Motivation
The code snippet above was the motivation behind the camelization kerning. 
The day I wrote that code I was tired enough to notice that I had to make 
an extra effort to read those camelCase names. So I tried all the fonts I 
had installed and Verdana stood out. Then, I tweaked the kerning until it 
was suitable for coding. The first version had very little left padding on
uppercase letters because I thought it would be confusing. But after a few 
minutes of using it I noticed I could increase it even more, provided the 
normal space glyph was wide enough.
