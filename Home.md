# Welcome to the pyparsing wiki!

I started writing pyparsing in 2003, about a year after starting to learn Python. This followed on the heels of many years of programming in many different programming languages, and a long interest in text processing and parsing. Combined with a fear/dismay at using regular expressions, I wanted an object-assembly model for building up parsers. Since then, tools of this style have come to be called PEG's, or [Parsing Expression Grammars](https://en.wikipedia.org/wiki/Parsing_expression_grammar). I also related to Python's operator overloading features, and so pyparsing has become an embedded DSL within Python, making heavy use of operators for grammar construction and call syntax for grammar element naming.

## Discussion

You can read and post comments, links, questions, and suggestions (and brag on your own cool parser projects) by posting to the pyparsing sub-reddit - [r/pyparsing](https://www.reddit.com/r/pyparsing/).

## Who's Using Pyparsing

* setuptools - parser for cracking various version dependency strings
* matplotlib - TeX parser in mathtext
* Apache iceberg-python - Python implementation of the [Iceberg table spec](https://iceberg.apache.org/spec/). [Github repo](https://github.com/apache/iceberg-python)
* brian2 - A clock-driven simulator for spiking neural networks [Github repo](https://github.com/brian-team/brian2)
* pySigma - parser/evaluator of boolean condition expressions (used in Homebrew) [GitHub repo](https://github.com/SigmaHQ/pySigma)
* dbus-signature-parsing - parsing DBUS method signatures [GitHub repo](https://github.com/stratis-storage/dbus-signature-pyparsing)
* DendroTweaks - NMODL parser/converter to Python [article](https://elifesciences.org/articles/103324) [homepage](https://dendrotweaks.dendrites.gr/)
* Open vSwitch - filter expression parser for virtual network switch configuration [website](https://www.openvswitch.org/), [GitHub repo](https://github.com/openvswitch/ovs)
* pydot - parser of Graphviz DOT language
* poetry - parsing requirement and marker strings
* moto - mocking package for AWS boto; parser for database partition expressions [GitHub repo](https://github.com/getmoto/moto.git)
* great-expectations - parser to evaluate embedded expressions [GitHub repo](great_expectations)
* holoviews - parser for embedded DSL for "magic" line commands [GitHub repo](https://github.com/holoviz/holoviews)
* httplib2 - parser for auth headers [GitHub repo](https://github.com/httplib2/httplib2)
* godot_parser - parser of Godot game engine scene (.tscn) and resource (.tres) files [GitHub repo](https://github.com/stevearc/godot_parser)
* zhpy - interpreter pre-processor to convert Chinese keywords into Python English [GitHub repo](https://github.com/gasolin/zhpy)
* whoosh - search library using pyparsing as a search query parser (whoosh has migrated from pyparsing to its own bespoke parser)
* Microsoft Guidance- parser for template markup for automating interactions with Large Language Models [GitHub repo](https://github.com/microsoft/guidance)
* TScript (Pinterest) - internal DSL for querying and alerting on observability time series data [article (Medium)](https://medium.com/pinterest-engineering/analyzing-time-series-for-pinterest-observability-95f8cc0c5885)
* handcalcs - library to render Python calculation code automatically in Latex, especially useful in Jupyter Notebooks [GitHub repo](https://github.com/connorferster/handcalcs)
* graphql-python - experimental parser of the GraphQL language [GitHub repo](https://github.com/lsmag/graphql-python)
* pingparsing - parser for `ping` command on various OS [GitHub repo](https://github.com/thombashi/pingparsing)
* PyContracts - parser of parameter preconditions (`a='int,>0'`) [GitHub repo](https://github.com/AndreaCensi/contracts)
* ViperMonkey - a VBA parser and emulation engine to analyze malicious macros
* bob - BobBuildTool - parser of build commands [GitHub repo](https://github.com/BobBuildTool/bob)
* Crumble - automation scripting language - [Redfern Electronics](https://redfernelectronics.co.uk/crumble-getting-started/)
* avimigrationtools - VMware conversion utility for AVI Load Balancer [docs](https://techdocs.broadcom.com/us/en/vmware-security-load-balancing/avi-load-balancer/avi-load-balancer/30-2/vmware-avi-load-balancer-installation-guide/installing-nsx-alb-in-vmware-nsx-t-environments/nsx-v-to-avi-load-balancer-migration-tool.html) [pypi](https://pypi.org/project/avimigrationtools/)
* RoboComp - open source robotics framework [GitHub repo](https://github.com/robocomp/robocomp)
* ioc_finder - utility for finding IOC's ([indicators of compromise](https://www.techtarget.com/searchsecurity/definition/Indicators-of-Compromise-IOC)) in bodies of text [GitHub repo](https://github.com/fhightower/ioc-finder)
* periodictable - library for working with chemical and molecular properties and formulas [GitHub repo](https://github.com/pkienzle/periodictable)
* pyparsing_helper - GUI for experimenting and testing your pyparsing parsers [GitHub repo](https://github.com/techtonik/pyparsing_helper); from [Catherine Devlin's original blog post](https://catherinedevlin.blogspot.com/2009/01/pyparsinghelper.html), saved to GitHub by techtonik
* Parametric_Curve_FP - parses mathematical expressions to visualize resulting curves [GitHub repo](https://github.com/mwganson/Parametric_Curve_FP)
* plaso - timeline data aggregator (Super Timeline All The Things) [GitHub repro](https://github.com/log2timeline/plaso)
* copybook - parser for VSAM copybooks [GitHub repo](https://github.com/zalmane/copybook)
* pccc (Python Conventional Commit Checker) - parser/validator of commit messages per the [Conventional Commits specification](https://www.conventionalcommits.org/en/v1.0.0/#specification) - [GitHub repo](https://github.com/jeremyagray/pccc)
* ProDy - Protein Dynamics and Sequence Analysis - parser of a sophisticated atom selection grammar. "This makes every user a power user by enabling fast access to and easy handling of atomic data via simple selection statements." (http://prody.csb.pitt.edu/index.html)
* classad - parser of ClassAd syntax for HTCondor [GitHub repo](https://github.com/MaineKuehn/classad) / [language specification](https://research.cs.wisc.edu/htcondor/classad/refman.pdf)
* ddlparse - parser for SQL DDL CREATE TABLE statements [GitHub repo](https://github.com/shinichi-takii/ddlparse)
* undebt - code refactoring and cleanup utility, developed by [Yelp Engineering](https://engineeringblog.yelp.com/2016/08/undebt-how-we-refactored-3-million-lines-of-code.html)
* recurser - interactive web demo to illustrate principles of recursion; implements a simple language for user-input recursive code [GitHub repo](https://github.com/zchtodd/recurser)
* nginxparser - an nginx configuration parser [GitHub repo](https://github.com/fatiherikli/nginxparser)
* pyparsing-highlighting - alternative to Pygments using pyparsing parsers [GitHub repo](https://github.com/crowsonkb/pyparsing-highlighting)
* ezdxf - DXF document parser (https://ezdxf.mozman.at/)

See [this list](https://libraries.io/pypi/pyparsing/dependents) at libraries.io.

## Notable Projects

See this [article on discriminatory insurance pricing](https://themarkup.org/allstates-algorithm/2020/02/25/show-your-work-car-insurance-suckers-list), supported by [this data analysis of submitted documents](https://github.com/the-markup/investigation-allstates-algorithm) using pyparsing to extract several megabytes of data from the PDFs submitted by Allstate Insurance.

Also, there is [this fascinating SlideShare presentation](https://www.slideshare.net/TYR/tracking-international-arms-dealers-with-python-and-bits-of-string) on how pyparsing was used to decipher obfuscated flight plans in tracking down international arms dealer Viktor Bout!

## Enterprise Support

Pyparsing is freely available under the MIT License. pyparsing is now included as part of the Tidelift Subscription. Get commercial maintenance and assurances, while supporting my work. More info at [Tidelift.com](https://tidelift.com/subscription/pkg/pypi-pyparsing?utm_source=pypi-pyparsing&utm_medium=social&utm_campaign=enterprise)

