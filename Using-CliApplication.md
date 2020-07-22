# Overview
To simplify the development of console commands Smack offers a base class CliApplication that significantly simplifies development of console commands.  It has the following goals:

* Reduced effort, since common problems like command line parsing are not required to be solved over and over again.
* Better quality (1), since shared code is implicitly better tested than any code that is written from scratch.
* Simpler command implementation, since one can concentrate on the actual functionality to be implemented, not the boring but required building blocks.
* Better quality (2), since a simpler implementation results in more understandable code and thus a reduced implementation error probability.
* Higher efficiency, since the shared code is loaded into memory only once and not for each command.
* Higher agility, since conceptual changes, like for example a change in the output stream handling can be done in a single place, changing the behavior of all commands using the system.
* Better usability.  Last but not least, since all commands share common usage patterns they are simpler for the user to understand.

In the hope that the above is motivation enough, let's see the functional areas where the base class offers support for console command implementations.

# Functional areas
* Command Line parameter parsing – One of the main functions of CliApplication is to offer a comfortable and simple strategy to offer command functionality. Command line parsing is based on a sub-command system as offered by tools like the Java keytool.

* Command Line parameter type transformations – This is the ability to convert the string-based parameters passed on the command line to the data types used in the implementation.  Common types like integers get converted and validated automatically.  Imagine that you never again have to code parsing a string into an integer value...

* Console IO – The system offers unified io streams equivalent to stdin, stdout, stderr.

* Error handling – The system offers a simple error handling model based on Java exceptions that in many cases does not require additional coding effort for error message output. Just let the exception fly and trust the system to nicely print the message.

* Help output – CliApplication generates for every command an online help accessible by a question mark and uses this same information to validate the command lines. Imagine that your docs are never out of sync with the implementation...

The following gives more detail for each of the described functional areas.  Note that it is also helpful to have a look at the interface of the implementation that defines all the details that are not discussed here.

# Basic Concepts
The basic implementation of a command based on CliApplication takes always the same form:

Create a class that has the same simple name as the cli name on the console command line. Simple name means that only the actual class name is taken into account for determining the command name, the package name is removed.
The class has to extend com.daimler.tcu.console.CliApplication.  This makes the CliApplication APIs available for the implementation.
The class has to implement the interface ConsoleCommand.  This is necessary for the discovery mechanism of the TCU console to find the command and offer it to console users.
Finally, the main function implementation does always follow the pattern shown in the code below – call CliApplication.execute( String[] argv ) passing a reference to your class and the command line parameters.
The following code gives an overview on all of the items above.

```
/**
 * CliApplication demo.
 */
public final class Demo extends CliApplication {
 
    ...
    public static void main(String[] argv)
    {
        launch( Demo::new, argv );
    }
}
```

The class extending CliApplication is required to offer a default constructor.  This can be used as usual for instance-specific initialisation tasks. Note that CliApplication-based commands are executed as object instances, not as static implementations.

## Command Line Parameter Parsing
One implementation goal of CliCommand is to offer a way to map a given command line to a corresponding operation call in the implementation of the command.

## Subcommand system
This mapping strategy is used to partition a command into subcommands which is usually done for commands that want to offer a set of related operations.  In this case a command can offer a keyword facility on the command line that allows to specify the requested subfunction.

For example the cli command 'device' offers the sub-commands 'flash', 'ping', 'listcfg', to name just a few. Each command has the ability to add further subfunction-specific parameters. The following are valid command lines:

device ping NFC
device listcfg RELAY
device flash NFC /app/atop/nfc_18_24.fhex

The outline of the sourcecode for this command is shown below:

```
public class Device extends CliApplication {
 
    ...

    @Command
    public void ping( String component )
    {
        ...
    }
 
    @Command
    public void listCfg( String component )
    {
        ...
    }

    @Command
    public void listCfg()
    {
        ...
    }

    @Command
    public void flash( String component, File file )
    {
        ...
    }

    public static void main(String[] argv)
    {
        launch( Device::new, argv );
    }
}
```

Each subfunction is implemented by a public operation that has the name of the command and carries the @Command annotation.  The first argument of the command line and the number of remaining arguments is used to select the operation that is called. That is, it is possible to have more than a single subfunction with a single name as long as the length of the parameter list differs. Note that only the length of the parameter list is taken into account for the operation dispatch, the types are not used.  In the previous example 'flash' is an overlayed command where the selection of the command invoked is based on the passed parameters.

## Argument mapping
As soon as a target operation is identified an argument conversion is performed. In this step the implementation tries to convert the parameters given on the command line to the parameter types expected by the target operation. This conversion mechanism offers an automatic conversion for the following types:

Integer types: Use int in the type declaration. The respective command line argument is converted using Long#decode(), this allows to pass the arguments in decimal or hex format.
Boolean types: Use boolean in the type declaration. Boolean values show up as the literal strings 'true' or 'false' on the command line.
String types: This is the trivial conversion. Note that strings containing spaces can be passed using double quotes like "Donald Duck" (this is actually a functionality that we got for free from the console command line parser.)
File type: Use java.io.File in the type declaration. The file is checked to exist.
If the type conversion fails, then an error message is printed and command execution is stopped. If type conversion is successful, then the operation is called, if the passed arguements are object types the operation is always called with non-null instances of the types. Note that while a string is guaranteed not to be null, it may be empty.

The conversion mechanism can be extended by the application.

## Default command system
Sometimes the subcommand mapping strategy is not required. In this case a second command mapping strategy is suported, mapping the passed command line directly to operations named 'defaultCmd( ... )'. The argument mapping is the same as above. See the examples CliTest_1 and CliTest_2 below.

## Console IO
The base class offers the operation cliOut() for accessing the standard out stream used to write console messages. The operations cliErr() returns the error stream used for printing error messages.

The handling of these streams may change in the future, by using the above operations to access the streams this does not impact the command implementation.

Do not use the standard streams offered by java.lang.System.

## Error Handling
All commands are allowed to throw exceptions. If an exception is thrown, it is catched by the CliApplication runtime and its message text is presented nicely to the user.  This allows an implementation to simply throw an Exception in error cases and rely on CliApplication to present the error message and terminate the application.  For the lazy this can be used by just simply not catching exceptions, since it is guaranteed that there's a handler in place transforming the exception to an error message in the console.

Command implementations should ensure that the message of the thrown exception is set to a user presentable value. If the message is not set then the name of the exception is printed in the error message.

Normal exceptions are written to cliErr and logged FINE. Less formally, this translates to the exception message is written to the user console and normally not logged.

Runtime exceptions are written to cliErr including a stacktrace and logged SEVERE. Note that this should be understood as debugging support for a command implementer. Runtime exceptions should not be part of the finished command.

 
```
/**
 * CliApplication demo.
 */
public final class Cat extends CliApplication
{ 
    public void defaultCmd( File file ) 
		throws Exception
	{
		if ( file.isDirectory() )
            throw new Exception( "Passed argument is a directory: " + file.getName() );
    	...
	}
 
    ...
}
```
 

## Help Output
General command help is configured by defining a public static String attribute named <lowerCaseClassName>Doc in the class implementation.

Per subcommand help is defined by defining a public static String attribute named cmd<subcommandName><numberOfParameters>Doc.

## Examples
 

```
package com.smack.demo;

import java.io.File;
import com.daimler.tcu.console.CliApplication;
import com.daimler.tcu.console.ConsoleCommand;
/**
 * Test default command handling.
 */
public class CliTest_1 extends CliApplication{
    /**
     *
     * @param file
     */
    public void defaultCmd( File file )
    {
        file.delete();
    }

    /**
     * Takes a single file name argument and tries to delete it.
     *
     * @param argv
     *            Must contain only the fully qualified name of the file to be deleted.
     */
    public static void main(String[] argv)
    {
        execute( CliTest_1.class, argv );
    }
}
```

```

package com.smack.demo;
import com.daimler.tcu.console.CliApplication;
import com.daimler.tcu.console.ConsoleCommand;
/**
 * Test default command handling.
 */
public class CliTest_2 extends CliApplication {
    /**
     * Throws an exception.  Expected is transfer of exception message
     * to a user visible message in the console error stream.
     */
    public void defaultCmd( String a ) throws Exception
    {
        cliErr().println( "defaultCmd: " + a );
        throw new Exception( "error" );
    }
    /**
     * Throws a RuntimeException.  Expected is a user-visible message and
     * a sever log entry.
     */
    public void defaultCmd( String a, int b ) throws Exception
    {
        cliErr().println( "defaultCmd: " + a + "," + b );
        throw new RuntimeException( "RuntimeException" );
    }
    /**
     * Takes a single file name argument and tries to delete it.
     *
     * @param argv
     *            Must contain only the fully qualified name of the file to be deleted.
     */
    public static void main(String[] argv)
    {
        execute( CliTest_2.class, argv );
    }
}
```