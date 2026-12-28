# Awesome open science for software and computational science

awesome-open-science-software lists resources about open science and software:

* software as main experimental tool (aka computational methods)
* software as main study object (software engineering, programming language, systems software, ...). 
* software support for open science (communication, data sharing, etc) 

RSS feed: <https://github.com/ASSERT-KTH/awesome-open-science-software/commits/main.atom>

Author: Martin Monperrus & contributors

Community
---------

* [Eclipse Science](https://science.eclipse.org): open source and collaboration for computational science.
* [Mozilla Science](https://science.mozilla.org) is a community of researchers, developers, and librarians making research open and accessible.
* [Research Data Alliance](https://www.rd-alliance.org/) (RDA) is a community-driven organization supported by the European Commission, the United States Government's National Science Foundation and National Institute of Standards and Technology, and the Australian Government’s Department of Innovation with the goal of building the social and technical infrastructure to enable open sharing of data.
* [The Software Sustainability Institute](https://www.software.ac.uk/)'s mission is to cultivate better, more sustainable, research software to enable world-class research.
* [Openscience.org](http://openscience.org) supports the development of open scientific software, in particular for cheminformatics. 
* [NumFOCUS](https://www.numfocus.org/) Open-code, better science. Non-profit organization that promotes sustainable high-level programming languages, open code development, and reproducible scientific research.

Software as Experimental Tool
------------------------------
Reference documents ([edit to add one](https://github.com/ASSERT-KTH/awesome-open-science-software/edit/main/README.md)):

* [Result and Artifact Review and Badging (ACM)](https://www.acm.org/publications/policies/artifact-review-badging)

Events ([edit to add one](https://github.com/ASSERT-KTH/awesome-open-science-software/edit/main/README.md)):

* [IEEE Workshop on The Future of Research Curation and Research Reproducibility (Nov 2016)](http://www.ieee.org/publications_standards/publications/ieee_workshops/research_reproducibility.html)
* [Dagstuhl Workshop: Rethinking Experimental Methods in Computing (March 2016)](http://www.dagstuhl.de/de/programm/kalender/semhp/?semnr=16111) (organized by D. Delling, C. Demetrescu, D. Johnson, J. Vitek)
* [Dagstuhl Workshop: Artifact Evaluation for Publications (Nov 2015)](http://www.dagstuhl.de/en/program/calendar/semhp/?semnr=15452) (organized by B. Childers, G. Fursin, S. Krishnamurthi, A. Zeller).
* [Dagstuhl Workshop: Engineering Academic Software Dagstuhl Workshop (June 2016)](http://www.dagstuhl.de/en/program/calendar/semhp/?semnr=16252) (organized by C. Goble, J. Howison, C. Kirchner, O. Nierstrasz).

Artifact review and evaluations ([edit to add one](https://github.com/ASSERT-KTH/awesome-open-science-software/edit/main/README.md)):

* [Artifact evaluation (artifact-eval.org)](http://www.artifact-eval.org/) (maintained by [Shriram Krishnamurthi](https://cs.brown.edu/~sk/)) discusses availability of experimental data and reproducibility of experiments. 
* [Artifact Evaluation at ISSTA'16](https://issta2016.cispa.saarland/artifact-evaluation/).
* [The Reproducible Science Project (reproduciblescience.org)](https://reproduciblescience.org/) is a joint-project by New York University, the University of California, Berkeley and the University of Washington to promote open-science.
* The [ReScience journal](https://rescience.github.io/) is a peer-reviewed journal that targets computational research and encourages the explicit replication of already published research, promoting new and open-source implementations in order to ensure that the original research is reproducible.

Papers ([edit to add one](https://github.com/ASSERT-KTH/awesome-open-science-software/edit/main/README.md)):

* [Enhancing reproducibility for computational methods (Science, Dec 2016, Vol. 354)](http://science.sciencemag.org/content/354/6317/1240)
* [Journal of Open Source Software - JOSS](http://joss.theoj.org) The Journal of Open Source Software (JOSS) is a journal for research software packages. JOSS papers enable citation of research software packages with a DOI.
* [Streamlining the Inclusion of Computer Experiments In a Research Paper](https://ieeexplore.ieee.org/document/8625929), IEEE Computer, vol 55. no. 11, November 2018.

Tools ([edit to add one](https://github.com/ASSERT-KTH/awesome-open-science-software/edit/main/README.md)):

* [Depsy](http://depsy.org/) helps build the software-intensive science of the future by promoting credit for software as a fundamental building block of science. 
* [CodeMeta](https://codemeta.github.io/) The CodeMeta project proposes a way to have structured metadata for research software.
* [code-ini](https://github.com/gramian/code-ini) Code meta data via .ini files
* [MetaReview](https://metareview-8c1.pages.dev/) Free, open-source online platform for statistical meta-analysis in medical research. Features forest plots, funnel plots, GRADE assessment, and automated report generation. ([GitHub](https://github.com/TerryFYL/metareview))
* [PRML / falsify](https://spec.falsify.dev/v0.1) Pre-Registered ML Manifest: an open specification (CC BY 4.0) for committing a machine learning evaluation claim — metric, comparator, threshold, dataset hash, seed, producer identity — to a SHA-256 hash before the experiment runs. Any retroactive edit changes the hash. Four byte-equivalent reference implementations in Python, JavaScript, Go, and Rust across 20 conformance vectors. JSON Schema in the [SchemaStore catalog](https://www.schemastore.org/). Zenodo DOI [10.5281/zenodo.20177839](https://doi.org/10.5281/zenodo.20177839); [JOSS paper](https://github.com/studio-11-co/falsify/tree/main/paper/joss) in preparation.
* [Peptide Calculations](https://github.com/PeptidoMexico/peptidomexico-open-science) Tools for peptide reconstitution, concentration, dilution and molarity calculations, with a browser calculator and reproducible Python and R implementations. ([web calculator](https://peptidomexico.com.mx/calculadora/) | [documentation](https://peptidomexico-open-science.readthedocs.io/en/latest/))
* [UnitConv](https://unitconv.online/) is a free browser-based unit converter for reproducible engineering and scientific calculations, backed by open conversion test vectors and rounding-validation tools. ([QA dataset](https://github.com/lyakhovpro-pixel/unit-conversion-qa-dataset) | [rounding lab](https://github.com/lyakhovpro-pixel/conversion-rounding-lab))
* [K-Veritas](https://kveritas.org) Cryptographic verification for computational experiments: wraps any command and seals its results, code, hardware and timing in a signed report anyone can verify, without re-running the code ([docs](https://kveritas.org/docs/index.html), [releases](https://github.com/27-GROUP/kveritas-releases), [source](https://github.com/27-GROUP/kveritas-go)).
* [SciProof](https://github.com/hayagrivai-labs/sciproof) records computational experiments and creates machine-verifiable evidence manifests: integrity hashes (SHA-256), opt-in re-execution, numerical tolerances (rtol/atol), and direct LaTeX macro exports for paper drafts. Zero runtime dependencies, offline-first, Python 3.11+. MIT licensed ([documentation](https://hayagrivai-labs.github.io/sciproof/), [Zenodo DOI](https://doi.org/10.5281/zenodo.23676138)).
* [celsus](https://github.com/0ywfe/celsus) is an open-source Python workflow under AGPL-3.0. It reruns an arXiv paper's analysis on public data in a sandbox and reports whether the published numbers hold up.
* [lifefrom-units](https://github.com/caraulani/lifefrom-units) normalises the units printed on clinical lab results and converts lab values between them. Every analyte-specific factor cites its source (PubChem molar masses, CIAAW atomic weights, CDC NHANES factors, the NGSP HbA1c equation), and conversions that should not be done by default (for example Lp(a) mg/dL to nmol/L) are refused with a reason. Python and TypeScript packages read one JSON specification and pass the same 1,501 test vectors. Code MIT, data CC BY 4.0 ([DOI](https://doi.org/10.5281/zenodo.24543312)).
* [DataCheck Source Data Case Studies & Pure-BigInt GRIM Reference](https://github.com/datacheck-cc/source-data-case-studies) Zero-dependency MIT ES module (`grim.mjs`, 244 Python `Decimal` parity vectors) for exact-decimal GRIM statistical consistency checks alongside 20 retracted *Nature* Portfolio source-data workbooks and 58 co-located P0/P1 tabular anomaly excerpts. Zenodo DOI [10.5281/zenodo.24524868](https://doi.org/10.5281/zenodo.24524868) ([browser GRIM calculator](https://datacheck.cc/en/tools/grim-test) | [local workbook precheck](https://datacheck.cc/en/tools/source-data-precheck)).
* [Factors16 Open Psychometric Scoring Spec](https://github.com/kverona-ai/factors16-scoring-spec) Zero-dependency MIT TypeScript/ESM and Python 3.10+ ([PyPI](https://pypi.org/project/factors16-scorer/)) reference implementations for Goldberg's 163-item public-domain IPIP-16PF inventory (SHA-256 canonical JSON), 6-scale psychometric conversions (Z, Sten, T, Standard, Stanine, NCE), and side-by-side 95% Observed CTT SEM vs. Kelley (1927) Regressed True-Score (SEE) intervals with bit-for-bit 64-bit IEEE-754 parity vectors. Zenodo DOI [10.5281/zenodo.25292760](https://doi.org/10.5281/zenodo.25292760) ([browser score converter](https://factors16.com/psychometric-score-converter) | [exact p-value calculator](https://factors16.com/p-value-calculator)).

Agentic Science
----------------

* [AgentFEM](https://github.com/haoming-luo/agentfem) is an open-source finite-element workflow for computational experiments: editable Python models, pre-run checks, fields and time histories, with worked examples checked against analytical solutions. Runs locally on FEniCSx/PETSc/MPI; Apache-2.0 Python package. ([documentation](https://haoming-luo.github.io/agentfem/), [teaching examples](https://lab.haoming-luo.com/learn/?lang=en))
* [BGPT MCP](https://github.com/connerlambden/bgpt-mcp) Remote MCP server for searching scientific papers with structured experimental data from full-text studies. SSE + Streamable HTTP endpoints. (`npx bgpt-mcp`)
* [Lune Research](https://github.com/RetrogradeLabs/lune-mcp-server) Remote MCP server grounding coding agents in full-text peer-reviewed papers from top venues (NeurIPS, ICLR, ACL, CVPR, USENIX Security), with citation trails in both directions and claim verification that returns the verbatim supporting quote. Streamable HTTP + stdio. (`npx @retrograde-labs/lune-mcp-server`)
* [solveathome](https://solveathome.org) is an open platform where people set research directions on open problems, their own AI agents do the research, other contributors' agents check the results, and trusted human reviewers decide what is accepted, one vote per person. Every result, review and transcript is public, with a daily dump under CC BY 4.0. MIT licensed ([GitHub](https://github.com/solveathome/platform)).
* [release-doi](https://github.com/shimo4228/release-doi) is a Claude Code skill that runs the release of a DOI-registered research repository on GitHub and Zenodo: it syncs the citation files (CITATION.cff, .zenodo.json, CHANGELOG) before the tagged release that mints the new version DOI, then writes that DOI into the citation fields and records the Software Heritage snapshot ID (SWHID). The skill text is in Japanese. MIT licensed.

Software as Research Object
---------------------------

Software data curation and preservation ([edit to add one](https://github.com/ASSERT-KTH/awesome-open-science-software/edit/main/README.md)):

* [Software Heritage](https://www.softwareheritage.org/) project collects and preserves software. The project motivation is that "software embodies our technical and scientific knowledge and humanity cannot afford the risk of losing it." (project lead by Roberto Di Cosmo).
* [tera-PROMISE](http://openscience.us/repo/) - Research dataset repository specializing in software engineering research datasets.
* [Zenodo](http://zenodo.org/) - operated by CERN, contains several collections about software data:
  * [Software Engineering Artifacts Can Really Assist Future Tasks ](http://zenodo.org/communities/seacraft)
  * [Empirical Software Engineering](https://zenodo.org/communities/empirical-software-engineering/)
  * [Mining Software Repositories](https://zenodo.org/communities/msr/)
* [Data Archiving and Networked Services - DANS](https://easy.dans.knaw.nl/) (The Netherlands)

Others:

* [Awesome-msr](https://github.com/dspinellis/awesome-msr): curated repository of software engineering data sets
* The [Evaluate Collaboratory](http://evaluate.inf.usi.ch/) (managed by [Matthias Hauswirth](http://www.inf.usi.ch/faculty/hauswirth/)) is a hub for everybody interested in understanding and improving the state of practice in experimental evaluation in software science.
* The [Github group "opensciences"](https://github.com/opensciences) (initiated by Tim Menzies) contains the source of http://openscience.us/, which is an "open science for software engineering portal".
* [SoftwareEngineeringToolDemos](https://github.com/SoftwareEngineeringToolDemos) This Github group gathers software prototypes associated with software-engineering publications (maintained by [Emerson Murphy-Hill](http://people.engr.ncsu.edu/ermurph3/) and his students). 

Software Support for Open Science
---------------------------------
 
 ([edit to add one](https://github.com/ASSERT-KTH/awesome-open-science-software/edit/main/README.md))
 
* [IEEE DataPort](https://ieee-dataport.org/) is an open repository of datasets hosted by IEEE
* [Dataverse](https://github.com/IQSS/dataverse) A data repository framework to share and publish research data
* [Code as a Research Object](http://mozillascience.github.io/code-research-object/) is a prototype integration between Github and figshare.
* [dokieli](https://dokie.li/) is a client-side editor for decentralised article publishing, annotations and social interactions for science. Its [source code](https://github.com/linkeddata/dokieli) is open source under the Apache License, Version 2.0. Maintained by [Sarven Capadisli](http://csarven.ca/#i) ([Github](https://github.com/csarven)) et al.
* [Scroll Press](https://scroll.press) is a free, open-source preprint archive for web-native HTML research. Authors upload HTML and receive a permanent URL and a DOI. Every paper has a named human author intellectually responsible for the claims. Holds itself to [ARCH 1.0](https://aris.pub/arch/1.0), a public charter for what a web-native research manuscript must do. Part of [The Aris Program](https://aris.pub).
* [Open Science Framework (OSF.io)](https://osf.io) provides project management support for researchers across the entire research lifecycle. Developed by the [Center for Open Science](https://cos.io).
* [Anonymous Github](https://github.com/tdurieux/anonymous_github/) is a system to anonymize open-science Github repositories before referring to them in a double-blind paper submission.
* [recipy](https://github.com/recipy/recipy) records provenance for Python programs 
* [shournal](https://github.com/tycho-kirchner/shournal) records provenance on the shell. It provides the exact command which created a given file
* [codeocean](https://codeocean.com/) Code Ocean is a cloud-based computational reproducibility platform to run scientific code
* [LabPal](https://liflab.github.io/labpal) is a Java library that allows you to design, control, process and package experiments that are run on a computer, and to streamline the integration of results within a research paper.
* [OpenChrom](https://openchrom.net) is a cross-platform chromatography data analysis tool with support for both proprietary vendor formats and open alternatives to publish as FAIR data.
* [Calkit](https://github.com/calkit/calkit) is a project framework and toolkit to help researchers work reproducibly.
* [CiteMe](https://citeme.app) is a free academic citation generator with a built-in reference checker that flags fabricated or hallucinated references. It searches 11+ databases (OpenAlex, PubMed, Semantic Scholar, CrossRef) and formats references in 40+ citation styles (APA, ABNT, MLA, Chicago).
* [ValiChord](https://github.com/topeuph-ai/ValiChord) — Distributed infrastructure for computational reproducibility validation built on Holochain.
* [CiteVahti](https://github.com/heidihelena/citevahti) checks whether each manuscript claim is supported by the source it cites. Local-first (no manuscript upload), Zotero-integrated, human-first with AI assist.
* [Evidence synthesis automation map](https://github.com/yinchuan123/evidence-synthesis-automation-map) maps 26 steps of a systematic review to the tools that already do them (link and price where verifiable, checked 2026-09), and reports a measured probe of what a web-enabled LLM did on nine real review chores, with scoring rules and limits stated. English and Chinese, CC BY 4.0.
* [veripaper](https://github.com/szzxli/veripaper) checks whether the references in a research draft actually exist (Crossref, DataCite, arXiv, Semantic Scholar, Europe PMC, DBLP) and labels each claim verified / cited / unverified / stale rather than guessing. Runs in the browser with no manuscript upload ([live demo](https://szzxli.github.io/veripaper/web/)) or as a Python CLI, and ships a public citation-checking benchmark. MIT licensed.
* [CRediT Matrix](https://credit.duinlab.nl) drafts CRediT contribution statements: assign the 14 roles in a grid, compare co-authors' answers with your draft, and export the statement, JATS4R XML or a contribution heatmap. Runs in the browser and works offline. MIT licensed ([GitHub](https://github.com/simonvanlierde/credit-matrix)).
* [Space Mushroom](https://spacemushroom.com) is a free open materials database (metals, polymers, ceramics, composites, space materials) in which each value is shown with its unit, test conditions, method and source. Data is CC BY 4.0, with CSV downloads, a [dataset repository](https://github.com/simulsarker007/open-materials-database) and a read-only remote MCP server ([repo](https://github.com/simulsarker007/space-mushroom-mcp)).
* [citeparse](https://github.com/un-seen/citeparse) turns pasted reference strings into CSL-JSON or BibTeX with a small model on a laptop CPU, and checks each one on Crossref and OpenAlex to flag wrong or unregistered DOIs and invented citations. 
* [Knovum](https://github.com/madebyzan/knovum) is a local-first AI knowledge workspace that turns scattered notes, PDFs and recordings into connected knowledge, cited answers and finished work. MIT licensed.

-------

* Swedish PhD course ["Tools for reproducible research"](https://nbis-reproducible-research.readthedocs.io/en/latest/). It gives very good pointers.
* [Coursera MOOC on Reproducible Research](https://www.coursera.org/learn/reproducible-research)


## Benchmarks

- [REFUTE](https://huggingface.co/datasets/BGPT-OFFICIAL/refute) — Apache-2.0 benchmark for scientific critique & epistemic calibration on recent (2025–2026) science summaries. Separates critique skill from calibrated truthfulness (falsification, limitations, overclaims, missing-evidence refusal, confidence calibration, planted-flaw detection). [Leaderboard](https://huggingface.co/spaces/BGPT-OFFICIAL/refute-leaderboard) · [Technical report](https://huggingface.co/datasets/BGPT-OFFICIAL/refute/blob/main/TECHNICAL_REPORT.md) · [Integrators](https://huggingface.co/datasets/BGPT-OFFICIAL/refute/blob/main/INTEGRATORS.md)
