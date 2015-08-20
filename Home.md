# Welcome to the maven-xquery-merger wiki!

This plugin takes as input a main xquery request file, and merges into it all imported modules.

### Typical usage is :
    <build>
      <plugins>
        <plugin>
          <groupId>com.oxiane.maven</groupId>
          <artifactId>maven-xquery-merger</artifactId>
          <version>1.0.0-SNAPSHOT</version>
          <executions>
            <execution>
              <phase>compile</phase>
              <goals>
                <goal>merge-xquery</goal>
              </goals>
              <configuration>
                <acceptFilter>*.xq</acceptFilter>
              </configuration>
            </execution>
          </executions>
        </plugin>
      </plugins>
    </build>

### Parameters are :
* `acceptFilter` : a comma-separated list of filters to accept files to merge. Default is `'*.xq'`
* `inputSources` : the directory where to look source files in. Default is `'${project.basedir}/src/main/xquery'`
* `outputDirectory` : the directory where to put merged files.  Default is `'${project.basedir}/target/xquery'`

### Limitations
This plugin does no namespace-prefixes rewrite. Hence, though all files, a given prefix must be mapped to one and only one namespace-uri.
`ìmport modules namespace p=xxx at 'x.xqm'` are not subtituted if `x.xqm` is not available. This allows you to reference a module already installed into your XQuery processor.