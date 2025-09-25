Red Pitaya SPGD locking helper
==============================

This guide explains how to run ``examples/red_pitaya_spgd_lock.py`` inside an
IDE such as PyCharm and how to take advantage of the automatic parameter
refinement that is built into the example script.

Running the script from PyCharm
-------------------------------

1. **Open the repository**: choose *File → Open…* inside PyCharm and select the
   root of this project (the folder that contains ``pyproject.toml``).
2. **Create a virtual environment**: when PyCharm offers to create a virtual
   environment, accept the prompt and then run ``pip install -r requirements.txt``
   in the integrated terminal to install the dependencies needed by the example
   script (``numpy``, ``scipy``, ``matplotlib`` and ``pyvisa-py`` for SCPI).
3. **Add a run configuration**: open *Run → Edit Configurations…*, click the
   ``+`` button, choose *Python*, set the *Script path* to
   ``examples/red_pitaya_spgd_lock.py`` and fill the *Parameters* field with the
   command-line arguments you normally pass in the terminal, e.g.
   ``--host 192.168.1.100 --iterations 600 --auto-tune``.  Use ``--simulate`` in
   place of ``--host`` if you want to exercise the software backend without
   hardware.
4. **Select the Python interpreter**: pick the virtual environment from step 2
   as the *Python interpreter* for the run configuration.
5. **Launch**: press the green *Run* button.  The console inside PyCharm will
   show the same textual summary as the command line, and enabling the
   ``--plot`` option will open the live dashboard with the detector trace,
   transfer function and noise spectrum.

Using configuration files
-------------------------

If you prefer to keep the experiment settings under version control, create a
JSON file with the desired command-line arguments and load it with
``--config``.  The repository already provides
``examples/red_pitaya_spgd_lock_config.json`` which enables the simulator,
auto-tuning and plotting:

.. code-block:: bash

   python examples/red_pitaya_spgd_lock.py \
       --config examples/red_pitaya_spgd_lock_config.json

Any argument specified in the file can still be overridden on the command
line.  For example ``--host 192.168.1.100`` will force hardware access even if
the configuration defaults to ``"simulate": true``.

The file also supports an ``auto_stages`` list where each entry specifies the
``iterations``, ``gain_scale`` and ``perturbation_scale`` for a tuning stage.
This makes it easy to experiment with custom schedules—edit the JSON, re-run the
script and, if needed, disable the preset with ``--no-auto-tune``.

Automatic tuning of SPGD parameters
-----------------------------------

The SPGD algorithm already learns the optimal actuator voltages by comparing
perturbed measurements, but choosing a good perturbation amplitude and loop gain
speeds up convergence.  The script can manage this automatically when you pass
``--auto-tune``.  In that mode the total number of iterations is split across a
sequence of stages whose perturbation amplitudes and gains shrink geometrically,
providing coarse acquisition at the beginning and fine polishing towards the
end.

``--auto-tune-stages`` controls how many refinement stages are used (three by
default).  The console output and the metric plot highlight the stage
boundaries, making it easy to see how the loop evolves.

For completely hands-off operation you can start with::

    python examples/red_pitaya_spgd_lock.py --host 192.168.1.100 \
        --iterations 600 --auto-tune --plot

or, when no hardware is connected::

    python examples/red_pitaya_spgd_lock.py --simulate --auto-tune --plot

Both commands run the lock, gather the transfer function and residual noise, and
present the results in the combined matplotlib dashboard.
