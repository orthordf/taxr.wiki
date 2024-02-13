
* `P225` (taxon name) でぶら下がっている文字列を対象に検索している.
  * しかし、これではヒットしない場合もありそう.
* `wd:Q151055` には、`rdfs:label`で `“Denisova hominin”@en` がぶら下がっている.

名前の候補
* TaXr
* TAXR
* CladeNavigator
* TaxoGraph

# 更新
taxonomy.ttlの更新
```
$ curl -LOR http://ddbj.nig.ac.jp/ontologies/taxonomy.ttl
$ bak taxonomy.ttl
$ virt spang1 -D http://localhost/taxonomy.2024-02-05
$ virt.load spang1 -f taxonomy.2024-02-12.ttl
```
