# Documentation

## Introduction

Welcome to the root page for all our code documentation. Ultimately, we'd like to have a _page per Python source file_ -- and potentially, for more complicated source files, a page per function. The documentation should function as 1) a **readable introduction** to the component represented by the source file ("readable" in the sense that another student/developer could, by reading it, quickly -- and without headache -- come to understand the purpose of the component and the way it works), and 2) a **contract** describing in detail the input, output, and edge-case handling of every function that comprises that component.  
  
We'd also like to provide gentle (and useful) introductions to any third-party libraries we use in our code. For instance, the Interpreter relies on **PLY** (**P**ython **L**ex and **Y**acc), a fairly common Python library for generating lexical analyzers and parsers -- designed to feel familiar (and, under the hood, to function almost identically to) the traditional UNIX `lex` and `yacc` tools. At the very least, we would like to link to the library's own documentation -- but preferable would be a developer's view of those parts of the library that are being used in our project, with a gentle lesson on how to use them.

## Contents