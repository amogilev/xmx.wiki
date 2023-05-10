## Location ##
XMX configuration is read and written to **${user.home}/.xmx/xmx.ini** file. At the first run, it is initialized with the default settings, like this:

```
#!ini
[System]
#!#
#!# Whether to enable XMX at all
#! Enabled = true
#!#
#!# Whether to enable the embedded web server
#! EmbeddedWebServer.Enabled = true
#!#
#!# The embedded web server implementation. Only Jetty is supported now
#! EmbeddedWebServer.Impl = Jetty
#!#
#!# The port for the embedded web server
#! EmbeddedWebServer.Port = 8081

[App=*]
#!# Determines instances of which application classes are managed by XMX
#! ManagedClasses = ^.*(Service|(?<![rR]eference)Manager|Engine|DataSource)\d*(Impl\d*)?$
```

All default options start with a special comment sequence: "#! ". It means that this line may
be automatically overwritten on the next update of XMX, if the default value for this option changed. There is also a description comment for this option on the preceding lines that start with "#!# "

In order to change a default option, please uncomment it and modify the value, or just override on a separate line or even in a new section. Either way, the modified option will persist even in a case of XMX updates. However, in case of major updates, it is recommended to compare the changed values against the defaults and update manually if necessary.

In future, it is possible that some UI will be provided for modifications of the settings.

## Sections ##
The section [System] contains global properties which determine the behavior of the whole system. Besides, any number of custom sections may follow which defines *application-level*, *class-level* and *member-level* properties. The names of such sections must be of the following formats, respectfully: [App=*Pattern*], [App=*Pattern*; Class=*Pattern*],  [App=*Pattern*; Class=*Pattern*; Method=*MethodsPattern*]. In future, a member level may include fields, but they are not supported yet.

As patterns in many sections may match a single app, class or member, the properties in these sections may overwrite each other. Moreover, some class or member-level properties may be defined in higher-level section (e.g. App or Class section), if the property may be applied to all classes or members.
As a rule, the final value of a property is the one defined in the **last matching section** in the configuration file. 

## Patterns ##
There are several kinds of supported **Patterns**:

 1. Simple string values, like in [App=MyApp;Class=my.ServiceClass]. Simple strings may contain the same characters which are allowed for Java classes and packages names, namely - letters, digits, underscore, dots, currency symbols etc.

 2. Simple patterns, which are |-separated lists of simple names with optional \* symbol designating any sequence of characters, e.g. [App=\*; Class=\*.New\*Service|\*.New\*ServiceImpl]. Allowed characters are the same as for simple string values (see above), plus \* and |.

 3. Quoted string values, used when special characters are used, like in [App="My App"]

 4. Java patterns, which must start with ^ and end with $, like in [App=^(my|our)app\d*$]

 5. Method patterns

### Method patterns ###

BNF:
```
#!bnf
<MethodsPattern>    ::= <method-pattern> ("|" <method-pattern>)*
<method-pattern>    ::= <visibility-pattern>? <static-pattern>? <type-pattern>? <name-pattern> ["(" <type-pattern-list>? ")"]
<visibility-pattern>::= "!"? <visibility> | "{" <visibility> ("," <visibilty>)* "}"
<visibilty>         ::= public | protected | private | package
<static-pattern>    ::= "!"? static
<name-pattern>      ::= <Java identifier with optional '*' symbols>
<type-pattern>      ::= <type> | "*"
<type-pattern-list> ::= <type-pattern> ("," <type-pattern>)* [", ..."]
<type>              ::= <Java-type-name, fully-qualified or with package stripped>

<constr-name>       ::= "<init>" | <Java class identifier>
<ConstrPattern> - same as MethodPattern, but with <constr-name> instead of <name-pattern>
```
Examples:
```
*                                             -- any method (but not constructors! here and below)
*(...)                                        -- any method
*()                                           -- any method with 0 parameters
*(*)                                          -- any method with exactly 1 parameter of any type
public !static *                              -- any public non-static method
public static void main(String[])             -- main methods
public static void main(java.lang.String[])   -- main methods
!private get*()	                              -- non-private getters
{public, protected} String get*()             -- public or protected getters which return String
MyClass *                                     -- all methods which returns MyClass
*(int, ...)                                   -- all methods which accepts int and any number of extra arguments
<init>(String)                                -- a constructor with one String argument
SampleClass(String)                           -- alternative form of a constructor pattern for class somePackage.SampleClass
```
Note that unlike general method patterns, the patterns for constructors must be explicit (either <init> or simple class name) - no * are allowed. Thus, the pattern "public *" includes all methods, but not constructors.

## Special class property ##
For convenience, some boolean properties have two forms, and so may be specified both on App and Class level. So far, it is only the **Managed** property, and its App-level form **ManagedClasses**.  For example:

```
#!ini
[App=*]
ManagedClasses=*Service

[App=MyApp]
ManagedClasses=My*Service

[App=MyApp;Class=MyOtherService]
Managed=false
```
In its App form (**ManagedClasses**), the *patterns* of class names are specified, for which the property is **true**. One pattern may be overridden by another in further matching sections.

The simple Class form of the property (**Managed**) sets the boolean value (**true** or **false**) for the classes matching the section. 

As usual, the property value in the latest matching section is applied, nor matter if it was in App or Class form.
The overriding rules are slightly changed in this case: at first, the last matching