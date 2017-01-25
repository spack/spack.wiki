From: Brett Viren

1. I am sure we will find the need to generate configuration files (eg,
   EM TCL files) or other textual content in various formats based on meta
   data associated with packages of a concrete Spack DAG.

   To do this I think we should bring back the "spack view text" feature
   (but with a different cmd name) that briefly lived in the "spack view"
   PR.  I recognize "we should" probably means "I should".

   This will avoid a proliferation of custom text generator codes while
   still allowing support for outputting a wide array of configuration file
   formats by supplying for each the appropriate template.  Users could
   then do their own thing but Spack could also have some batteries include
   and provide templates for EM and whatever other popular user environment
   systems we might want to provide for.

   I'd have to dig up the PR but I recall two sticking points for this
   feature.  First, it should not duplicate some existing code that is
   already in the core of Spack which creates a dictionary of metadata for
   each package in the concrete DAG.  The existing code needs to be
   factored/reused.  The second is that doing templating is easiest by
   depending on a high quality templating engine (eg, jinja or mako).  One
   can go pretty far with just Python's 'str.format()' but I don't know of
   a way to easily add support for branching and looping.  Adding a new
   dependency shouldn't be done lightly and I expect people have strong
   opinions about this.


2. One anti pattern I hope we can avoid is to never make "spack install"
   depend on anything we are about to add in support of managing user
   run-time environment.  I can go into the why of this but maybe it's not
   controversial.  I say it to draw fire to see if anyone disagrees so we
   can have that discussion.