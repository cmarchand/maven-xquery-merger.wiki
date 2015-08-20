Welcome to the maven-xquery-merger wiki!

This plugin merges into a xquery file all imported modules (that can be resolved).

### Typical usage is :
`<build>`
    `<plugins>`
      `<plugin>`
        `<groupId>com.oxiane.maven</groupId>`
        `<artifactId>maven-xquery-merger</artifactId>`
        `<version>1.0.0-SNAPSHOT</version>`
        `<executions>`
          `<execution>`
            `<phase>compile</phase>`
            `<goals>`
              `<goal>merge-xquery</goal>`
            `</goals>`
            `<configuration>`
              `<acceptFilter>*.xq</acceptFilter>`
            `</configuration>`
          `</execution>`
        `</executions>`
      `</plugin>`
    `</plugins>`
  `</build>`

### Parameters are :
* acceptFilter : a comma-separated list of filters to accept files to merge. Default is '*.xq'
* inputSources : the directory where to look source files in. Default is '${project.basedir}/src/main/xquery'
* outputDirectory : the directory where to put merged files.  Default is '${project.basedir}/target/xquery'

