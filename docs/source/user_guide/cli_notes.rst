Introduction
================

The Command Line Interface (CLI) makes cryoCAT functions directly accessible in the terminal. 
This has the advantage of allowing integration of such functions into shell scripts, which is useful for automating analysis pipelines.

The CLI is organized with one command per module, prepended by the `cc_` prefix, and one subcommand per function. To list all subcommands for a given module, run the following:

.. code-block:: bash

    cc_<module> --help

To list the arguments for a given subcommand, run the following:

.. code-block:: bash

    cc_<module> <subcommand> --help

The following commands are currently available, once cryoCAT is installed: `cc_cryomotl`, `cc_cryowedge`, `cc_cryomap`, `cc_cryomask`, `cc_mdoc`, `cc_tiltstack`, `cc_geom`, `cc_tmana`, `cc_segana`.

Writing a Python call as a command
----------------------------------

The structure of a CLI command is similar to the one of the respective Python call:

- Parameter names become flags with the same name (with some exceptions, see below): ``particle_diameter=`` becomes ``--particle_diameter``;
- Unless specified, optional parameters keep their Python defaults.
- Errors in the arguments exit with code 2.

**Notes on particle lists I/O**

- Functions in ``cc_cryomotl`` read ``--input_motl`` and write the output in ``--output_motl``;
- To set the format of the input and the output motl, specify ``--input_type``` and ``--output_type``, respectively. Please note that these flags do not apply to converters;
- Relion-specific options that would be passed within ``load_kwargs`` or ``write_kwargs`` are handled via flags with ``--input_*`` and ``--output_*`` prefixes, respectively.
- Amongst those parsed via ``load_kwargs``, ``optics_data`` is not supported.

**Writing values on the command line**

.. list-table::
   :header-rows: 1
   :widths: 35 60

   * - Kind of value
     - How to write it
   * - Numbers, text, paths
     - ``--radius 10``, ``--scores_map scores_1.em``
   * - True / False
     - ``--output_write_kwargs False``
   * - Tomogram size, rotations
     - separated by commas, or a file path: ``--tomo_dim 5760,4092,1800``
   * - Box sizes and centres
     - separated by spaces: ``--mask_size 64 64 64``
   * - Fixed choices
     - ``--angles_order zxz``; the allowed values are shown in ``--help``
   * - Name–value pairs (python dictionaries)
     - ``--output_extra_columns object_id=ccObjectId,geom2=ccGeom2``
   * - ``$`` patterns 
     - 	single quotes: ``--output_tomo_format '$xxx.tomostar'``


Example for cryomask:

.. code-block:: python

    from cryocat.core.cryomask import *
    spherical_mask = spherical_mask(120, radius=30, center=(70,70,70), output_path="path/to/mask.mrc", pixel_size=2.414)


.. code-block:: bash

    cc_cryomask spherical_mask --mask_size 120 --radius 30 --center 70 70 70 --output_path path/to/mask.mrc --pixel_size 2.414


Example for cryomotl:

.. code-block:: python

    from cryocat.core.cryomotl import *
    star_file = RelionMotl("path/to/input.star", pixel_size=9.656, version=3.0, binning=4, tomo_format="$xxx.tomostar")
    star_file.randomize_angles()
    #write out the file with randomized Euler angles without changing the Relion version
    star_file.write_out("path/to/output.star", write_optics=False, tomo_format="$xxx.tomostar", version=3.0, binning=4, pixel_size=9.656)
    

.. code-block:: bash

    cc_cryomotl randomize_angles --input_motl path/to/input.star --input_type relion --input_version 3.0 --input_pixel_size 9.656 --input_binning 4 --input_tomo_format '$xxx.tomostar' --output_type relion --output_version 3.0 --output_tomo_format '$xxx.tomostar' --output_write_optics False --output_motl path/to/output.star

Additional examples are provided in other user guides (see ["Inputs preparation and output evaluation for template matching"](./inputs_output_tm.ipynb), [Wedge list basics](./wedgelist_basics.ipynb)).
