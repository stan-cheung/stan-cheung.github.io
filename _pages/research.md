---
layout: single
title: "Research"
permalink: /research/
author_profile: true
---

## Working Papers

### Social Welfare Equilibrium

<p class="paper-buttons">
  <a class="paper-btn" href="#abstract-social-welfare-equilibrium" role="button" aria-expanded="false" aria-controls="abstract-social-welfare-equilibrium">Abstract</a>
  <a class="paper-btn" href="{{ site.baseurl }}/files/Social_Welfare_Equilibrium.pdf">PDF</a>
</p>

<div id="abstract-social-welfare-equilibrium" markdown="1" hidden>
**Abstract:** Policies can respond to preferences, but preferences can also respond to policies. Endogenous preferences lead to both challenges and opportunities for policy making. A policy that induces preferences which tighten incentive constraints can severely contract the options available to a policy maker. But the converse can greatly expand these options. We propose the concept of a *social welfare equilibrium* for social welfare evaluation under endogenous preferences. We show that social welfare equilibria also offer a novel way to compare social welfare functions. We illustrate such a comparison in an application to optimal income taxation. We find that more inequality-averse social welfare functions induce more efficient social welfare equilibria, which suggests that equality and efficiency can be complements, rather than substitutes, when preferences are endogenous.
</div>

### Liberal Non-Interference Under a Status Quo
*with [Marco Mariotti](https://sites.google.com/site/marcomariottiwebsite) and [Roberto Veneziani](https://rveneziani.econ.qmul.ac.uk/)*

<p class="paper-buttons">
  <a class="paper-btn" href="#abstract-liberal-non-interference-under-a-status-quo" role="button" aria-expanded="false" aria-controls="abstract-liberal-non-interference-under-a-status-quo">Abstract</a>
  <a class="paper-btn" href="{{ site.baseurl }}/files/Liberal_Non-Interference_Under_a_Status_Quo.pdf">PDF</a>
</p>

<div id="abstract-liberal-non-interference-under-a-status-quo" markdown="1" hidden>
**Abstract:** Social welfare relations abstract away from the historical context when evaluating welfare profiles. We study the implications of liberal non-interference for *contextualised social welfare relations* that compare welfare profiles relative to a status quo. We find that a liberal principle that protects individuals against damage, together with standard efficiency, anonymity, continuity, and informational properties, characterises a *maximin difference relation* that is egalitarian with respect to welfare differences rather than welfare levels. Absolute priority is given to individuals who are worst-off relative to the status quo. Each individual is guaranteed a veto over departures from the status quo which reduce their welfare, irrespective of the gains such departures would generate for others.
</div>



## Publications

### The Hard Problem and the Tyranny of the Losers
*with [Marco Mariotti](https://sites.google.com/site/marcomariottiwebsite) and [Roberto Veneziani](https://rveneziani.econ.qmul.ac.uk/)*
*Journal of Economic Theory* 235 (2026), 106204.

<p class="paper-buttons">
  <a class="paper-btn" href="#abstract-the-hard-problem-and-the-tyranny-of-the-losers" role="button" aria-expanded="false" aria-controls="abstract-the-hard-problem-and-the-tyranny-of-the-losers">Abstract</a>
  <a class="paper-btn" href="https://www.sciencedirect.com/science/article/pii/S0022053126000670">PDF</a>
</p>

<div id="abstract-the-hard-problem-and-the-tyranny-of-the-losers" markdown="1" hidden>
**Abstract:** A *Hard Problem* is a collective choice problem in which the only feasible alternatives to the status quo consist of a welfare gain to some people (the *Winners*) and a welfare loss to others (the *Losers*). These problems are typical in a number of settings, such as climate action, anti-trust regulation, and tax design. We study how to make collective choices when faced with Hard Problems. We find that a relatively weak fairness requirement, which we call *Expansion Solidarity*, necessarily leads to a dictatorship of the Losers, no matter how small their number. Even one single Loser must be given the power to veto any departure from the status quo, regardless of the number of Winners, how large the gains, how small the loss, or how extreme the welfare inequalities.
</div>



## Papers in Progress

### Sour Grapes Preferences
*with [Martín Serramo](https://economics.stanford.edu/people/martin-serramo)*

<p class="paper-buttons">
  <a class="paper-btn" href="#abstract-sour-grapes-preferences" role="button" aria-expanded="false" aria-controls="abstract-sour-grapes-preferences">Abstract</a>
</p>

<div id="abstract-sour-grapes-preferences" markdown="1" hidden>
**Abstract:** An individual has *sour grapes preferences* when their utility for an outcome decreases as the probability of getting that outcome decreases. Sour grapes preferences can arise in a range of contexts such as aspiration failures, matching markets, and political activism. However, standard revealed preference techniques are unable to separately identify utilities for outcomes when they depend on the probabilities of those outcomes. This paper proposes a method to identify, as well as measure, sour grapes preferences using standard choice data when there are benchmark outcomes whose utilities do not depend on their probabilities. We also propose a test for whether any given outcome is a benchmark outcome. We illustrate this method in a laboratory experiment.
</div>

<style>
.page__content .paper-btn {
  display: inline-block;
  padding: 0.15em 0.7em;
  border: 1px solid rgba(128, 128, 128, 0.4);
  border-radius: 4px;
  color: inherit;
  font-size: 0.7em;
  text-decoration: none;
}
.page__content .paper-btn:hover,
.page__content .paper-btn:focus,
.page__content .paper-btn[aria-expanded="true"] {
  background: rgba(128, 128, 128, 0.12);
  color: inherit;
  text-decoration: none;
}
</style>

<script>
document.querySelectorAll('.paper-btn[aria-controls]').forEach(function (button) {
  button.addEventListener('click', function (event) {
    event.preventDefault();
    var box = document.getElementById(button.getAttribute('aria-controls'));
    box.hidden = !box.hidden;
    button.setAttribute('aria-expanded', String(!box.hidden));
  });
});
</script>
