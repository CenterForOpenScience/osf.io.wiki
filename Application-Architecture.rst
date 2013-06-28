==========================
 Application Architecture
==========================

Overall Concepts
================

The URL structure of the application components should be reflected in the
organization of the codebase. That said, it need not be a 1:1 correspondence.
For instances - while both authentication and user profile will be exposed
through the `/user/` URL, they should be discrete modules -
`./user/authentication/` and `./user/profile/` respectively.

The OSF blog should be hosted on a subdomain (`blog.openscienceframework.org`),
and is not considered here.

URL structure
=============

`/profile/<id>`
---------------

:finalize: True

Canonical link to user profiles.

`/project/<id>`
---------------

:finalized: True

Canonical link to projects.


Code Structure
==============

`/templates/`
-------------

All templates should go here, including those that are not used to render HTML.

As the file extension for templates are effectively arbitrary to the renderer,
they should reflect the type of content they render.

.. Examples: `home.html`, `_node_list.json`

Subdirectories here should mirror the URL structure as closely as possible.
`./templates/_partials/` should contain child templates that are used in many
locations across the site.



# `/modules/`

Top-level folder for modules that are either brought into the project from projects spawned by COS, or are destined to be spun off of the OSF into their own projects.

This should considered be a temporary state - packages should eventually be pushed to PyPI, and can then be installed using `pip` as part of the Python environment. We don't need to be including the source bodily in the OSF codebase long-term. As an intermediate step, pip can install a branch of a Github repo.

# `/site/`

Code that is specific to the OSF should be here, and every effort should be made to make this as minimal and clean as possible.

## `/site/templating.py`

Everything necessary to render a Mako template for the site.

# `/site/users/`

User registration, confirmation, password recovery. Anything to do with a user's account or profile.

# `/site/nodes/`

Projects, components, registrations - variants on the `Node` object.