# Comparative Trait Analysis: How have Biological Traits Shaped Primate Evolution?

This interactive dashboard is primarily meant for **exploratory data visualization** of traits specific to primate species. By playing around with different selections for the visualization generation, new trends about primate evolutionary levers are unveiled. for example, we know that brain size is correlated with tool use, and that body size is correlated with diet; what other trends can we see across different species, subgroups, and overarching primate classification groups?

This project uses gradio to integrate the dashboard into a shareable, temporary weblink.

## Demo

![Example Dashboard](demo-images/brain-weight-primates.png)



The dashboard also allows you to select your desired chart type and group by values, alongside flexible species filtering.

![Dropdown Selections](demo-images/primate-dashboard-selections.png)


## Data

This dashboard is powered by a self-curated dataset, containing species metrics including, but not limited to: brain size, locomotive system, length of infancy, level of tool-use complexity, and level of sexual dimorphism. The data spans 25 different primate and early hominin species, across 21 additional traits.

## Tools

- Python
- Pandas
- Plotly
- Gradio

## Full Analysis

Generate a gradio link through Google Colab: [![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1TwY3wdkRqiETo80cgyYulolCa6sRAJVc?usp=sharing)

Or see [`primate_evo_dashboard.ipynb`](primate_evo_dashboard.ipynb) for the notebook.
