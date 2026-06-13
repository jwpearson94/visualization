# Visualization 1: Top 10 Most Common Street Tree Species in Toronto

**Dataset:** Street Tree Data (City of Toronto Open Data Portal)
Dataset Link: https://open.toronto.ca/dataset/street-tree-data/ [The file was too large to be pushed to github]


(1) What software did you use to create your data visualization?

This visualization was created using Python. Specifically, the Pandas library was used to clean and summarize the dataset, while Matplotlib was used to create the final figure.

(2) Who is your intended audience?

The intended audience includes Toronto residents, urban planners, environmental organizations, and municipal decision-makers interested in understanding the composition of Toronto's urban forest.

(3) What information or message are you trying to convey with your visualization?

The purpose of this visualization is to identify the most common street tree species in Toronto. By displaying the ten most frequently occurring species, the visualization provides insight into the composition of the city's urban forest and highlights which species dominate Toronto's streetscape.

(4) What aspects of design did you consider when making your visualization? How did you apply them?

A horizontal bar chart was selected because the tree species names are relatively long and would be difficult to read on a traditional vertical bar chart. The species were ordered from most common to least common so viewers could quickly identify patterns. A descriptive title and clear axis labels were included to improve interpretation. Unnecessary visual elements were removed to reduce clutter and focus attention on the data.

(5) How did you ensure that your data visualization is reproducible?

The visualization was generated entirely through Python code. All data processing, cleaning, aggregation, and plotting steps are documented within the submitted script. Any user with access to the dataset and required Python libraries can reproduce the visualization by running the code.

(6) How did you ensure that your data visualization is accessible?

Accessibility was improved through the use of readable font sizes, clear labels, and a simple layout. The visualization does not rely on colour alone to communicate information, making it more accessible to viewers with colour vision deficiencies.

(7) Who are the individuals and communities who might be impacted by your visualization?

The visualization may be relevant to residents, environmental advocacy groups, urban forestry professionals, and municipal governments responsible for managing and expanding Toronto's tree canopy.

(8) How did you choose which features of your chosen dataset to include or exclude?

The `COMMON_NAME` variable was selected because it directly addresses the objective of understanding species distribution. Other variables, such as tree diameter, location coordinates, and street names, were excluded because they were not necessary for communicating the intended message.

(9) What underwater labour contributed to your final data visualization product?

The final visualization required downloading the dataset, exploring the available variables, identifying missing values, calculating species frequencies, evaluating different chart types, adjusting figure dimensions, and refining labels and formatting to improve readability.
