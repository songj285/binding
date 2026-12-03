<!--
This file provides context/instruction for your repository! They are written in Markdown (.md), for simple formatting:
https://www.markdownguide.org/cheat-sheet/
-->

# Project 3: *Binding*

Demo/template for our [third projects](https://typography-interaction-2627.github.io/project/3/).

> **Students will now create a “book,” assembling a collection of texts from their previous work into a cohesive whole—responding via their curation/selections, in writing, and with their design itself.**
>
> The goal of this project is to apply the skills you have now developed across *multiple* web pages—creating your first *website*. This “book” will include a homepage (its cover), navigation (table of contents), individual pages for each text (chapters), and your introduction (a colophon). It will house your texts and allow a reader to move between them all. The final website will be responsive for screen ~~and print~~ layouts across all its pages.

# Why I chose this Design
> Binding starts from one idea: typography is not only text and code, but everything we can read in the world. I chose three texts that stretch that definition. "My Typographies" from Paul Elliman finds letters in clouds, DNA, and radio signals, and "Word Worlds" places them in space and body. "Typography as Discourse" treats typography as a space for meaning. To carry this idea through the website, I used a png of the globe as a cover and also in pages, ovals as a repeating shape for navigation, headings, and quotes, and a field of stars behind as a background for every page, so that the reader moves through the texts the way one moves through a world made of letters.

# Responsive Design
> I have mobile / 800px / 1280px as my responsive screens.

# Svg pattern
> In HTML

`
<svg class="sky" xmlns="http://www.w3.org/2000/svg">
		<defs>
			<pattern id="stars" viewbox="0,0,300,200" width="10%" height="10%">
				<circle cx="20"  cy="30"  r="1.2" fill="white" opacity="0.8" />
				<circle cx="90"  cy="10"  r="0.8" fill="white" opacity="0.5" />
				<circle cx="130" cy="70"  r="1.5" fill="white" opacity="0.9" />
				<circle cx="50"  cy="90"  r="0.7" fill="white" opacity="0.4" />
				<circle cx="100" cy="120" r="1"   fill="white" opacity="0.7" />
				<circle cx="30"  cy="130" r="0.9" fill="white" opacity="0.6" />
				<circle cx="190" cy="40"  r="1"   fill="white" opacity="0.6" />
				<circle cx="250" cy="90"  r="1.4" fill="white" opacity="0.8" />
				<circle cx="220" cy="160" r="0.8" fill="white" opacity="0.5" />
				<circle cx="270" cy="230" r="1.1" fill="white" opacity="0.7" />
				<circle cx="160" cy="210" r="0.7" fill="white" opacity="0.4" />
				<circle cx="70"  cy="260" r="1.3" fill="white" opacity="0.8" />
				<circle cx="140" cy="280" r="0.9" fill="white" opacity="0.6" />
			</pattern>
		</defs>
		<rect width="100%" height="100%" fill="url(#stars)" />
		</svg>
`

> In CSS

`
.sky{
	position: fixed;
	inset: 0; /* makes all set 0 */
	inline-size: 100%; /* whole */
	block-size: 100%; /* whole */
}
`

> Used svg as pattern by using circles as a pattern. cx and cy is the circle's x and y, with r representing the radius. The small circles represent the stars.
