For this example we start with the lift_basic template. Configuration involves setting up the H2 database, configuring Squeryl and Record and setting up a JNDI datasource

## Configuring H2 DB

Add the following to libraryDependencies ++= { section of the build.sbt

`"com.h2database"    % "h2"                  % "1.3.167",`

## Configuring Squeryl and Record

Include Squeryl-Record depencencies in build.sbt by adding the following to libraryDependencies ++= { section of the build.sbt
`"net.liftweb"       %% "lift-record"        % liftVersion,`<br>
`"net.liftweb"       %% "lift-squeryl-record" % liftVersion,`

Need to use some api from mapper, so added the following libraryDependencies ++= { section of the build.sbt
`"net.liftweb"       %% "lift-mapper"        % liftVersion        % "compile",`

## Using a JNDI Datasource

We have to use a Java Naming and Directory Interface (JNDI) data source for our Record-Squeryl Lift application. To setup JNDI with Jetty add the following to libraryDependencies ++= { section of the build.sbt
`"org.eclipse.jetty" % "jetty-plus"          % "8.1.7.v20120910"  % "container,test"`

Add the following to **Boot.scala**

`val first = List[String]("john")
val last = List[String]("smith")`

DefaultConnectionIdentifier.jndiName = Props.get("jndi.name") openOr "jdbc/bookstoredb"
val ds = new InitialContext().lookup("java:comp/env/jdbc/bookstoredb").asInstanceOf[DataSource]
SquerylRecord.initWithSquerylSession(Session.create(ds.getConnection(), new H2Adapter))
//in dev mode print schema
inTransaction {
  Bookstore printDdl
}
//All Squeryl queries need to run in the context of a transaction
//Configure a transaction around all HTTP requests
`S.addAround(new LoanWrapper {
  override def apply[T](f: => T): T = {
    val result = inTransaction {
      try {
        Right(f)
      } catch {
        case e: LiftFlowOfControlException => Left(e)
      }
    }

    result match {
      case Right(r) => r
      case Left(exception) => throw exception
      }
    }
})`