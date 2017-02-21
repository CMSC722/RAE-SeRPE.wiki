## Introduction

This page should provide an overview of the system's architecture from a broad software engineering perspective -- that is, of which components it consists, and how those components interact to produce the system's behavior.

## Contents

[Empty]

## Notes

One option examined was using continuations or a similar construction for the backtracking component of SeRPE. As Python was chosen as the language of choice, the single candidate for continuation support was one of the Stackless Python features of the Python implementation [PyPy](http://doc.pypy.org/en/latest/index.html), which implements continuations using a construction called a [continulet](http://doc.pypy.org/en/latest/stackless.html). This option was ultimately rejected, however, due to the minimal nature of the PyPy documentation for the feature, as well as for concerns that PyPy may potentially vary from the more familiar implementations of Python in surprising ways. (For example, PyPy appears to in a number of cases, including for supporting continulets, eschew a standard call stack-based architecture.)