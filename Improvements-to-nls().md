## Background

nls() is the primary nonlinear modelling tool in base R. It has a great
many features, but it is about two decades old and has a number of 
weaknesses, as well as some gaps in documentation. Recently, the 
proposing mentor for this project has submitted a patch that overcomes
one of the deficiencies in nls() and, furthermore, does this in a way
that allows legacy operation to continue as the default.

This project aims at providing documentation and possible patches to
incorporate other improvements, including better diagnostics to assist
users to understand when output results may be inadequate.

## Related work

Packages nlsr and minpack.lm both address the lack of Levenberg-Marquardt
stabilization in nls(), which uses a plain Gauss-Newton solver to 
carry out the internal iterations to solve the underlying nonlinear
least squares problem. nlsr also offers analytic/symbolic derivatives
which improve can improve the solution or allow it to be found. However,
users frequently do not discover these packages, or do not understand 
some of the details. Merging some of the advantages of these packages
into nls() would likely give users better quality output.

Package optimx offers access to a number of nonlinear optimization
packages. These can be used to minimize (weighted) sum of squares
objective functions, but generally are not as efficient at finding
the solutions.

## Details of your coding project

Two particular tasks are to merge the analytic derivatives of nlsr
into the model parsing (to compute the Jacobian used in the Gauss-Newton
equations for nonlinear least squares) and the addition of a Levenberg-
Marquardt stabilization of the solution of those equations.

The first stage work would be to find ways to incorporate such ideas.
A second stage is to work out how to allow the changes to be activated
only by easily-executed user actions, so that legacy behaviour is 
retained, as nls() has a large number of reverse dependencies.

Clearly, any code patches require parallel documentations, and there
should be a development vignette to allow for ongoing maintenance. (At
the moment, nls() is not very well documented from this perspective.)

Tests can and probably should be simple extensions of existing tests
for nls() and/or nlsr and minpack.lm.

## Expected impact

If successful, the changes will modernize an important tool in base R.

## Mentors

MENTORS: 
- EVALUATING MENTOR: John C. Nash, nashjc@uottawa.ca. I have been a 
	mentor and also an Org Admin for R's Google Summer of Code for 
	over a decade. One of the creators of packages nlsr and optimx
	among others, and author of several books on nonlinear optimization
	and numerical computing.
- Other Mentor: ?? to be arranged

## Tests -- (TBA -- in process)

- Easy: 



- Medium: 


- Hard: 


## Solutions of tests

