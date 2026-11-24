---
title: Supplementary Material
numbering:
  figure:
    enumerator: S%s
---

```{raw:typst}
#set heading(numbering: none)
#counter(figure.where(kind: "figure")).update(0)
#set figure(numbering: "S1")
```

:::{figure} figures/figure-s1.png
:label: fig-s1
:alt: Heatmap of the 360 by 360 average functional connectivity between parcels during the working memory task, thresholded at absolute correlation 0.25, with a strong diagonal and blocks of correlated parcels; colour bar from 0 to 1. Header: Average Adjacency Matrix (Constructed using working memory data of the 100 subject subset).

**Average Adjacency Matrix**

Subject-wise adjacency matrices were constructed based on working memory task fMRI BOLD time series. These matrices were then averaged across subjects and the average adjacency matrix was plotted with a threshold of >|.25| for the correlation scores.
:::

:::{figure} figures/figure-s2.png
:label: fig-s2
:alt: Glass brain views (coronal, sagittal, axial) of Neurosynth reference activation for A, working memory, B, language, C, fear and D, neutral tasks. Working memory activates frontal and parietal regions, language left temporal and frontal regions, fear and neutral mainly the amygdala and occipital regions. Header: Reference activation for Working Memory, Language, Fear, and Neutral tasks from the Neurosynth meta-analyses.

**Reference fMRI Activation**

Reference activation maps for the available subtasks were obtained using the meta-analysis association data provided by Neurosynth and visualized on a Glass Brain using the Nilearn and Brainspace packages.
:::
