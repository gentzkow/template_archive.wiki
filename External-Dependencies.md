External dependencies refer to any file outside the repository that the code uses as an input. For instance, this can include data files that are too large to be committed directly. Robustly documenting external dependencies is one of our [golden rules](https://github.com/gentzkow/template/wiki/Repository-Structure#golden-rule-3-all-external-dependencies-must-be-robustly-documented) and users should pay special attention to understanding the procedure for this and making sure it is followed faithfully.

## External code libraries
Frequently, producing output requires using code libraries that do not come with the standard installation of a software. External code libraries should be properly documented to guarantee replicability. 

Python and R libraries supported by [conda](https://anaconda.org/anaconda/repo) or [PyPI](https://pypi.org/) (`pip`) can be included to the project conda environment by adding them to `setup/conda_env.yaml`. Stata libraries supported by [SSC](https://www.stata.com/support/ssc-installation/) can be installed by adding the library names to `setup/download_stata_ado.do` and running the do file.

For code libraries unsupported by official software repositories, save the code library to `/lib/`. Code libraries saved in `/lib/` should contain a `README.txt` containing provenance information.

## External files
The paths to all external files should be specified in `config_user.yaml`. **No script in a module should ever reference a path to an external file directly**. Instead, a module's build script should create symbolic links to the relevant external files in the module's `/external/` directory using the paths specified in `config_user.yaml`. Code in the module can then reference the links in `/external/`.

When specifying external files in `config_user.yaml`, the paths should point to the top level directory containing the external files. Additional pathing to individual files/subdirectories should instead be specified when creating symbolic links within a build script. The motivation behind this is to accurately reflect that it is the location of the top level directory, not the contents of the top level directory, that is user-specific.

#### Example

Suppose you want to use external data from Dropbox in a module. First, you would add the Dropbox path to your `config_user.yaml`. In this case, we will add the Dropbox path to the key `dropbox`.

![example-1](https://user-images.githubusercontent.com/40323298/61429168-1038b700-a8da-11e9-8b8a-a25b784cb032.PNG)

Then, in the module you wish to use the external data, include in the `external.txt` file the following line:

![example-2](https://user-images.githubusercontent.com/40323298/60401152-34eb0b80-9b32-11e9-8825-fa20d1586a70.PNG)

Our source is `{dropbox}`. The curly brackets here tell the `make.py` script to substitute `{dropbox}` for the value under the key `dropbox` in `config_user.yaml` (in this case `path_to_dropbox`). Had our source been `{dropbox}/folder/`, then the `make.py` script would use `path_to_dropbox/folder` as the source.

Our destination is `dropbox`. This creates a symbolic link in `external` called `dropbox` that references the source (in this case `path_to_dropbox`, though more concretely something like `/Users/<username>/Dropbox/`) 

Now run your `make.py` script, which will generate the appropriate symbolic link.

![example-3](https://user-images.githubusercontent.com/40323298/60401151-34eb0b80-9b32-11e9-91ff-a716c869d600.PNG)

Now, when you want to reference `/Users/<username>/Dropbox/path/to/file`, use `external/dropbox/path/to/file`.

## External Outputs

It is possible that you may wish to save the outputs of your project external to its Github repository (e.g., on Dropbox). When saving an external output, it is important to **always** record the following information: (i) in the external directory where the output file is saved, include documentation containing when the file was saved as well as the repository and commit hash used to generate it, (ii) in the repository generating the output file, include documentation containing where the file is externally saved as well as its size and last modification date.

### Output Local
A specific instance of needing external outputs is when a module creates a large intermediate file that must be stored outside of Github. A general rule of thumb is that any intermediate file over 100 megabytes should be stored outside of Github. The following protocol should be used:

1. In the module, save the large intermediate file in subdirectory `/output_local/`.
2. Manually save the large intermediate file outside of the repository (e.g., on Dropbox), making sure to save the required documentation.
3. For any downstream modules that use the large intermediate file, follow standard procedure for using an [external file as a dependency](https://github.com/gentzkow/template/wiki/External-Dependencies#External-Files). Do not reference to the file in `/output_local/`.

ADD DISCUSSION [HERE](https://github.com/gentzkow/template/issues/21#issuecomment-491928277)