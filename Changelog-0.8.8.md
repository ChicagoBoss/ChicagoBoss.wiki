# Chicago Boss v0.8.8

This version of Chicago Boss has does not have major API changes, most
of the changes are internal to the code base. The code has been
massively re-factored. Chicago Boss now passes dialyzer, though
boss_db does not yet. The start of tests have also been added.

In addition we have added a lot of new error messages via lager.

Note Chicago Boss does not work with Erlang r16b03

Full changelog
==================
* Only set session if controller wants it ( @evanmiller )
* API documentation styling improved (@timClicks)
* Support HTTP/1.0 for streamed responses (@evanmiller)
* Preliminary LFE support. (@evanmiller)
* Default to Cowboy. RIP misultin (@evanmiller)
* Supporting boss apps (such as cb_admin) can be included as rebar dependencies. (@cstar)
* websocket improvments (@mihawk)
* support for static files in root directory. no more problems with robots.txt and friends, see static_files configuration option (@danikp)
* Edoc (/doc) and error pages are now have style and more helpful information (@danikp)
* erlydtl can use js templates (@igorclark)
* redirecting to another app fixed (@danikp)
* Support for Secure & HttpOnly session cookie flags; (@ztmr)
* Semantic versioning support;  (@ztmr)
* added support for rendering templates across apps: …
{render_other,[{application, appname},{controller,"controller"},{action,"action"}],[]}.
by @ilyashuma
* Preliminary Ecto support (@evanmiller)
* Pass a new _req template variable (@ztmr)
Provide all the templates with a new `_req` variable that holds the original web request so that template can use query and post params directly.
* support for custom boss_db cache prefix, see brigadier/boss_db@51dbe7e (@brigadier)
* Moving repos to CB GitHub organization (@evanmiller)
* [NEW] filters system, see README_FILTERS.md for more info (@evanmiller)
* CSRF filter for new system (@ngaranko)
* CB now passing dialyzer (@zkessin)
* better error messages, less misleading tracebacks (@zkessin)
