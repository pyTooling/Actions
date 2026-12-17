.. _JOBTMPL/PublishToGitHubPages:
.. index::
   single: GitHub Pages; PublishToGitHubPages Template
   single: delete-artifact; PublishToGitHubPages Template
   single: GitHub Action Reusable Workflow; PublishToGitHubPages Template

PublishToGitHubPages
####################

This job template publishes HTML content from artifacts of other jobs to GitHub Pages.

.. topic:: Features

   * Merge up to three artifacts into a single website: the documentation at the root, the code coverage report at
     :file:`/coverage` and the static typing report at :file:`/typing`.
   * Deploy the result to GitHub Pages using GitHub's deployment actions.
   * Skip the deployment for ``pull_request`` events, so a pull-request cannot overwrite the published site.
   * Optionally delete the GitHub Pages artifact afterwards.


.. topic:: Behavior

   1. Download the HTML documentation artifact (:ref:`JOBTMPL/PublishToGitHubPages/Input/doc`).
   2. Optionally download the code coverage report artifact into :file:`coverage/`
      (:ref:`JOBTMPL/PublishToGitHubPages/Input/coverage`).
   3. Optionally download the static typing report artifact into :file:`typing/`
      (:ref:`JOBTMPL/PublishToGitHubPages/Input/typing`).
   4. Delete a left-over GitHub Pages artifact from a previous run
      (:ref:`JOBTMPL/PublishToGitHubPages/Input/pages`).
   5. Upload the merged directory as a GitHub Pages artifact
      (:ref:`JOBTMPL/PublishToGitHubPages/Input/pages`).
   6. Deploy that artifact to GitHub Pages. If the deployment fails, it's retried up to two times, each 10 seconds
      later: the deployment may not find the artifact uploaded a moment before (``No artifacts named "github-pages"``).
   7. Delete the GitHub Pages artifact (:ref:`JOBTMPL/PublishToGitHubPages/Input/cleanup`).

   .. note::

      The job merges up to three artifacts into a single website: the documentation at the root, the code
      coverage report at :file:`/coverage` and the static typing report at :file:`/typing`.

   .. attention::

      Steps 5 to 7 are skipped for ``pull_request`` events, because a pull-request must not overwrite the
      published site. The repository's GitHub Pages source has to be set to *GitHub Actions*.

.. topic:: Job Execution

   .. image:: ../../_static/pyTooling-Actions-PublishToGitHubPages.png
      :width: 500px

.. topic:: Dependencies

   * :gh:`pyTooling/download-artifact`

     * :gh:`actions/download-artifact`

   * :gh:`actions/upload-pages-artifact`
   * :gh:`actions/deploy-pages`
   * :gh:`geekyeggo/delete-artifact`

.. _JOBTMPL/PublishToGitHubPages/Instantiation:

Instantiation
*************

.. grid:: 2

   .. grid-item::
      :columns: 5

      .. rubric:: Simple Example

      .. code-block:: yaml

         jobs:
           BuildTheDocs:
             # ...

           PublishToGitHubPages:
             uses: pyTooling/Actions/.github/workflows/PublishToGitHubPages.yml@r8
             needs:
               - BuildTheDocs
             with:
               doc: Documentation

   .. grid-item::
      :columns: 5

      .. rubric:: Complex Example

      .. code-block:: yaml

         jobs:
           PublishToGitHubPages:
             uses: pyTooling/Actions/.github/workflows/PublishToGitHubPages.yml@r8
             needs:
               - Params
               - BuildTheDocs
               - Coverage
               - StaticTypeCheck
             with:
               doc:      ${{ fromJson(needs.Params.outputs.artifact_names).documentation_html }}
               coverage: ${{ fromJson(needs.Params.outputs.artifact_names).codecoverage_html }}
               typing:   ${{ fromJson(needs.Params.outputs.artifact_names).statictyping_html }}


.. _JOBTMPL/PublishToGitHubPages/Parameters:

Parameter Summary
*****************

.. rubric:: Goto :ref:`input parameters <JOBTMPL/PublishToGitHubPages/Inputs>`

+----------------------------------------------------------------+----------+--------+--------------------+
| Parameter Name                                                 | Required | Type   | Default            |
+================================================================+==========+========+====================+
| :ref:`JOBTMPL/PublishToGitHubPages/Input/ubuntu_image_version` | no       | string | ``'26.04'``        |
+----------------------------------------------------------------+----------+--------+--------------------+
| :ref:`JOBTMPL/PublishToGitHubPages/Input/doc`                  | yes      | string | — — — —            |
+----------------------------------------------------------------+----------+--------+--------------------+
| :ref:`JOBTMPL/PublishToGitHubPages/Input/coverage`             | no       | string | ``''``             |
+----------------------------------------------------------------+----------+--------+--------------------+
| :ref:`JOBTMPL/PublishToGitHubPages/Input/typing`               | no       | string | ``''``             |
+----------------------------------------------------------------+----------+--------+--------------------+
| :ref:`JOBTMPL/PublishToGitHubPages/Input/pages`                | no       | string | ``'github-pages'`` |
+----------------------------------------------------------------+----------+--------+--------------------+
| :ref:`JOBTMPL/PublishToGitHubPages/Input/cleanup`              | no       | string | ``'true'``         |
+----------------------------------------------------------------+----------+--------+--------------------+

.. rubric:: Goto :ref:`secrets <JOBTMPL/PublishToGitHubPages/Secrets>`

This job template needs no secrets.

.. rubric:: Goto :ref:`output parameters <JOBTMPL/PublishToGitHubPages/Outputs>`

+---------------------------------------------------------------+--------+
| Parameter Name                                                | Type   |
+===============================================================+========+
| :ref:`JOBTMPL/PublishToGitHubPages/Output/github_pages_url`   | string |
+---------------------------------------------------------------+--------+


.. _JOBTMPL/PublishToGitHubPages/Inputs:

Input Parameters
****************

.. _JOBTMPL/PublishToGitHubPages/Input/ubuntu_image_version:

.. include:: ../_ubuntu_image_version.rst


.. _JOBTMPL/PublishToGitHubPages/Input/doc:

doc
===

:Type:            string
:Required:        yes
:Default Value:   — — — —
:Possible Values: Any valid artifact name.
:Description:     Name of the documentation artifact containing the HTML website.


.. _JOBTMPL/PublishToGitHubPages/Input/coverage:

coverage
========

:Type:            string
:Required:        no
:Default Value:   ``''``
:Possible Values: Any valid artifact name.
:Description:     Name of the coverage artifact containing the HTML coverage report, which will be integrated as a
                  subdirectory.


.. _JOBTMPL/PublishToGitHubPages/Input/typing:

typing
======

:Type:            string
:Required:        no
:Default Value:   ``''``
:Possible Values: Any valid artifact name.
:Description:     Name of the type checking artifact containing the HTML type checker report, which will be integrated
                  as a subdirectory.


.. _JOBTMPL/PublishToGitHubPages/Input/pages:

pages
=====

:Type:            string
:Required:        no
:Default Value:   ``'github-pages'``
:Possible Values: Any valid artifact name.
:Description:     Name of the artifact handed to :gh:`actions/deploy-pages`. |br|
                  ``'github-pages'`` is the name GitHub's Pages deployment expects and should only be changed if
                  the artifact is consumed by something else.

.. _JOBTMPL/PublishToGitHubPages/Input/cleanup:

cleanup
=======

:Type:            string
:Required:        no
:Default Value:   ``'true'``
:Possible Values: ``'true'`` / ``'false'``
:Description:     Delete the artifact named by :ref:`JOBTMPL/PublishToGitHubPages/Input/pages` after deployment. |br|
                  ``'true'`` - delete the GitHub Pages artifact. |br|
                  ``'false'`` - keep it.


.. _JOBTMPL/PublishToGitHubPages/Secrets:

Secrets
*******

This job template needs no secrets.


.. _JOBTMPL/PublishToGitHubPages/Outputs:

Outputs
*******

.. _JOBTMPL/PublishToGitHubPages/Output/github_pages_url:

github_pages_url
================

:Type:            string
:Possible Values: A URL, e.g. ``https://pytooling.github.io/Actions/``.
:Description:     URL of the deployed GitHub Pages site, as returned by :gh:`actions/deploy-pages`.

.. _JOBTMPL/PublishToGitHubPages/Optimizations:

Optimizations
*************

This template offers no optimizations (reduced job runtime).
