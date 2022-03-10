Under construction. A description of afni resources.

# Description
The sub-package `afni` contains a number of modules:

* copy
* deconvolve
* group
* masks
* motion
* process
* submit

These modules are organized, largely, according to the type of work performed. That is, any functions that deal with mask generation are located in the module `masks`. Together, these modules are capable of conducting resting state and task-based analyses.

# Copy
`copy` contains a single function, `copy_data`. It is the role of this 