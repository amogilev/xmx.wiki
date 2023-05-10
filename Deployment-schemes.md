# XMX Deployment schemes #

Currently, several deployment schemes are suggested:

1. Full installation to a local system into **%XMX_HOME%**. In this case, target application must be run with a Java agent pointing to **xmx-agent.jar** (i.e. *-javaagent:%XMX_HOME%\xmx-agent.jar* in a command line), other XMX libraries are located by paths relative to **xmx-agent.jar** . Web UI is provided using Embedded Jetty running **xmx-webui.war**  
~

2. Single-jar installation - **xmx-agent-all.jar** in an arbitrary folder, or even run from a network resource. Similarly to first scheme, this jar must be specified as a Java agent for a target application, and Web UI is provided using Embedded Jetty running **xmx-webui.war**. But, other XMX jars and wars are contained as resources within it, and unzipped to a temp folder at runtime.  
~

3. (not implemented yet!) Single-war installation - **_xmx-webui-all.war** deployed within target web applications (e.g. added to *tomcat/webapps*), Java agent is enabled dynamically at a first possible moment. All XMX jars and resources are contained within this WAR file, and unzipped to a temp folder at runtime.
**NOTE:** This scheme is unreliable, as some service classes may be loaded and instantiated before the agent is enabled.

## Directory Layout of full installation ##

```
xmx/
  bin/
    xmx-agent.jar
    xmx-webui.war
  conf/
    (global configuration files etc.)
  lib/ 
    xmx-boot-<version>.jar
    xmx-core-<version>.jar (with META-INF/manifest.mf: Class-Path -> dependencies)
    xmx-server-jetty-<version>.jar
    (dependencies 3rd-party libs)
  README.txt
  LICENSE.txt
```