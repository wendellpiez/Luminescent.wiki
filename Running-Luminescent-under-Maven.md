# Running Luminescent under Maven

Install Maven. Confirm that it is installed using mvn -version from the command line.

Luminescent uses Maven in something of an unorthodox way, to deliver any or all of the following:

BaseX-driven (RestXQ) web service
  (for performance, power and extensibility)
BaseX-driven scripting (compile document into db; validation scripts?)
XProc-driven scripting
Cocoon-driven web service
  (for development/demonstration/prototyping)

Can a single POM offer all these?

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
