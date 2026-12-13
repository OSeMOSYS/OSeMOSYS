# OSeMOSYS - Open Source Energy Modelling System

[![Documentation Status](https://readthedocs.org/projects/osemosys/badge/?version=latest)](https://osemosys.readthedocs.io/en/latest/?badge=latest)
[![Tests](https://github.com/OSeMOSYS/OSeMOSYS/actions/workflows/tests.yml/badge.svg)](https://github.com/OSeMOSYS/OSeMOSYS/actions/workflows/tests.yml)

Welcome to OSeMOSYS - the Open Source energy MOdelling SYStem. This source code
repository contains the Apache-2.0 licensed source-code for the different
implementations of OSeMOSYS. The actively maintained implementations are GNU MathProg and PuLP.

For an in-depth introduction to the underlying model and its structure, you can
read the [original paper](https://www.sciencedirect.com/science/article/abs/pii/S0301421511004897)
(needs access to Elsevier ScienceDirect).

The different versions are contained in subfolders, together with readme files
which provide information of how to install and run the code.

## Getting the OSeMOSYS code

### Modellers

The OSeMOSYS code packages you need for writing your own models are available from the [OSeMOSYS GitHub repository](https://github.com/OSeMOSYS/OSeMOSYS), along with a [documentation on how to get started](https://osemosys.readthedocs.io/en/latest/).

### Developers

OSeMOSYS consists of this repository and several submodules, which contain the different language implementations of
the OSeMOSYS formulation.

To obtain all the OSeMOSYS code including the language implementations
for development purposes, run the following commands from your command line:

```bash
cd <name_of_folder>
git clone https://github.com/OSeMOSYS/OSeMOSYS # obtain the OSeMOSYS repository code
git submodule init # initialize your local submodule configuration file
git submodule update # fetch all the data from project and check out correct commit
```

If successful, this should download all the code to the folder you specified in
the first step.

Alternatively, use the `--recurse-submodules` argument to the `git clone` command:

```bash
cd <name_of_folder>
git clone https://github.com/OSeMOSYS/OSeMOSYS --recurse-submodules
# obtain the OSeMOSYS repository code and submodules all in one line
```

## Maintained implementations

- [OSeMOSYS_GNU_MathProg](https://github.com/OSeMOSYS/OSeMOSYS_GNU_MathProg)
- [OSeMOSYS_PuLP](https://github.com/OSeMOSYS/OSeMOSYS_PuLP)

## Archived implementations

The following implementations are no longer maintained. They are kept read-only
for reference and may not include recent changes to the OSeMOSYS formulation:

- [OSeMOSYS_GAMS](https://github.com/OSeMOSYS/OSeMOSYS_GAMS)
- [OSeMOSYS_Pyomo](https://github.com/OSeMOSYS/OSeMOSYS_Pyomo)

## Contributing

Please view our separate [contributing](https://github.com/OSeMOSYS/OSeMOSYS/blob/master/contributing.md)
document to find out how to contribute to the OSeMOSYS community.

## Background

OSeMOSYS is a full-fledged systems optimization model generator for long-term
energy planning.
Unlike long established energy systems models,
such as MARKAL/TIMES (ETSAP, 2010), MESSAGE (IAEA, 2010), PRIMES (NTUA, 2010),
EFOM (Van der Voort, 1982) and POLES (Enerdata, 2010),
OSeMOSYS potentially requires a less significant learning curve and time
commitment to build and operate.
Additionally, by not using proprietary software or commercial programming
languages and solvers, OSeMOSYS requires no upfront financial investment.
These two advantages extend the availability of energy modeling
to large communities of students, business analysts, government specialists
and developing countries energy researchers.

## Motivation

OSeMOSYS is designed to fill a gap in the analytical toolbox available to the energy research community and energy planners in developing countries. At present there exists a useful, but limited set of accessible energy system models. These tools often require significant investment in terms of human resources, training and software purchases in order to apply or further develop them. In addition, their structure is often such that integration with other tools, when possible, can be difficult.

## Energy Specialists

The OSeMOSYS code is relatively straightforward and transparent and allows for simple refinements and the ability to conduct sophisticated analyses. As models are made to generate insights, OSeMOSYS allows a test-bed for new energy model developments.

## Education

Enabling graduate students to build and iteratively develop formal energy models will impart this knowledge base to very wide range of energy market roles and positions. Extending the human capacity of private and public policy makers to use and understand energy models is a key step in the effective use and interpretation of formal analytical tools. And growing human capacity in energy modeling in developing countries – whose institutions have relatively fewer research resources – is particularly important, given the growth of developing countries in energy related emissions, resource use, and demand for energy services.

## Community

OSeMOSYS community welcomes professionals and experts from different levels: decision makers, policy officers, energy planners, developers of new model functionalities, programmers.

## The OpTIMUS Community, Practice 3

OSeMOSYS is part of the OpTIMUS Community, Practice 3: Open Software, together with other world class, peer reviewed open source tools and data.

OpTIMUS aims at promoting quantitative analysis to inform sustainable development policy, through the coordination of networks to advance open source software, knowledge development and capacity building. It is organized in three practices -modeling and capacity building for policy support, expert review and quality control, and software development.
For more information on the OpTIMUS Community, please visit the related website: http://www.optimus.community/.
