## Config
`config.yaml` specifies the minimum required applications to initialize the repository. By default, this includes the following applications:

   - git-lfs
   - LyX
   - R
   - Stata

All required applications must be installed and setup for command line usage. If not, an error message will be raised when attempting to run `setup_repository.py`.

`config_user.yaml` specifies local settings for the user. This includes the following.

1. **External dependencies**: Any files external to the repository should be specified in `config_user.yaml`. Furthermore, any reference to external files in code should be made via an import of `config_user.yaml`.

    The following protocol for external dependencies should ideally be used:

    * Specify external dependencies in `config_user.yaml`.

    * Create symbolic links to external dependencies using `gslab_make.link_externals`.

    * Reference external dependencies via symbolic links in `/external/` as opposed to actual path.

When specifying external dependencies in `config_user.yaml`, refer to the top level directory containing the external dependencies. Additional pathing to individual files/subdirectories should instead be specified when creating symbolic links.

2. **Executable names**: Required applications may be setup for command line usage on your computer with a different executable name from the default. If so, specify the correct executable name in `config_user.yaml`

## External Dependencies
External dependencies refer to any file outside the repository that the code uses as an input. For instance, this can include data files that are too large to be committed directly. Robustly documenting external dependencies is one of our [golden rules](https://github.com/gentzkow/template/wiki/Repository-Structure#golden-rule-3-all-external-dependencies-must-be-robustly-documented) and users should pay special attention to understanding the procedure for this and making sure it is followed faithfully.

The paths to all external dependencies should be specified in `config_user.yaml`. **No script in a module should ever reference a path to an external file directly**. Instead, a module's build script should create symbolic links to the relevant external files in the module's `/external/` directory using the paths specified in `config_user.yaml`. Code in the module can then reference the links in `/external/`.

When specifying external dependencies in `config_user.yaml`, the paths should point to  the top level directory containing the external dependencies. Additional pathing to individual files/subdirectories should instead be specified when creating symbolic links within a build script. The motivation behind this is to accurately reflect that it is the location of the top level directory, not the contents of the top level directory, that is user-specific.

#### Output Local
A specific instance of external dependencies is when a module creates a large intermediate file that must be stored outside of Github. The following protocol should be used:

- In the module, save the large intermediate file in subdirectory `/output_local/`.
- Manually store the large intermediate file outside of Github (e.g., on Dropbox), making sure to document when the file was stored as well as the hash of the commit used to generate it.
- For any downstream modules that use the large intermediate file, follow standard procedure for using an external dependency. Do not reference to the file in `/output_local/`.