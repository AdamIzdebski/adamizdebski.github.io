---
layout: page
permalink: /cv/
redirect_from:
  - /resume/
title: cv
description: Health AI Fellow, Helmholtz Munich. AI for phenotypic drug discovery.
nav: true
nav_order: 2
---

{% assign cv_url = '/assets/pdf/Izdebski_CV.pdf' | relative_url %}

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="{{ cv_url }}" download><i class="fas fa-file-pdf"></i> Download CV (PDF)</a>
  <a class="btn btn-sm z-depth-0" role="button" href="{{ cv_url }}" target="_blank" rel="noopener noreferrer"><i class="fas fa-external-link-alt"></i> Open in new tab</a>
</p>

<object class="cv-embed" data="{{ cv_url }}#navpanes=0&pagemode=none&view=FitH" type="application/pdf" aria-label="Adam Izdebski CV">
  <p>Your browser can't display the PDF here. <a href="{{ cv_url }}">Download the CV</a> instead.</p>
</object>

<style>
  .cv-embed { width: 100%; height: 85vh; min-height: 600px; border: 1px solid var(--global-divider-color); border-radius: 4px; }
  @media (max-width: 576px) { .cv-embed { height: 70vh; min-height: 420px; } }
</style>
