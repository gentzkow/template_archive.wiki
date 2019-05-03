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