This Mod for TIBCO Spotfire® makes it easy to visualize long texts in Spotfire. It is particularly useful when viewing texts that have varying lengths such as human written comments or log entries.

_This mod was made possible by a great team of 3rd year students of the Bachelor’s program Software Engineering and Management at Gothenburg University (Course DIT827). Thanks to the project owners: Alexander Strand, Emanuel Dellsen, Hartmut Fischer, Jonatan Vaara and Karl Westgårdh._

# Installation

## Opening the visualization in TIBCO Spotfire® Analyst

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-textcard/releases), locate and download the .mod file.
2. Drag the .mod file into an analysis in TIBCO Spotfire® Analyst.

For information on how to use and share visualizations mods, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_what_is_a_visualization_mod_.htm).

## Running the project in TIBCO Spotfire®

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-textcard/releases), locate and download the source code.
2. [Build the project](https://github.com/tibcoSoftware/spotfire-mod-textcard) in your preferred code editor. [Microsoft Visual Studio Code](https://code.visualstudio.com) is highly recommended.
3. Open an analysis in TIBCO Spotfire® and select Tools > Development > Create visualization mod from the menubar to connect to the project.

For information on how to get started with visualization mod development, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_how_to_use_a_visualization_mod.htm).

# Data Requirement

**Every mod handles missing, corrupted and/or inconsistent data in different ways. It is advised to always review how the data is visualized.**

To make the text card mod work properly, the underlying data must be formatted in a certain way. The data must exist in a single table with at least one column containing the content (text) to display. Additional columns can also be used to provide more context to the text cards, sort cards, and color cards.

# Setup

In this example dataset, we have four columns: Date, Review, Location, Rating

|Date|Review|Location|Rating|
|----|------|--------|------|
|2022-06-10|I got the ACME GLX500 just a couple of days ago, and I have to say it was a great improvement over my previous one. I cannot be without it!|Borås|5|
|2022-06-17|This was my first cooler so I do not know exactly what to expect, but I am very satisfied with it. Even more silent than I expected.|Borås|4,5|
|2022-06-20|Not as silent as I would have hoped. Slight but (sometimes) very annoying ringing sound. Not entirely sure if it is the coolers fault or if it is the installation that is not done properly. We did buy the installation service from Acmes recommended local service firm.|Gothenburg|2|
|2022-06-21|I am really annoyed by the sound it makes. Kind of ringing. Especially disappointed given all the praise this model gets for its silence.|Gothenburg|2|
|2022-06-29|Don't buy this one if you live in the Gothenburg area. At least if you need to use the installation service - they are hopeless. How do they even stay in business!!!??|Gothenburg|1|
|2022-06-23|It works nicely now but it was a pain until we got there due to the installation guys. I had to call them and have them come back and fix the installation 3 times until they fixed the sound it was making. Seems they did not understand how to install it until I literally showed them how to do it in the manual.|Gothenburg|2|
|2022-06-18|Before installation I was very worried about our energy consumption going up but so far I did not notice anything. Overall the cooler does great. We use it a lot.|Skene|5|
|2022-07-03|Could not have asked for a better cooler for the price. I wasn't looking for anything extremly slick. Just wanted it to be ok and the job. It does that and more. Buy one for your firends or relatives for christmas. Can't go wrong.|Härryda|5|
|2022-07-05|My neighbour recommended this and I bought it, but I am not sure I am convinced.|Härryda|3|
|2022-07-08|I recommend it to anyone who though about purchasing some similar product.|Horred|4,5|

The text card visualization is made to show unaggregated text data. That is why we are prompted to display cards by row identifier such as '(Row Number)'. Not selecting '(Row Number)' or a row identifier as 'Card by' axis may display aggregated text cards. 

Once the 'Card by' axis is set to '(Row Number)', we would specify the 'Review' column from the data table as our Content in the text card configurations. This results in text cards being shown for each review.

# Configuration

After setting the data table and the content column, there are multiple options available to provide more context and information to the cards.

## Annotation

A header-type text that appears on top of the content. It is possible to select multiple annotations. If no annotation column is configured or a row does not have a value for the chosen annotation column, the annotation field will not show.

## Sorting

Sort text cards by a specific column.

## Tooltip

Show additional information in a tooltip when hovering the content of a card.

## Color by

A color to display on the side of the cards to group cards visually.

# Usage

## Marking cards

Clicking a text card will mark it. Clicking in an empty space in between cards will clear the marking. You can mark several cards by Ctrl-clicking on them.

## Copying text

You can easily copy the content of a card by clicking the "Copy to clipboard" button in the top right corner of a card. It is also possible to copy a portion of the content.

## Reverse the sorting

You can easily reverse the sorting of the cards by clicking the "Reverse sorting" button in the top right corner of the visualization.