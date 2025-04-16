## Overview
It turns out it is really hard to classify software.   The most important thing is to have a consistent classification.  Here is some guidance:

## Software Type Definitions
| Type   | Definition |
|--------|------------|
| APP    | Code with an executable entry point.  An executable program |
| LIB    | Code without an executable entry point.  Libs generally are intended to be shared/reused by other software.  Libs define an API. |
| SCRIPT | A special type of app that is generally a small, narrowly focused, single source file, power user targeted, and executed easily, usually as interpreted code (vs compiled).  The distinction between APP and subtype SCRIPT may be the least useful distinction since the distinction blurry and fraught with exceptions. |
| PLUGIN | A special type of library that can be added and removed from an APP at runtime instead of compile/build time |

## ACG Type Guidance

| Class of Software                       | ACG Type Classification | Notes |
|-----------------------------------------|-------------------------|-------|
| Java Web App running in Red Hat Wildfly | APP                     | Technically a PLUGIN, as not launched via a `main()` method but otherwise looks like an app.  It is possible to compile a Wildfly App into a standalone executable - we just don't do that because we like to share multiple apps on the same OS port and share the same JVM.    |