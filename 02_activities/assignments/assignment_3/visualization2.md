# Visualization 2: Number of Street Trees by Toronto Ward

**Dataset:** Street Tree Data (City of Toronto Open Data Portal)
Dataset Link: https://open.toronto.ca/dataset/street-tree-data/ [The file was too large to be pushed to github]

(1) What software did you use to create your data visualization?

This visualization was created using Microsoft Excel. A Pivot Table was used to summarize the data by ward, and a clustered column chart was used to display the results.

(2) Who is your intended audience?

The intended audience includes Toronto residents, community organizations, urban planners, and municipal decision-makers interested in understanding how street trees are distributed throughout the city.

(3) What information or message are you trying to convey with your visualization?

The purpose of this visualization is to compare the number of street trees across Toronto's wards. The chart highlights differences in tree distribution throughout the city and shows which wards contain the highest and lowest numbers of recorded street trees. This information may help identify areas where future tree planting efforts could be focused.

(4) What aspects of design did you consider when making your visualization? How did you apply them?

A column chart was selected because it allows viewers to quickly compare values across multiple categories. The wards were sorted from highest to lowest tree count to make comparisons easier and to emphasize the variation between wards. A clear title and axis labels were included to improve interpretation. The chart uses a single colour for all bars because only one variable is being displayed. The legend was removed because it did not provide additional information and would have added unnecessary visual clutter.

(5) How did you ensure that your data visualization is reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization?

The visualization was created using a Pivot Table that counts the number of records associated with each ward. Another user can reproduce the chart by importing the same dataset into Excel, creating a Pivot Table, grouping by the `WARD` variable, and generating a column chart. While Excel is less reproducible than a code-based workflow because many actions are performed through a graphical user interface, the steps used to create the visualization are straightforward and can be documented clearly. This means the visualization remains reasonably reproducible even though it is not generated entirely through code.

(6) How did you ensure that your data visualization is accessible?

Accessibility was considered through the use of clear axis labels, readable font sizes, and a simple layout. The chart does not rely on colour alone to communicate information, as the data are encoded primarily through bar height and position. Numerical values are displayed on a clearly labelled axis with thousands separators to improve readability.

(7) Who are the individuals and communities who might be impacted by your visualization?

This visualization may be relevant to residents, environmental organizations, urban forestry professionals, community groups, and municipal governments responsible for managing Toronto's urban forest. The distribution of trees can affect neighbourhood aesthetics, environmental quality, shade availability, and urban heat mitigation.

(8) How did you choose which features of your chosen dataset to include or exclude from your visualization?

The `WARD` variable was selected because it provides a meaningful geographic unit for comparing tree distribution across the city. Other variables, including tree species, diameter, and street location, were excluded because they were not directly relevant to the geographic question being explored. Focusing on a single variable helped keep the visualization clear and easy to interpret.

(9) What underwater labour contributed to your final data visualization product?

Several steps were required before creating the final visualization. These included downloading the dataset, exploring the available variables, identifying an appropriate geographic grouping variable, creating and sorting a Pivot Table, evaluating different chart types, formatting the chart for readability, and exporting the final figure for submission. Although these tasks are not visible in the final product, they were necessary to produce an effective and interpretable visualization.
