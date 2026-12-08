RG Changelog
############

All notable changes to this project will be documented in this file.

The format is based on `Keep a Changelog <https://keepachangelog.com/en/1.0.0/>`_,
and this project adheres to customized Semantic Versioning e.g.: `verawood-rg.1`

[Unreleased]
************

[release/verawood-rg.1] - 2026-12-08
************************************

Added:
======
* Adopt the shared ``theme-variant`` cookie as the active theme in all modes, including the in-context sidebar iframe (ENG-63)
* Apply a dark content style to the TinyMCE editor surface when dark theme is active (ENG-63)

Changed:
========
* changed FooterSlot loading method to ensure basic ``subscribe`` works (TEA-289)

Fixed:
======
* Center the header theme-toggle icon within its button (ENG-63)
* Course tabs that stop fitting move into "More..." whenever a tab or the bar changes width, not only on a window resize,
  so the Discussions page no longer scrolls sideways on phones (TEA-401)

Removed:
========
* codecov CI action — the fork has no codecov project, so the step failed every run (VERA-6)
