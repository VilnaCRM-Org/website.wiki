# ADR: Selecting Preact vs React

* **Status**: Proposed
* **Deciders**: [@kravalg](https://github.com/kravalg), [@TuranC](https://github.com/TuranC), [@vlas-pravsha](https://github.com/Vlas-Pravsha)
* **Date**: 2024-01-19

**Technical Story**: This decision is driven by the critical need to enhance the speed and overall performance of our website.

## Context and Problem Statement

The project requires choosing between Preact and React for building the frontend. Both frameworks are popular choices for building user interfaces, and the team needs to decide which one to use based on the project's requirements and constraints.

## Decision Drivers

* **Performance** The library should enable fast page loads and efficient data handling.
* **Developer** Experience: Ease of use, community support, and learning curve.
* **Ecosystem** support and third-party libraries.
* **Developer** Experience: Ease of use, community support, and learning curve.

## Considered Options

* Preact
* React

## Pros and Cons of the Options <!-- optional -->

### Preact

* **Good**, because it has a smaller bundle size, suitable for performance-critical applications.
* **Good**, because is advantageous as it accelerates the initial display on mobile devices by 1.5 times.
* **Good**, because it provides a similar API to React, making it easier for React developers to transition.
* **Bad**, because it has a smaller community and ecosystem compared to React.

### React

* **Good**, because of a large and active community, providing better support and resources.
* **Good**, because of extensive third-party library support.
* **Bad**, because of a potentially steeper learning curve for developers new to React.

## Links

* https://preactjs.com/
* https://react.dev/