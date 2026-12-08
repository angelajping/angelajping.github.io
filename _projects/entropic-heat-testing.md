---
layout: project
title: "Entropic heat testing plan"
category: iem
order: 3
org: "IEM / FSAE"
dates: "Fall 2026"
role: "Led Testing Project"
tools: "Python, Data Analysis, Experimental Design"
summary: "Test plan and early data for measuring entropic heat coefficient in cells for thermal model."
# cover: /images/entropic-heat-testing-cover.jpg
images: 
	- src: /images/entropicresults
      alt: "Results of Testing"
      caption: "Results of Testing"
    - src: /images/entropicliteraturecomparison
      alt: "Testing Results Literature Comparison"
      caption: "Testing Results Literature Comparison"
# Example once you have photos (put files in /images):
# images:
#   - src: /images/entropic-heat-testing-1.jpg
#     alt: "Describe the image"
#     caption: "Caption"
links: 
	- label: "Thermister Code on GitHub"
    url: "https://github.com/angelajping/entropic-heat-testing"
# Example:
# links:
#   - label: "Code on GitHub"
#     url: "https://github.com/angelajping/REPO-NAME"
---
## Goal

[What problem were you solving?]

## What I did

| Measure the dV/dT (Bernardi's coefficient) of a single cell at different SOC steps.                              | Create a higher fidelity entropic heating model.                                                                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Create a linear fit of OCV vs. temperature at different SOC. In these cases, R^2 >= 0.95. Report error of slope. | Implement the dV/dT vs. SOC LUT into the cell thermal model. The relationship between dV/dT and SOC is not linear, also check sign conventions.The model with dV/dT vs SOC LUT should predict cell temperature better than without. |


## Result

See images.
