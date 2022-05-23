ExcelUtil is using Apache POI `5.2.2` internally.

```xml
<dependency>
    <groupId>io.github.nambach</groupId>
    <artifactId>ExcelUtil</artifactId>
    <version>2.5.0</version>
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

## 2.5.0
_Release Date: 2022/05/23_

- Update Apache POI `5.2.2`.
- Replace `System.out` and `System.err` with loggers [#26](https://github.com/nambach/ExcelUtil/issues/26).
- **[Breaking Change]!** Remove `.split()` method in `DataTemplate` and `ColumnTemplate`. Add new alternative method `.filter()` with more explicit meaning. 
  - Please notice that `.split()` and `.filter()` are **not the same** functionality - one removes on condition (`split`), and one filters by condition (`filter`).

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