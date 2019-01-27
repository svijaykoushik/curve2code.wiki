# 1. Introduction

## 1.1 Purpose
This Software requirement specification document describes the requirements for the project Curve2Code Version 1.0. This document covers the requirements to build a JavaScript code generator web application for custom shapes drawn using Bezier curves.

## 1.2 Document conventions

* **Bézier curve** - A Bézier curve is a parametric curve used in computer graphics to draw irregular shapes and non geometric shapes with smooth curves. http://en.wikipedia.org/wiki/Bézier_curve

* **Path** - Two or more Bézier curves linked together form a path.

* **Shape** - A closed path is called a shape. In other words, A path that has the same origin and ending point is called a shape.

* **Point** - A point represented by a black square is a user created point that lies on the 2-D canvas in the app. Multiple points can be added and removed one by one. The points can also be moved individually

* **Control Points** - A control point represented by a grey square is a app generated point that allows the user to control the curvature of the path.

## 1.3 Intended Audience and Reading Suggestions

Since this is a open source project the document is intended for Project maintainers, Developers, Testers and Public Contributors.

TBA

## 1.4 Scope

The goal is to create a web application where the user can draw and design custom shapes on a canvas and generate JavaScript code for that design. This generated code shall be used by users on their JavaScript projects.

## 1.5 References

* Bézier tool - https://github.com/vrk/beziertool/blob/master/README.md
* Bézier curve - http://en.wikipedia.org/wiki/Bézier_curve
* Drawing shapes with Bézier curves - https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Drawing_shapes#Bezier_and_quadratic_curves

# 2. Overall Description

## 2.1 Product Perspective

The project will be built with [Bézier tool](https://github.com/vrk/beziertool/blob/master/README.md) by [Victoria Kirst](https://github.com/vrk) as the base. Curve2Code aims to fill in the gaps in the former project like

* Creating closed shapes
* Creating multiple paths and shapes and
* A cool user interface.

## 2.2 Product Functions
 
Curve2Code focuses on providing the following functions

* A cool user interface following the current design trends
* Allow the user to create closed shapes.
* Let the user to add multiple paths and shapes to the design.
* Perform Transform operations on shapes and paths as a whole.
* Provide the user the ability to save their design locally.
* Improve the design of the app
* Enhance the user experience for increased drawing speed.

TBA