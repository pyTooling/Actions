.. _JOBTMPL/Parameters:
.. index::
   single: GitHub Action Reusable Workflow; Parameters Template

Parameters
##########

The ``Parameters`` job template is a workaround for the limitations of GitHub Actions to handle global variables in
GitHub Actions workflows (see `actions/runner#480 <https://github.com/actions/runner/issues/480>`__).

It generates output parameters containing a list of artifact names and a job matrix to be used in later-running jobs.

.. topic:: Features

   * Generate artifact names for various artifacts.
   * Generate a matrix of job combinations as a JSON string made from:

     * systems (Ubuntu, macOS, Windows)
     * architecture (x64-64, aarch64)
     * Python versions (3.9, 3.10, ..., 3.13),
     * Python implementation (CPython, PyPy), and
     * environments (Native, UCRT64, ...).

   * Provide a (default) Python version for other jobs.

.. topic:: Behavior

   1. Delay job execution by :ref:`JOBTMPL/Parameters/Input/pipeline-delay` seconds.
   2. Checkout repository.
   3. Compute the Python version to be used by non-matrix jobs
      (:ref:`JOBTMPL/Parameters/Input/python_version`).
   4. Assemble artifact names using a common prefix derived from Python namespace and package name
      (:ref:`JOBTMPL/Parameters/Input/name`, :ref:`JOBTMPL/Parameters/Input/package_namespace`,
      :ref:`JOBTMPL/Parameters/Input/package_name`).

      Artifact names of disabled steps are set to an empty string, which is how
      :ref:`JOBTMPL/Parameters/Input/documentation_steps` disables documentation jobs downstream.

   5. Compute the job matrix using an embedded Python script
      (:ref:`JOBTMPL/Parameters/Input/python_version_list`, :ref:`JOBTMPL/Parameters/Input/system_list`,
      :ref:`JOBTMPL/Parameters/Input/include_list`, :ref:`JOBTMPL/Parameters/Input/exclude_list`,
      :ref:`JOBTMPL/Parameters/Input/disable_list`) and mark the jobs, which may fail
      (:ref:`JOBTMPL/Parameters/Input/nonblocking_list`).
   6. Verify the generated output parameters and fail on inconsistencies.

.. topic:: Job Execution

   .. image:: ../../_static/pyTooling-Actions-Parameters.png
      :width: 1000px

.. topic:: Dependencies

   * :gh:`actions/checkout`

.. _JOBTMPL/Parameters/Instantiation:

Instantiation
*************

Simple Example
==============

.. grid:: 2

   .. grid-item::
      :columns: 5

      The following instantiation example creates a ``Params`` job derived from job template ``Parameters`` version
      ``@r8``. It only requires a :ref:`JOBTMPL/Parameters/Input/package_name` parameter to create the artifact names.

   .. grid-item::
      :columns: 7

      .. code-block:: yaml

         jobs:
           Params:
             uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
             with:
               package_name: myPackage

           UnitTesting:
             uses: pyTooling/Actions/.github/workflows/UnitTesting.yml@r8
             needs:
               - Params
             with:
               jobs: ${{ needs.Params.outputs.python_jobs }}

Complex Example
===============

.. grid:: 2

   .. grid-item::
      :columns: 5

      The following instantiation example creates 3 jobs from the same template, but with differing input parameters.

      The first ``UnitTestingParams`` job might be used to create a job matrix of unit tests. It creates the cross of
      default systems (Windows, Ubuntu, macOS, macOS-ARM, UCRT64) and the given list of Python versions
      including some mypy versions. In addition a list of excludes (marked as :deletion:`deletions`) and includes
      (marked as :addition:`additions`) is handed over resulting in the following combinations.

      The second ``PerformanceTestingParams`` job might be used to create a job matrix for performance tests. Here a
      pipeline might be limited to the latest two Python versions on a selected list of platforms.

      The third ``PlatformTestingParams`` job might be used to create a job matrix for platform compatibility tests.
      Here a pipeline might be limited to the latest Python version, but all available platforms.

   .. grid-item::
      :columns: 7

      .. code-block:: yaml

         jobs:
           UnitTestingParams:
             uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
             with:
               package_namespace:   myFramework
               package_name:        Extension
               python_version_list: '3.9 3.10 3.11 3.12 pypy-3.10 pypy-3.11'
               system_list:         'ubuntu windows macos macos-arm ucrt64'
               include_list:        'ubuntu:3.13 macos:3.13 macos-arm:3.13'
               exclude_list:        'windows:pypy-3.10 windows:pypy-3.11'

           PerformanceTestingParams:
             uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
             with:
               package_namespace:   myFramework
               package_name:        Extension
               python_version_list: '3.12 3.13'
               system_list:         'ubuntu windows macos macos-arm'

           PlatformTestingParams:
             uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
             with:
               package_namespace:   myFramework
               package_name:        Extension
               python_version_list: '3.13'
               system_list:         'ubuntu windows macos macos-arm clang64 ucrt64'

+--------------------------------+----------------+-----------------+-----------------+-----------------+----------------------------+------------+-------------+-------------------------------+-------------------------------+
| Version                        | 3.9 🔴         | 3.10 🟠         | 3.11 🟡         |    3.12 🟢      | 3.13 🟢                    | 3.14.b1 🟣 | pypy-3.9 🔴 | pypy-3.10 🟠                  | pypy-3.11 🟡                  |
+================================+================+=================+=================+=================+============================+============+=============+===============================+===============================+
| Ubuntu 🐧                      | ubuntu:3.9     | ubuntu:3.10     | ubuntu:3.11     | ubuntu:3.12     | :addition:`ubuntu:3.13`    |            |             | ubuntu:pypy-3.10              | ubuntu:pypy-3.11              |
+--------------------------------+----------------+-----------------+-----------------+-----------------+----------------------------+------------+-------------+-------------------------------+-------------------------------+
| macOS (x86-64) 🍎              | macos:3.9      | macos:3.10      | macos:3.11      | macos:3.12      | :addition:`macos:3.13`     |            |             | macos:pypy-3.10               | macos:pypy-3.11               |
+--------------------------------+----------------+-----------------+-----------------+-----------------+----------------------------+------------+-------------+-------------------------------+-------------------------------+
| macOS (aarch64) 🍏             | macos-arm:3.9  | macos-arm:3.10  | macos-arm:3.11  | macos-arm:3.12  | :addition:`macos-arm:3.13` |            |             | macos:pypy-3.10               | macos:pypy-3.11               |
+--------------------------------+----------------+-----------------+-----------------+-----------------+----------------------------+------------+-------------+-------------------------------+-------------------------------+
| Windows Server 🪟              | windows:3.9    | windows:3.10    | windows:3.11    | windows:3.12    |                            |            |             | :deletion:`windows:pypy-3.10` | :deletion:`windows:pypy-3.11` |
+--------------------------------+----------------+-----------------+-----------------+-----------------+----------------------------+------------+-------------+-------------------------------+-------------------------------+
| Windows Server 🪟 + MSYS 🟪    |                |                 |                 |                 |                            |            |             |                               |                               |
+--------------------------------+----------------+-----------------+-----------------+-----------------+----------------------------+------------+-------------+-------------------------------+-------------------------------+
| Windows Server 🪟 + Clang32 🟫 |                |                 |                 |                 |                            |            |             |                               |                               |
+--------------------------------+----------------+-----------------+-----------------+-----------------+----------------------------+------------+-------------+-------------------------------+-------------------------------+
| Windows Server 🪟 + Clang64 🟧 |                |                 |                 |                 |                            |            |             |                               |                               |
+--------------------------------+----------------+-----------------+-----------------+-----------------+----------------------------+------------+-------------+-------------------------------+-------------------------------+
| Windows Server 🪟 + UCRT64 🟨  |                |                 |                 | ucrt64:3.12     |                            |            |             |                               |                               |
+--------------------------------+----------------+-----------------+-----------------+-----------------+----------------------------+------------+-------------+-------------------------------+-------------------------------+


.. _JOBTMPL/Parameters/Parameters:

Parameter Summary
*****************

.. rubric:: Goto :ref:`input parameters <JOBTMPL/Parameters/Inputs>`

+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| Parameter Name                                       | Required | Type   | Default                                                                    |
+======================================================+==========+========+============================================================================+
| :ref:`JOBTMPL/Parameters/Input/ubuntu_image_version` | no       | string | ``'26.04'``                                                                |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/pipeline-delay`       | no       | number | ``0``                                                                      |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/name`                 | no       | string | ``''``                                                                     |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/package_namespace`    | no       | string | ``''``                                                                     |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/package_name`         | no       | string | ``''``                                                                     |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/python_version`       | no       | string | ``'3.15'``                                                                 |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/python_version_list`  | no       | string | ``'3.11 3.12 3.13 3.14 3.15'``                                             |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/system_list`          | no       | string | ``'ubuntu ubuntu-arm windows windows-arm macos macos-arm ucrt64'``         |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/include_list`         | no       | string | ``''``                                                                     |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/exclude_list`         | no       | string | ``'windows-arm:3.10'``                                                     |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/disable_list`         | no       | string | ``'windows-arm:pypy-3.11 windows-arm:pypy-3.12'``                          |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/nonblocking_list`     | no       | string | ``'macos:* macos-arm:*'``                                                  |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/ubuntu_image`         | no       | string | ``'ubuntu-26.04'``                                                         |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/ubuntu_arm_image`     | no       | string | ``'ubuntu-26.04-arm'``                                                     |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/windows_image`        | no       | string | ``'windows-2025'``                                                         |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/windows_arm_image`    | no       | string | ``'windows-11-arm'``                                                       |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/macos_intel_image`    | no       | string | ``'macos-15-intel'``                                                       |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/macos_arm_image`      | no       | string | ``'macos-15'``                                                             |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/version_file`         | no       | string | ``'__init__.py'``                                                          |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Input/documentation_steps`  | no       | string | ``'all'``                                                                  |
+------------------------------------------------------+----------+--------+----------------------------------------------------------------------------+

.. rubric:: Goto :ref:`secrets <JOBTMPL/Parameters/Secrets>`

This job template needs no secrets.

.. rubric:: Goto :ref:`output parameters <JOBTMPL/Parameters/Outputs>`

+---------------------------------------------------------------------+----------------+-------------------------------------------------------------------+
| Result Name                                                         | Type           | Description                                                       |
+=====================================================================+================+===================================================================+
| :ref:`JOBTMPL/Parameters/Output/python_version`                     | string         |                                                                   |
+---------------------------------------------------------------------+----------------+-------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Output/package_fullname`                   | string         |                                                                   |
+---------------------------------------------------------------------+----------------+-------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Output/package_directory`                  | string         |                                                                   |
+---------------------------------------------------------------------+----------------+-------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Output/package_version_file`               | string         |                                                                   |
+---------------------------------------------------------------------+----------------+-------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Output/package_version`                    | string         |                                                                   |
+---------------------------------------------------------------------+----------------+-------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Output/artifact_basename`                  | string         |                                                                   |
+---------------------------------------------------------------------+----------------+-------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Output/artifact_names`                     | string (JSON)  |                                                                   |
+---------------------------------------------------------------------+----------------+-------------------------------------------------------------------+
| :ref:`JOBTMPL/Parameters/Output/python_jobs`                        | string (JSON)  |                                                                   |
+---------------------------------------------------------------------+----------------+-------------------------------------------------------------------+


.. _JOBTMPL/Parameters/Inputs:

Input Parameters
****************

.. _JOBTMPL/Parameters/Input/pipeline-delay:

pipeline-delay
==============

:Type:            number
:Required:        no
:Default Value:   ``0``
:Possible Values: Any non-negative number of seconds. ``0`` disables the delay.
:Description:     Delay this job's start by the given number of seconds. |br|
                  See :ref:`JOBTMPL/PrepareJob/Input/pipeline-delay` for the rationale.

.. _JOBTMPL/Parameters/Input/ubuntu_image_version:

.. include:: ../_ubuntu_image_version.rst


.. _JOBTMPL/Parameters/Input/name:

name
====

:Type:            string
:Required:        no
:Default Value:   ``''``
:Possible Values: Any valid artifact name.
:Description:     Prefix used to generate artifact names. Usually, the name of the Python package. |br|
                  In case this parameter is an empty string, the artifact prefix is derived from :ref:`JOBTMPL/Parameters/Input/package_name`
                  if the package is a simple Python package, **or** from :ref:`JOBTMPL/Parameters/Input/package_namespace`
                  and :ref:`JOBTMPL/Parameters/Input/package_name`, if the package is a Python namespace package.


.. _JOBTMPL/Parameters/Input/package_namespace:

package_namespace
=================

:Type:            string
:Required:        no
:Default Value:   ``''``
:Possible Values: Any valid Python namespace.
:Description:     In case the package is a Python namespace package, the name of the library's or package's namespace
                  needs to be specified using this parameter. |br|
                  In case of a simple Python package, this parameter must be specified as an empty string (``''``),
                  which is the default. |br|
                  This parameter is used to derive :ref:`JOBTMPL/Parameters/Input/name`, if it's an empty string.
:Example:
                  .. grid:: 2

                     .. grid-item::
                        :columns: 5

                        .. rubric:: Example Instantiation

                        .. code-block:: yaml

                           name: Pipeline

                           jobs:
                             ConfigParams:
                               uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
                               with:
                                 package_namespace: myFramework
                                 package_name:      Extension

                     .. grid-item::
                        :columns: 4

                        .. rubric:: Example Directory Structure

                        .. tree::
                           :root-icon: 📂
                           :node-icon: 📂
                           :leaf-icon: 🐍
                           :icons:     * 📦

                           - :file:`ProjectRoot/`
                             - :file:`myFramework/`
                               - :file:`Extension/`
                                 * :file:`SubPackage/`
                                   - :file:`__init__.py`
                                   - :file:`SubModuleA.py`
                                 - :file:`__init__.py`
                                 - :file:`ModuleB.py`


.. _JOBTMPL/Parameters/Input/package_name:

package_name
============

:Type:            string
:Required:        no
:Default Value:   ``''``
:Possible Values: Any valid Python package name.
:Description:     In case of a simple Python package, this package's name is specified using this parameter. |br|
                  In case the package is a Python namespace package, the parameter
                  :ref:`JOBTMPL/Parameters/Input/package_namespace` must be specified, too. |br|
                  This parameter is used to derive :ref:`JOBTMPL/Parameters/Input/name`, if it's an empty string.
:Example:
                  .. grid:: 2

                     .. grid-item::
                        :columns: 5

                        .. rubric:: Example Instantiation

                        .. code-block:: yaml

                           name: Pipeline

                           jobs:
                             ConfigParams:
                               uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
                               with:
                                 package_name: myPackage

                     .. grid-item::
                        :columns: 4

                        .. rubric:: Example Directory Structure

                        .. tree::
                           :root-icon: 📂
                           :node-icon: 📂
                           :leaf-icon: 🐍
                           :icons:     * 📦

                           - :file:`ProjectRoot/`
                             - :file:`myFramework/`
                               * :file:`SubPackage/`
                                 - :file:`__init__.py`
                                 - :file:`SubModuleA.py`
                               - :file:`__init__.py`
                               - :file:`ModuleB.py`


.. _JOBTMPL/Parameters/Input/python_version:

python_version
==============

:Type:            string
:Required:        no
:Default Value:   ``'3.15'``
:Possible Values: Any valid Python version conforming to the pattern ``<major>.<minor>`` or ``pypy-<major>.<minor>``. |br|
                  See `actions/python-versions - available Python versions <https://github.com/actions/python-versions>`__
                  and `actions/setup-python - configurable Python versions <https://github.com/actions/setup-python>`__.
:Description:     Python version used as default for other jobs requiring a single Python version. |br|
                  In case :ref:`JOBTMPL/Parameters/Input/python_version_list` is an empty string, this version is used
                  to populate the version list.


.. _JOBTMPL/Parameters/Input/python_version_list:

python_version_list
===================

:Type:            string
:Required:        no
:Default Value:   ``'3.11 3.12 3.13 3.14 3.15'``
:Possible Values: A space separated list of valid Python versions conforming to the pattern ``<major>.<minor>`` or
                  ``pypy-<major>.<minor>``. |br|
                  See `actions/python-versions - available Python versions <https://github.com/actions/python-versions>`__
                  and `actions/setup-python - configurable Python versions <https://github.com/actions/setup-python>`__.
:Description:     The list of space-separated Python versions used for Python variation testing.

                  .. include:: ../PythonVersionList.rst


.. _JOBTMPL/Parameters/Input/system_list:

system_list
===========

:Type:            string
:Required:        no
:Default Value:   ``'ubuntu ubuntu-arm windows windows-arm macos macos-arm ucrt64'``
:Possible Values: A space separated list of system names.
:Description:     The list of space-separated systems used for application testing.

                  .. include:: ../SystemList.rst


.. _JOBTMPL/Parameters/Input/include_list:

include_list
============

:Type:            string
:Required:        no
:Default Value:   ``''``
:Possible Values: A space separated list of ``<system>:<python_version>`` tuples.
:Description:     List of space-separated ``<system>:<python_version>`` tuples to be included into the list of test
                  variants.
:Example:
                  .. code-block:: yaml

                     jobs:
                       ConfigParams:
                         uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
                         with:
                           package_name: myPackage
                           include_list: "ubuntu:3.11 macos:3.11"


.. _JOBTMPL/Parameters/Input/exclude_list:

exclude_list
============

:Type:            string
:Required:        no
:Default Value:   ``'windows-arm:3.10'``
:Possible Values: A space separated list of ``<system>:<python_version>`` tuples.
:Description:     List of space-separated ``<system>:<python_version>`` tuples to be excluded from the list of test
                  variants.
:Example:
                  .. code-block:: yaml

                     jobs:
                       ConfigParams:
                         uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
                         with:
                           package_name: myPackage
                           exclude_list: "windows:pypy-3.8 windows:pypy-3.9"


.. _JOBTMPL/Parameters/Input/disable_list:

disable_list
============

:Type:            string
:Required:        no
:Default Value:   ``'windows-arm:pypy-3.11 windows-arm:pypy-3.12'``
:Possible Values: A space separated list of ``<system>:<python_version>`` tuples.
:Description:     List of space-separated ``<system>:<python_version>`` tuples to be temporarily disabled from the list
                  of test variants. |br|
                  Each disabled item creates a warning in the workflow log.
:Warning Example:
                  .. code-block:: yaml

                     jobs:
                       ConfigParams:
                         uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
                         with:
                           package_name: myPackage
                           disable_list: "windows:3.10 windows:3.11"

                  .. image:: ../../_static/GH_Workflow_DisabledJobsWarnings.png
                     :width: 400px


.. _JOBTMPL/Parameters/Input/nonblocking_list:

nonblocking_list
================

:Type:            string
:Required:        no
:Default Value:   ``'macos:* macos-arm:*'``
:Possible Values: A space separated list of ``<system>:<python_version>`` tuples. ``*`` matches any system or any
                  Python version.
:Description:     List of space-separated ``<system>:<python_version>`` tuples, whose jobs may fail without failing
                  the pipeline. |br|
                  Each matching job gets ``"non-blocking": true`` in :ref:`JOBTMPL/Parameters/Output/python_jobs`, which
                  :ref:`JOBTMPL/UnitTesting`, :ref:`JOBTMPL/ApplicationTesting` and :ref:`JOBTMPL/InstallPackage`
                  translate to ``continue-on-error``: such a job is still executed and shown as failed, but the job
                  template's result is ``success``, so release jobs depending on it aren't skipped. |br|
                  By default, all macOS jobs may fail, because macOS runners are scarce. An empty string makes every
                  job blocking again.
:Example:
                  .. code-block:: yaml

                     jobs:
                       ConfigParams:
                         uses: pyTooling/Actions/.github/workflows/Parameters.yml@r9
                         with:
                           package_name:  myPackage
                           nonblocking_list: "macos-arm:* *:pypy-3.11"


.. _JOBTMPL/Parameters/Input/ubuntu_image:

ubuntu_image
============

:Type:            string
:Required:        no
:Default Value:   ``'ubuntu-26.04'``
:Possible Values: See `actions/runner-images - Available Images <https://github.com/actions/runner-images?tab=readme-ov-file#available-images>`__
                  for available Ubuntu image versions.
:Description:     Name of the Ubuntu x86-64 image and version used to run a Ubuntu jobs when selected via :ref:`JOBTMPL/Parameters/Input/system_list`.


.. _JOBTMPL/Parameters/Input/ubuntu_arm_image:

ubuntu_arm_image
================

:Type:            string
:Required:        no
:Default Value:   ``'ubuntu-26.04-arm'``
:Possible Values: See `actions/partner-runner-images - Available Images <https://github.com/actions/partner-runner-images?tab=readme-ov-file#available-images>`__
                  for available Ubuntu ARM image versions.
:Description:     Name of the Ubuntu aarch64 image and version used to run a Ubuntu ARM jobs when selected via :ref:`JOBTMPL/Parameters/Input/system_list`.


.. _JOBTMPL/Parameters/Input/windows_image:

windows_image
=============

:Type:            string
:Required:        no
:Default Value:   ``'windows-2025'``
:Possible Values: See `actions/runner-images - Available Images <https://github.com/actions/runner-images?tab=readme-ov-file#available-images>`__
:Description:     Name of the Windows Server x86-64 image and version used to run a Windows jobs when selected via :ref:`JOBTMPL/Parameters/Input/system_list`.


.. _JOBTMPL/Parameters/Input/windows_arm_image:

windows_arm_image
=================

:Type:            string
:Required:        no
:Default Value:   ``'windows-11-arm'``
:Possible Values: See `actions/partner-runner-images - Available Images <https://github.com/actions/partner-runner-images?tab=readme-ov-file#available-images>`__
:Description:     Name of the Windows aarch64 image and version used to run a Windows ARM jobs when selected via :ref:`JOBTMPL/Parameters/Input/system_list`.


.. _JOBTMPL/Parameters/Input/macos_intel_image:

macos_intel_image
=================

:Type:            string
:Required:        no
:Default Value:   ``'macos-15-intel'``
:Possible Values: See `actions/runner-images - Available Images <https://github.com/actions/runner-images?tab=readme-ov-file#available-images>`__
:Description:     Name of the macOS x86-64 image and version used to run a macOS Intel jobs when selected via :ref:`JOBTMPL/Parameters/Input/system_list`.


.. _JOBTMPL/Parameters/Input/macos_arm_image:

macos_arm_image
===============

:Type:            string
:Required:        no
:Default Value:   ``'macos-15'``
:Possible Values: See `actions/runner-images - Available Images <https://github.com/actions/runner-images?tab=readme-ov-file#available-images>`__
:Description:     Name of the macOS aarch64 image and version used to run a macOS ARM jobs when selected via :ref:`JOBTMPL/Parameters/Input/system_list`.


.. _JOBTMPL/Parameters/Input/version_file:

version_file
============

:Type:            string
:Required:        no
:Default Value:   ``'__init__.py'``
:Possible Values: Any path relative to the package directory.
:Description:     Module inside the package that carries the ``__version__`` variable. |br|
                  Reported back as :ref:`JOBTMPL/Parameters/Output/package_version_file`, and the version found there as
                  :ref:`JOBTMPL/Parameters/Output/package_version`. Both are used by the version check of
                  :ref:`JOBTMPL/CompletePipeline`.

.. _JOBTMPL/Parameters/Input/documentation_steps:

documentation_steps
===================

:Type:            string
:Required:        no
:Default Value:   ``'all'``
:Possible Values: A space separated list of ``none``, ``html``, ``latex``, ``pdf``, ``pages``, ``asset`` or ``all``.
:Description:     Documentation steps the pipeline will run. |br|
                  This parameter does not run anything itself - it decides which documentation artifact names are
                  generated. A step that is not listed gets an empty artifact name, which disables the corresponding
                  job. ``none`` clears the whole set.

.. _JOBTMPL/Parameters/Secrets:

Secrets
*******

This job template needs no secrets.


.. _JOBTMPL/Parameters/Outputs:

Outputs
*******

.. _JOBTMPL/Parameters/Output/python_version:

python_version
==============

:Type:            string
:Default Value:   ``'3.15'``
:Possible Values: Any valid Python version conforming to the pattern ``<major>.<minor>`` or ``pypy-<major>.<minor>``.
:Description:     Returns

                  A single string parameter representing the default Python version that should be used across multiple jobs in the same
                  pipeline.

                  Such a parameter is needed as a workaround, because GitHub Actions doesn't support proper handling of global pipeline
                  variables. Thus, this job is used to compute an output parameter that can be reused in other jobs.
:Example:
                  .. code-block:: yaml

                     jobs:
                       Params:
                         uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
                         with:
                           name: pyTooling

                       CodeCoverage:
                         uses: pyTooling/Actions/.github/workflows/CoverageCollection.yml@r8
                         needs:
                           - Params
                         with:
                           python_version: ${{ needs.Params.outputs.python_version }}


.. _JOBTMPL/Parameters/Output/package_fullname:

package_fullname
================

:Type:            string
:Description:     Returns the full package name composed from :ref:`JOBTMPL/Parameters/Input/package_namespace`
                  and :ref:`JOBTMPL/Parameters/Input/package_name`.
:Example:         ``myFramework.Extension``


.. _JOBTMPL/Parameters/Output/package_directory:

package_directory
=================

:Type:            string
:Description:     Returns the full package path composed from :ref:`JOBTMPL/Parameters/Input/package_namespace`
                  and :ref:`JOBTMPL/Parameters/Input/package_name`.
:Example:         ``myFramework/Extension``


.. _JOBTMPL/Parameters/Output/artifact_basename:

artifact_basename
=================

:Type:            string
:Description:     Returns the basename (prefix) of all :ref:`artifact names <JOBTMPL/Parameters/Output/artifact_names>` |br|.
                  The basename is either :ref:`JOBTMPL/Parameters/Input/name` if set, otherwise its
                  :ref:`JOBTMPL/Parameters/Output/package_fullname`.
:Example:         ``myFramework.Extension``


.. _JOBTMPL/Parameters/Output/artifact_names:

artifact_names
==============

:Type:            string (JSON)
:Description:     Returns a JSON dictionary of artifact names sharing a common prefix (see :ref:`JOBTMPL/Parameters/Input/name`). |br|
                  As artifacts are handed from jo to job, a consistent naming scheme is advised to avoid duplications
                  and naming artifacts by hand. This technique solves again the problem of global variables in GitHub
                  Action YAMl files and the need for assigning the same value (here artifact name) to multiple jobs
                  templates.

                  The supported artifacts are:

                  :unittesting_xml:        UnitTesting XML summary report
                  :unittesting_html:       UnitTesting HTML summary report
                  :perftesting_xml:        PerformanceTesting XML summary report
                  :benchtesting_xml:       Benchmarking XML summary report
                  :apptesting_xml:         ApplicationTesting XML summary report
                  :codecoverage_sqlite:    Code Coverage internal database (SQLite)
                  :codecoverage_xml:       Code Coverage Cobertura XML report
                  :codecoverage_json:      Code Coverage Coverage.py JSON report
                  :codecoverage_html:      Code Coverage HTML report
                  :statictyping_cobertura: Static Type Checking Cobertura XML report
                  :statictyping_junit:     Static Type Checking JUnit XML report
                  :statictyping_html:      Static Type Checking HTML report
                  :package_all:            Packaged Python project (multiple formats)
                  :documentation_html:     Documentation in HTML format
                  :documentation_latex:    Documentation in LaTeX format
                  :documentation_pdf:      Documentation in PDF format
:Example:
                  .. code-block:: yaml

                     jobs:
                       Params:
                         uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
                         with:
                           name: pyTooling

                       Coverage:
                         uses: pyTooling/Actions/.github/workflows/UnitTesting.yml@r8
                         needs:
                           - Params
                         with:
                           unittest_xml_artifact: ${{ fromJson(needs.Params.outputs.artifact_names).unittesting_xml }}


.. _JOBTMPL/Parameters/Output/python_jobs:

python_jobs
===========

:Type:            string (JSON)
:Description:     Returns a JSON array of job descriptions, wherein each job description is a dictionary providing the
                  following key-value pairs:

                  :sysicon:      icon to display
                  :system:       name of the system
                  :runs-on:      virtual machine image and base operating system
                  :runtime:      name of the runtime environment if not running natively on the VM image
                  :shell:        name of the shell
                  :pyicon:       icon for CPython or pypy
                  :python:       Python version
                  :envname:      full name of the selected environment
                  :non-blocking: ``true``, if the job may fail without failing the pipeline
                                 (:ref:`JOBTMPL/Parameters/Input/nonblocking_list`)
:Example:
                  .. code-block:: yaml

                     jobs:
                       Params:
                         uses: pyTooling/Actions/.github/workflows/Parameters.yml@r8
                         with:
                           name: pyDummy

                       UnitTesting:
                         uses: pyTooling/Actions/.github/workflows/UnitTesting.yml@r8
                         needs:
                           - Params
                         with:
                           jobs: ${{ needs.Params.outputs.python_jobs }}
:Usage:           The generated JSON array can be unpacked using the ``fromJson(...)`` function in a job's matrix
                  ``strategy:matrix:include`` like this:

                  .. code-block:: yaml

                     name: Unit Testing (Matrix)

                     on:
                       workflow_call:
                         inputs:
                           jobs:
                             required: true
                             type: string

                     jobs:
                       UnitTesting:
                         name: ${{ matrix.sysicon }} ${{ matrix.pyicon }} Unit Tests using Python ${{ matrix.python }}
                         runs-on: ${{ matrix.runs-on }}
                         strategy:
                           matrix:
                             include: ${{ fromJson(inputs.jobs) }}
                         defaults:
                           run:
                             shell: ${{ matrix.shell }}
                         steps:
                           - name: 🐍 Setup Python ${{ matrix.python }}
                             if: matrix.system != 'msys2'
                             uses: actions/setup-python@v7
                             with:
                               python-version: ${{ matrix.python }}
:Debugging:       The job prints debugging information like system |times| Python version |times| environment
                  combinations as well as the generated JSON array in the job's log.

                  .. code-block:: json

                     [
                       {"sysicon": "🐧",   "system": "ubuntu",      "runs-on": "ubuntu-26.04",     "runtime": "native", "shell": "bash",      "pyicon": "🔴", "python": "3.11", "envname": "Linux (x86-64)",                  "non-blocking": false },
                       {"sysicon": "🐧",   "system": "ubuntu",      "runs-on": "ubuntu-26.04",     "runtime": "native", "shell": "bash",      "pyicon": "🟠", "python": "3.12", "envname": "Linux (x86-64)",                  "non-blocking": false },
                       {"sysicon": "🐧",   "system": "ubuntu",      "runs-on": "ubuntu-26.04",     "runtime": "native", "shell": "bash",      "pyicon": "🟡", "python": "3.13", "envname": "Linux (x86-64)",                  "non-blocking": false },
                       {"sysicon": "🐧",   "system": "ubuntu",      "runs-on": "ubuntu-26.04",     "runtime": "native", "shell": "bash",      "pyicon": "🟢", "python": "3.14", "envname": "Linux (x86-64)",                  "non-blocking": false },
                       {"sysicon": "🐧",   "system": "ubuntu",      "runs-on": "ubuntu-26.04",     "runtime": "native", "shell": "bash",      "pyicon": "🟢", "python": "3.15", "envname": "Linux (x86-64)",                  "non-blocking": false },
                       {"sysicon": "⛄",   "system": "ubuntu-arm",  "runs-on": "ubuntu-26.04-arm", "runtime": "native", "shell": "bash",      "pyicon": "🔴", "python": "3.11", "envname": "Linux (aarch64)",                 "non-blocking": false },
                       {"sysicon": "⛄",   "system": "ubuntu-arm",  "runs-on": "ubuntu-26.04-arm", "runtime": "native", "shell": "bash",      "pyicon": "🟠", "python": "3.12", "envname": "Linux (aarch64)",                 "non-blocking": false },
                       {"sysicon": "⛄",   "system": "ubuntu-arm",  "runs-on": "ubuntu-26.04-arm", "runtime": "native", "shell": "bash",      "pyicon": "🟡", "python": "3.13", "envname": "Linux (aarch64)",                 "non-blocking": false },
                       {"sysicon": "⛄",   "system": "ubuntu-arm",  "runs-on": "ubuntu-26.04-arm", "runtime": "native", "shell": "bash",      "pyicon": "🟢", "python": "3.14", "envname": "Linux (aarch64)",                 "non-blocking": false },
                       {"sysicon": "⛄",   "system": "ubuntu-arm",  "runs-on": "ubuntu-26.04-arm", "runtime": "native", "shell": "bash",      "pyicon": "🟢", "python": "3.15", "envname": "Linux (aarch64)",                 "non-blocking": false },
                       {"sysicon": "🪟",   "system": "windows",     "runs-on": "windows-2025",     "runtime": "native", "shell": "pwsh",      "pyicon": "🔴", "python": "3.11", "envname": "Windows (x86-64)",                "non-blocking": false },
                       {"sysicon": "🪟",   "system": "windows",     "runs-on": "windows-2025",     "runtime": "native", "shell": "pwsh",      "pyicon": "🟠", "python": "3.12", "envname": "Windows (x86-64)",                "non-blocking": false },
                       {"sysicon": "🪟",   "system": "windows",     "runs-on": "windows-2025",     "runtime": "native", "shell": "pwsh",      "pyicon": "🟡", "python": "3.13", "envname": "Windows (x86-64)",                "non-blocking": false },
                       {"sysicon": "🪟",   "system": "windows",     "runs-on": "windows-2025",     "runtime": "native", "shell": "pwsh",      "pyicon": "🟢", "python": "3.14", "envname": "Windows (x86-64)",                "non-blocking": false },
                       {"sysicon": "🪟",   "system": "windows",     "runs-on": "windows-2025",     "runtime": "native", "shell": "pwsh",      "pyicon": "🟢", "python": "3.15", "envname": "Windows (x86-64)",                "non-blocking": false },
                       {"sysicon": "🏢",   "system": "windows-arm", "runs-on": "windows-11-arm",   "runtime": "native", "shell": "pwsh",      "pyicon": "🔴", "python": "3.11", "envname": "Windows (aarch64)",               "non-blocking": false },
                       {"sysicon": "🏢",   "system": "windows-arm", "runs-on": "windows-11-arm",   "runtime": "native", "shell": "pwsh",      "pyicon": "🟠", "python": "3.12", "envname": "Windows (aarch64)",               "non-blocking": false },
                       {"sysicon": "🏢",   "system": "windows-arm", "runs-on": "windows-11-arm",   "runtime": "native", "shell": "pwsh",      "pyicon": "🟡", "python": "3.13", "envname": "Windows (aarch64)",               "non-blocking": false },
                       {"sysicon": "🏢",   "system": "windows-arm", "runs-on": "windows-11-arm",   "runtime": "native", "shell": "pwsh",      "pyicon": "🟢", "python": "3.14", "envname": "Windows (aarch64)",               "non-blocking": false },
                       {"sysicon": "🏢",   "system": "windows-arm", "runs-on": "windows-11-arm",   "runtime": "native", "shell": "pwsh",      "pyicon": "🟢", "python": "3.15", "envname": "Windows (aarch64)",               "non-blocking": false },
                       {"sysicon": "🍎",   "system": "macos",       "runs-on": "macos-15-intel",   "runtime": "native", "shell": "bash",      "pyicon": "🔴", "python": "3.11", "envname": "macOS (x86-64)",                  "non-blocking": true  },
                       {"sysicon": "🍎",   "system": "macos",       "runs-on": "macos-15-intel",   "runtime": "native", "shell": "bash",      "pyicon": "🟠", "python": "3.12", "envname": "macOS (x86-64)",                  "non-blocking": true  },
                       {"sysicon": "🍎",   "system": "macos",       "runs-on": "macos-15-intel",   "runtime": "native", "shell": "bash",      "pyicon": "🟡", "python": "3.13", "envname": "macOS (x86-64)",                  "non-blocking": true  },
                       {"sysicon": "🍎",   "system": "macos",       "runs-on": "macos-15-intel",   "runtime": "native", "shell": "bash",      "pyicon": "🟢", "python": "3.14", "envname": "macOS (x86-64)",                  "non-blocking": true  },
                       {"sysicon": "🍎",   "system": "macos",       "runs-on": "macos-15-intel",   "runtime": "native", "shell": "bash",      "pyicon": "🟢", "python": "3.15", "envname": "macOS (x86-64)",                  "non-blocking": true  },
                       {"sysicon": "🍏",   "system": "macos-arm",   "runs-on": "macos-15",         "runtime": "native", "shell": "bash",      "pyicon": "🔴", "python": "3.11", "envname": "macOS (aarch64)",                 "non-blocking": true  },
                       {"sysicon": "🍏",   "system": "macos-arm",   "runs-on": "macos-15",         "runtime": "native", "shell": "bash",      "pyicon": "🟠", "python": "3.12", "envname": "macOS (aarch64)",                 "non-blocking": true  },
                       {"sysicon": "🍏",   "system": "macos-arm",   "runs-on": "macos-15",         "runtime": "native", "shell": "bash",      "pyicon": "🟡", "python": "3.13", "envname": "macOS (aarch64)",                 "non-blocking": true  },
                       {"sysicon": "🍏",   "system": "macos-arm",   "runs-on": "macos-15",         "runtime": "native", "shell": "bash",      "pyicon": "🟢", "python": "3.14", "envname": "macOS (aarch64)",                 "non-blocking": true  },
                       {"sysicon": "🍏",   "system": "macos-arm",   "runs-on": "macos-15",         "runtime": "native", "shell": "bash",      "pyicon": "🟢", "python": "3.15", "envname": "macOS (aarch64)",                 "non-blocking": true  },
                       {"sysicon": "🪟🟨", "system": "msys2",       "runs-on": "windows-2025",     "runtime": "UCRT64", "shell": "msys2 {0}", "pyicon": "🟢", "python": "3.14", "envname": "Windows+MSYS2 (x86-64) - UCRT64", "non-blocking": false }
                     ]


.. _JOBTMPL/Parameters/Output/package_version_file:

package_version_file
====================

:Type:            string
:Possible Values: A path such as ``'pyTooling/__init__.py'``.
:Description:     Path to the package module carrying the ``__version__`` variable, assembled from the package
                  directory and :ref:`JOBTMPL/Parameters/Input/version_file`. |br|
                  Empty, if that file doesn't exist.

.. _JOBTMPL/Parameters/Output/package_version:

package_version
===============

:Type:            string
:Possible Values: A version such as ``'8.0.0'``, or ``''``.
:Description:     Value of the ``__version__`` variable in :ref:`JOBTMPL/Parameters/Output/package_version_file`,
                  extracted with :func:`pyTooling.Packaging.extractVersionInformation`. |br|
                  Empty, if there is no version file or it has no ``__version__`` variable; a warning names the reason.

.. _JOBTMPL/Parameters/Optimizations:

Optimizations
*************

This template offers no optimizations (reduced job runtime).

Nontheless, the generated output :ref:`JOBTMPL/Parameters/Output/python_jobs` is influenced by many input parameters
generating :math:`N^2` many Python job combinations, which in turn will influence the overall pipeline runtime and how many
jobs (parallel VMs) are needed to execute the matrix.

.. hint::

   Some VM images (macOS, Windows) have parallelism limitations and run slower then Ubuntu-based jobs. Additionally,
   environments like MSYS2 require an additional setup time increasing a jobs runtime significantly.
