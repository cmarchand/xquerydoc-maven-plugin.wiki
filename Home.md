# xquerydoc-maven-plugin

This plugin is a maven report plugin, that generates XQuery documentation, as javadoc does for java code.

## How to use it

In your pom.xml, add this section :
```xml
<reporting>
  <plugins>
    <plugin>
      <groupId>top.marchand.xml</groupId>
      <artifactId>xquerydoc-maven-plugin</artifactId>
      <version>0.1</version>
    </plugin>
  </plugins>
</reporting>
```

If your xquery files are not in `src/main/xquery`, then define the folder where they are located :
```xml
<reporting>
  <plugins>
    <plugin>
      <groupId>top.marchand.xml</groupId>
      <artifactId>xquerydoc-maven-plugin</artifactId>
      <version>0.1</version>
      <configuration>
        <xqueryDirEntry>src/main/BaseXML</xqueryDirEntry>
      </configuration>
    </plugin>
  </plugins>
</reporting>
```

This plugin relies on [https://github.com/xquery/xquerydoc/](https://github.com/xquery/xquerydoc/), a very good tool written by Jim Fuller and John Snelson, thanks to them.

## License

This plugin is released under Apache License V2.0, as xquerydoc release.

## Issues

Please submit issues to [https://github.com/cmarchand/xquerydoc-maven-plugin/issues](https://github.com/cmarchand/xquerydoc-maven-plugin/issues)
