# Problem Statement

## Background
Companies often send offers to large groups of customers. Some would have returned anyway and some will not respond at all, so part of the budget is wasted.

## Problem
With a limited budget, which customers should receive an offer so that it changes the behaviour of as many of them as possible?

A churn model cannot answer this. It predicts who may leave, not who can be influenced.

## Objective
1. Estimate each customer's uplift: the change in visit probability caused by the offer.
2. Rank customers by predicted uplift.
3. Recommend whom to target and estimate the gain.

## Data
Hillstrom randomised email experiment: 42,693 customers from the women's email and no-email groups.

## Success measure
The top 20% ranked by the model should show higher uplift on held-out customers than random targeting.

## Limits
A website visit is used as a proxy for retention, and the email stands in for a discount.
