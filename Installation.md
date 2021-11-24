ExcelUtil is using Apache POI `5.1.0` internally.

```xml
<dependency>
    <groupId>io.github.nambach</groupId>
    <artifactId>ExcelUtil</artifactId>
    <version>2.3.4</version>
</dependency>
```

# SNAPSHOT Releases

Versions with `-SNAPSHOT` are pre-releases and unstable. If you want to try `-SNAPSHOT` versions, add this into `pom.xml`

```xml
<repositories>
  <repository>
    <id>snapshot</id>
    <url>https://s01.oss.sonatype.org/content/repositories/snapshots</url>
    <releases>
      <enabled>false</enabled>
    </releases>
    <snapshots>
      <enabled>true</enabled>
    </snapshots>
  </repository>
</repositories>
```

# Release Notes

## 2.3.4
_Release Date: 2021/11/24_

- [Performance] Fix merging rows on large data set
- Add more data types for writing DTOs

## 2.3.3
_Release Date: 2021/11/16_

- Update to POI `5.1.0`
- Fix some navigation behaviors

## 2.3.2
_Release Date: 2021/10/04_

* See [changelogs](https://github.com/nambach/ExcelUtil/releases/tag/v2.3.2)

## 2.3.0
_Release Date: 2021/08/25_

* See [changelogs](https://github.com/nambach/ExcelUtil/releases/tag/v2.3.0)

## 2.1
_Release Date: 2021/07/24_

* Official release