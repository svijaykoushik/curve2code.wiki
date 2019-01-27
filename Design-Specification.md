# 1. Introduction

This document provides the detailed design specification for the project "Curver2Code" V1.0. It provides the documentation to assist the development of the project by providing details of the requirements of the project. It contains narrative and graphical documentations and other information for the project requirements.

## 1.1 Purpose
The purpose of the design specification is to provide a clear system design that helps the intended audience gain good understanding of what is to be built and how it should be built.

## 1.2 Intended Audiences
This design specification is intended for 
* Project developers
* Project maintainers and
* Project contributors.

## 1.3 References
* HTML5 `bezierCurveTo` command generator - https://github.com/vrk/beziertool/blob/master/README.md

## 1.4 Definitions, acronyms and abbreviations.

* **Code generator** - A software that converts source code in one form to a form that is understandable by the machine. In this project it converts visual drawings to JavaScript source code.

* **HTML** - Hyper Text Markup Language. The standard markup language for creating web pages and web applications. http://en.wikipedia.org/wiki/HTML

* **CSS** - Cascading Style Sheets. A style sheet language used for describing the presentation of a document written in a markup language like HTML. http://en.wikipedia.org/wiki/Cascading_Style_Sheets

* **Bézier curve** - A Bézier curve is a parametric curve used in computer graphics to draw irregular shapes and non geometric shapes with smooth curves. http://en.wikipedia.org/wiki/Bézier_curve

* **Path** - Two or more Bézier curves linked together form a path.

* **Shape** - A closed path is called a shape. In other words, A path that has the same origin and ending point is called a shape.

* **User** - Any person who uses the program.

* **GUI** – Graphical User Interface. The face of the project thorough which the user interacts with the project.

* **UML** -  Unified Modeling Language. A general-purpose, developmental, modeling language in the field of software engineering, that is intended to provide a standard way to visualize the design of a system.

* **OS** – Operating System. system software that manages computer hardware and software resources and provides common services for computer programs.

* **Browser** - A software application for accessing information on the World Wide Web.

* **CI** - Continuous Integration. The practice of merging all developer working copies to a shared mainline several times a day.

* **SCM** - Source Code Management. A software tool used by teams of programmers to manage source code.

## 1.5 Document summary

TBA




