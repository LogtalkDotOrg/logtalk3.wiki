Text editing and code publishing support
----------------------------------------

Logtalk includes support for several text editors (providing text editing services such as syntax highlight, code completion, code folding, templates, and snippets) and syntax highlighters (used for publishing source code on e.g Trac, Wikis, and web pages):

[https://github.com/LogtalkDotOrg/logtalk3/tree/master/coding](https://github.com/LogtalkDotOrg/logtalk3/tree/master/coding)

Logtalk assertions tool
-----------------------

This tool provides two meta-predicates, `assertion/1-2`, which allows using of assertions on your source code. Several usage scenarios are described in the tool documentation:

[https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/assertions/NOTES.md](https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/assertions/NOTES.md)

Logtalk debugger
----------------

Logtalk includes a source-level `debugger` tool, which implements an enhanced version of *procedure box model* found on most Prolog compilers:

[https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/debugger/NOTES.md](https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/debugger/NOTES.md)

This debugger supports not only traditional predicate spy points but also line number spy points and context spy points:

[http://logtalk.org/manuals/userman/programming.html#programming_debugging](http://logtalk.org/manuals/userman/programming.html#programming_debugging)

Logtalk port profiler
---------------------

Logtalk includes a predicate execution box model port profiler tool, `ports`, which counts and reports the
number of times each port is traversed during the execution of queries:

[https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/ports/NOTES.md](https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/ports/NOTES.md)

This tool can be used for performance analysis, helping to detect e.g. unwanted non-determinism and predicate calls that always fail.

Logtalk documenting tool
------------------------

Logtalk includes a source documenting tool, `lgtdoc`, which uses reflection to extract and output to XML files documenting information about compiled source files:

[https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/lgtdoc/NOTES.md](https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/lgtdoc/NOTES.md)

The tool includes ready to use scripts and stylesheets to convert the generated XML documenting files to e.g. Markdown, (X)HTML, and PDF.

Logtalk diagram tools
---------------------

Logtalk includes diagram tools that can generate [.dot files](http://en.wikipedia.org/wiki/DOT_language), which can easily be converted into several formats such as SVG and PDF:

[https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/diagrams/NOTES.md](https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/diagrams/NOTES.md)

The file diagram tool helps tracking file loading dependencies. The entity diagram tool can generate diagrams for all entities on a source file or all entities on a library of source files, showing entity relations such as inheritance and usage information. The predicate call diagram generates call graphs with detailed predicate cross-referencing information. See the `diagrams` tool in the current Logtalk distribution for details.

This tool can also be used, with some limitations, to generate diagrams for Prolog module applications.

Logtalk unit testing tool
-------------------------

Logtalk includes a unit test tool, `lgtunit`, which supports several dialects for writing unit tests with optional full code coverage analysis:

[https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/lgtunit/NOTES.md](https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/lgtunit/NOTES.md)

Other highlights include support for determinism tests and for testing input/output predicates.

Logtalk on-line help
--------------------

Basic help is available from the Logtalk interpreter command-line. See the `help` tool in the current Logtalk distribution for details:

[https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/help/NOTES.md](https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/help/NOTES.md)

Logtalk porting tool
--------------------

A preliminary porting tool for plain Prolog code is available. See the `wrapper` tool notes for details at:

[https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/wrapper/NOTES.md](https://github.com/LogtalkDotOrg/logtalk3/tree/master/tools/wrapper/NOTES.md)

Integration with SWI-Prolog native tools
----------------------------------------

Logtalk supports [SWI-Prolog](http://www.swi-prolog.org/) `edit/1`, `make/0`, `consult/1`, and `load_files/2` (to load Logtalk source files) predicates, the graphical profiler, and the graphical tracer. Recent versions of both Logtalk and SWI-Prolog are required. See the `settings-sample.lgt` file for the necessary settings to use the graphical tracer.

Integration with YAP native profilers
-------------------------------------

Logtalk supports the [YAP](http://www.cos.ufrj.br/~vitor/Yap/) tick and count profilers. See the `profiler` tool in the current Logtalk distribution for details.

Integration with SICStus Prolog native profilers
------------------------------------------------

Logtalk supports the [SICStus Prolog 4](http://www.sics.se/isl/sicstus.html) profiler. See the `profiler` tool in the current Logtalk distribution for details.

Integration with PDT
--------------------

[PDT](https://sewiki.iai.uni-bonn.de/research/pdt/docs/start) is a free Prolog IDE provided as a plug-in for the Eclipse IDE. PDT is being extended with Logtalk support.

PDT currently requires a recent version of SWI-Prolog. It's possible to start up Logtalk automatically by configuring PDT runtime preferences. The configuration depends on the operating-system. After installing Logtalk and setting the `LOGTALKHOME` and `LOGTALKUSER` environment variables, open Eclipse preferences, select PDT runtime preferences, and enter the following configuration data for the SWI-Prolog executable and for the extra environment variables (change the paths to match your SWI-Prolog and Logtalk installations and your home directory):

* Mac OS X:

        /Users/pmoura/bin/swipl -s /opt/local/share/logtalk/integration/logtalk_swi.pl
        DISPLAY=:0.0, HOME=/Users/pmoura, LOGTALKHOME=/opt/local/share/logtalk, LOGTALKUSER=/Users/pmoura/logtalk

Notes: full paths should be used; no quotes should be used.

* Windows:

        cmd.exe /c start "cmdwindow" /min "C:\Program Files\pl\bin\swipl-win.exe" -f "%LOGTALKHOME%\integration\logtalk_swi.pl"

Notes: if you're using a recent SWI-Prolog development version you may use the `-s` option instead of `-f`.

* Linux:

        /usr/bin/swipl -L4m -G4m -T4m -s /usr/share/logtalk/integration/logtalk_swi.pl
        LOGTALKHOME=/usr/share/logtalk, LOGTALKUSER=/home/pmoura/logtalk

Notes: full paths should be used; no quotes should be used.

Compiling Logtalk source files with the `source_data` flag turned `on` is necessary for using PDT. Currently supported PDT features include consulting Logtalk source files, the source file outline (which requires the source code to be consulted first), and selecting a goal and searching for all declarations and definitions (you must select the whole goal and control-click on the selection).