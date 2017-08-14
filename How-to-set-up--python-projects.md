Python projects within the MULTIPLY platforms shall follow the following structure:

    repository-name/
        python_package_name/
            __init__.py
            some_file.py
            sub_package_name/
                __init__.py
                some_sub_file.py
        test/
            python_package_name/
                test_some_file.py
                sub_package_name/
                    test_some_sub_file.py
        doc/
        recipe/
            bld.bat
            build.sh
            meta.yaml
        .gitignore
        .travis.yml
        setup.py
        LICENSE
        README.MD

repository_name: The name of the repository. Should contain dashes, not underscores
python_package_name: The pyhon package containing the actual python code. There can be multiple python packages in a repository. As we already distribute functionality across multiple repositories, we can strive to have only one. This might then have sub-packages.
__init__.py: Identifies a directory as python package and collects the modules that shall form the package. Can be empty.
doc: A folder containing documentation about the package. This is optional and should be used for use without interaction with other codes of the MULTIPLY platform. The documentation of the whole MULTIPLY platform shall be contained in multiply-core (every member of the MULTIPLY platform has writing rights).
recipe: This is a recipe for creating a conda package from the python code. This is required to build the package and create environments with correct versions of Python and Python libraries. Mandatory.
.travis.yml: configuration file for using Travis
