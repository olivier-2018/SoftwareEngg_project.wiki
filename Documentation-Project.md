# Questions
Predict the content of a file or Predict the input directly from micro?

# Main Roles
* Development, Research: Olivier
* Test, Review: Angelo

# Setup
* Olivier: WSL, Pip
* Angelo: Windows, Conda

## Decisions

# Issues
## Conda vs. Pip
Working with Packages installed via Conda or Pip in the same project means having different default versions of libraries like TF for instance.
The different already installed packages needed to be compared. Newer packages aren't available via Conda and need to be installed via Pip. Furthermore Pip an Conda handle the dependencies differently. 
All this leads to lot's of troubleshooting, but also to an app which works with different TF-Versions - but with different accuracies.

## Linux vs. Windows
Forward and Backslashes

# Testing
* 1 File for "Simple" Unittest
* 1 File for Parametrized Unittest
