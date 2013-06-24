# `/`

The root of the package tree. This may have an arbitrary name, so don't rely on it being something specific (like `osf`) in code.

# `/templates/`

All templates should go here, including those that are not used to render HTML.

Example: email templates for confirming a new account, or recovering a lost password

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