
============
Contributing
============

Development for this client happens primarily on GitLab; GitHub hosts a public mirror.
See the Source code section in the `project README <https://github.com/nextpyp/nextpyp-client#source-code>`_.


Local setup
-----------

Clone the repository and install in editable mode so imports and tests use your working tree:

.. code-block:: shell

	pip install -e path/to/nextpyp-client
	pip install tox


Running checks
--------------

`tox`_ runs the same commands as CI. Useful environments:

.. _tox: https://tox.wiki

.. list-table::
   :header-rows: 1

   * - Environment
     - Command
     - Purpose
   * - ``py310``
     - ``tox run -e py310``
     - Unit tests (pytest) and strict mypy on ``src`` and ``tests``
   * - ``type``
     - ``tox run -e type``
     - Type checks only
   * - ``doc``
     - ``tox run -e doc``
     - Sphinx HTML under ``doc/build/html/``
   * - ``build``
     - ``tox run -e build``
     - Source and wheel archives in ``dist/``

Pass extra arguments through ``dev``, for example:

.. code-block:: shell

	tox run -e dev -- pytest -k test_version


Continuous integration
----------------------

GitLab CI (``.gitlab-ci.yml``) runs on merge requests and branches:

* **test** — ``tox run -e py310``
* **docs** — ``tox run -e doc`` (main branch only; artifacts published as static HTML)

Release tags must match ``vMAJOR.MINOR.PATCH`` and agree with ``version`` in ``pyproject.toml``.
Tagged pipelines build distributions and offer manual TestPyPI and PyPI upload jobs.


API versioning
--------------

The client version tracks the nextPYP **API** version, not the website UI version.

* ``pyproject.toml`` ``project.version`` and ``gen.API_VERSION`` must share the same major and minor
  (enforced by ``tests/nextpyp/client/test_version.py``).
* Client ``X.Y.*`` is meant to work with any nextPYP site whose API is ``X.Y`` or newer within the same major,
  up to the next major API version. Runtime checks use :py:meth:`.Client.is_compatible()`.

When the nextPYP API changes, maintainers update the generated client (``src/nextpyp/client/gen.py``),
bump ``API_VERSION`` and ``pyproject.toml``, and adjust tests. Patch releases are for client-only fixes.


Generated API bindings (``gen.py``)
-----------------------------------

``src/nextpyp/client/gen.py`` holds the RPC types and service classes for the nextPYP API.
It is checked into this repository and updated when the server API changes.
Sphinx autodoc (see ``doc/src/api.rst``) documents these symbols for end users.

Service docstrings describe permissions (``:Permission Needed:``) and behavior; prefer improving
upstream API descriptions when regenerating rather than hand-editing large sections of ``gen.py``.


PYP block arguments (``pyp_config.toml``)
-----------------------------------------

Session and job parameters exposed to Python apps are described in ``src/nextpyp/client/pyp_config.toml``.
The ``nextpyp.client.args`` module loads this file (see :py:meth:`.PypArgs.default_path`) and exposes:

* :py:func:`.block_args` — metadata for a block such as a session type
* :py:class:`.PypArgValues` — read and write parameter values, including serialization to TOML for API calls

Block and tab definitions in the TOML file must stay aligned with nextPYP releases.
For example, the ``tomo_picking`` block includes a ``method`` value ``warp`` for WarpTools template matching,
with additional parameters under ``tabs.tomo_pick.warp_*``. The ``tomo_stack_extract`` block exposes
``tabs.extract.particle_export`` (``native`` or ``warp``) and ``particle_diameter`` when export uses WarpTools.

When adding or changing parameters, update ``pyp_config.toml`` and extend tests under ``tests/nextpyp/client/``
that construct ``PypArgValues`` for affected blocks.


Documentation
-------------

Sources live under ``doc/src/``. Build locally with:

.. code-block:: shell

	tox run -e doc

The published manual is at https://nextpyp.app/nextpyp-client.


Related projects
----------------

`nextpyp-mcp`_ is an MCP server that wraps this client so tools such as Cursor can call nextPYP on behalf of a user.
It is separate from this repository but targets the same API and versioning rules.

.. _nextpyp-mcp: https://github.com/nextpyp/nextpyp-mcp