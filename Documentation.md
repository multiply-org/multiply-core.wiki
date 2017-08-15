The documentation of the MULTIPLY platform shall be written into the doc folders at multiply-core. The files are in restructuredText-Format ( rst, https://en.wikipedia.org/wiki/ReStructuredText ) . For each component, there shall be 
- a description of what it does
- a specification of its input
- a specification of its output
- a specification of its interfaces (command line and API)
- further requirements, such as dependencies to other software or required ressources

 There also shall be general sections explaining what the MULTIPLY platform is about, how the different components come together, and how it can be set up and used. The structure already exists and there are rst-files for the various components (empty at the time of writing). The documentation can be extended to include more files. It is available online at http://multiply.readthedocs.io/en/latest/ .

The repository managers are responsible for setting up the documentation of their respective components.

Each repository manager is free to create documentation in their repository. To do so, it is advised to use Sphinx ( http://www.sphinx-doc.org/en/stable/ ).