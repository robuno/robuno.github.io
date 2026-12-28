---
title: 'Can a Brain Scan Tell Us Something About Autism?'
date: 2026-06-17
permalink: /posts/2026/06/abide-autism-brain-mri/
excerpt: 'A plain-language summary of our applied statistics project on brain MRI scans.'
tags:
  - statistics
  - machine learning
  - neuroimaging
---

The outer layer of the brain is called the cortex. We wanted to know whether its thickness is different in autistic people. This was a team project for the Applied Statistics course at Politecnico di Milano, with Emre Yiğit, Kasra Khoshjou and Şerife Zeynep Erbaysal, supervised by Soumick Chatterjee.

## What did we ask?

1. Scans come from different hospitals with different machines. Does that hide real differences, or create fake ones?
2. Are there subgroups of autistic people that match how strong their symptoms are?
3. Can a computer tell from a scan whether someone is autistic?
4. Does the cortex change differently with age in autism?

## What did we use?

- **Data:** [ABIDE I](http://fcon_1000.projects.nitrc.org/indi/abide/), a public dataset of 1,112 people (539 autistic, 573 not), with cortex thickness measured in 68 brain regions.
- **Tools:** ComBat (a method that reduces differences between scanners), statistical models, PCA (which summarizes many measurements with fewer numbers), clustering and machine learning classifiers.

## What did we find?

- **The scanner matters a lot.** It explained far more of the differences between scans than autism did, and it mostly hid real signals. After correcting for it, 8 regions differed: 7 were thinner in autism (mostly areas used for vision) and 1 was thicker.
- **No clear subgroups.** The groups the computer found did not match symptom severity.
- **A scan is not a diagnosis.** On cortex thickness, the best classifier scored 0.63 AUC, where 0.5 is a coin flip and 1.0 is perfect. Correcting the scanner differences *before* splitting the data into training and test sets made the results look better than they really were.
- **Age tells another story.** The cortex normally gets thinner as we grow older. In autism this thinning was slower, across the whole brain. The effect is small (about 1% of the variation), and since each person was scanned only once, it compares people of different ages rather than following the same people over time.

In short: there is a real but subtle difference, far too small to diagnose anyone.

Code, figures and poster: [github.com/robuno/AppliedStatsABIDE](https://github.com/robuno/AppliedStatsABIDE)
