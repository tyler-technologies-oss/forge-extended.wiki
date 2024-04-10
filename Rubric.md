# Tyler Forge™ Extended Component Rubric

This rubric is intended to guide everyone through the process of determining if a pattern should become an extended component.

It's very easy to look at a user interface pattern/interaction within a product or application and determine that it could/should be component-ized. This document will help us define a set of rules to follow that can guide us through the process of designing and implementing a component that is generic enough to share with others.

## What is an "extended" component?

The term "extended" was chosen to signify that it is a component extension on top of the atomic Tyler Forge™ design system. Extended components are typically composed of multiple other components and/or patterns, encapsulated styles, and will implement a well-defined UI pattern.

## Rubric

The following rules aren't intended to hinder the inclusion of various components/patterns, but instead bring guardrails and consistency regarding the implementation and governance of this project.

1. First and foremost, an extended component should implement a pattern documented within the Tyler Forge™ design system.
    * If the pattern does not yet exist within the design system, the pattern should be defined, designed, tested and documented beforehand.
2. The component should be 100% generic as to not contain any product/application specific contents.
3. The component should solve a specific need to provide consistency and cohesiveness within the Tyler Forge™ ecosystem across multiple products.
4. The component should not be overly configurable.
    * There will of course be some level of configuration required for various components, but the configuration should not enable the potential for visual inconsistency where possible.
    * The encapsulated design has no volatility in its use-cases.
5. The component has received at least three (3) votes for inclusion, or has received separate approval by the governance committee.
6. The component has a design mock created that has been reviewed by the governance committee.
7. The component has been designed with accessibility in mind.
8. The component is not framework-specific in its implementation.
    * This repository prefers the use of Web Components to target the browser platform itself instead.