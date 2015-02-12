# Running Luminescent under Maven

Maven is basically a build tool for Java -- a framework used by developers to manage and package complex code bases, from development through deployment.

But we can use it much more simply and directly as an execution framework. This has the following advantages:

1. We don't have to download and install Java applications locally, just Maven. Maven takes care of all the jar files and what not.
2. Helps us manage and test updates to maintain compatibility and stability going forward.
3. Gives us a single control point (the pom.xml) for all functions - removing dependencies on local (platform-dependent) scripts -- up to a point, supporting a virtual "shell" for projects.

## Running Luminescent under Maven

Install Maven. Confirm that it is installed using mvn -version from the command line.

### BaseX

Run BaseX to provide three services:

* Run a web server supporting access to Luminescent processing configured via RestXQ
* Run the BaseX GUI to provide for dynamic query development over LMNL documents in Luminescent, interactively
* Run a script that will compile and update in the BaseX Luminescent db any LMNL documents you happen to be editing

All of these run locally, so they do not require network access (once Maven has downloaded and installed all the components the first time).

### Cocoon

* Run a web server supporting access to Luminescent processing configured via Cocoon sitemap

### XProc

* Run a processing pipeline that syntax-checks LMNL syntax

Can a single POM offer all these? or should they be split apart?

Use cases
* Present customized SVG views of LMNL documents
* Browse collections of these (eg Shakespeare, sonnets, novels)
* "Contact sheets" showing many at once?
* Compile/update a document in the db
* Validate markup in editor
* User queries of document set? (BaseX GUI?)

Notes on running BaseX under Maven should be shared with the BaseX wiki!

Hints

Clean up maven (clear local repository and allow to re update everything)

    mvn dependency:purge-local-repository
