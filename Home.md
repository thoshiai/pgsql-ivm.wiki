This wiki write detail about patch which is created by me.

# できること

## FROM句のシンプルなサブクエリの使用

SELECT s.*, r.name FROM s , (SELECT r.name FROM r WHERE r.id > 100) WHERE s.id = r.id;

### WHERE句の主クエリと独立しているサブクエリは対応していない

SELECT s.* FROM s WHERE s.id IN (SELECT r.id FROM r WHERE r.value > 100);<br>

もし実装するとしたら、
* サブクエリ内は毎回フルで再計算する
* サブクエリのマテリアライズド・ビューのようなものを用意し、まずサブクエリの増分リフレッシュを行い、その結果で主マテリアライズド・ビューの増分リフレッシュをする(多段マテリアライズド・ビューのような形)

## EXISTS句を使ったサブクエリの処理

SELECT * FROM s WHERE EXISTS(SELECT 1 FROM r WHERE s.id = r.id);

## 対応しているパターン

### EXISTS句で使用したテーブルと同じテーブルを主問い合わせのFROM句で使用可能
SELECT * FROM s main_s WHERE EXISTS(SELECT 1 FROM s sub_s WHERE main_s.id = sub_s.id)

###　WHERE句はEXISTS条件はAND条件で使われている場合のみ可能

いい例：<br/>
WHERE EXISTS(...) AND id > 100;<br/>
WHERE (EXISTS(...) AND id > 100) AND num = 50;<br/>
だめな例：<br/>
WHERE EXISTS(....) OR id >100;<br/>
WHERE (EXISTS(...) OR num = 50) AND id > 100;<br/>



# 実装面でのメモ

## support exists_subquery (in exists_subquery branch)

大きな追加・変更点は2点です。

### Rewrite EXISTS subquery(in WHERE clause) to LATERAL subquery(in FROM clause)

add new function called rewrite_query_for_exists_subquery().

```
SELECT t1.* 
FROM test t1 
WHERE EXISTS(SELECT 1 
             FROM test2 t2 
             WHERE t1.id = t2.id);
```

becames

```
SELECT t1.* , _exist_query."_ivm_exists_count_0__"
FROM test t1 ,
     LATERAL(SELECT 1,COUNT(*) "__ivm_exists_count_0__" 
             FROM test2 t2 
             WHERE t1.id = t2.id 
             HAVING __ivm_exists_count_0__ > 0) exist_query;
```
内部の処理の流れは、
1. WHERE句(query->jointree->quals)から、EXISTS句のサブクエリノードを抽出.(再帰処理化)
2. サブクエリノードのtargetlistにcount(*) AS "__ivm_exists_count_X__"を追加
3. サブクエリをFROM句(query->jointree->fromlist)に追加
4. サブクエリにHAVING句を追加(__ivm_exists_count__ > 0)
5. WHERE句のサブクエリ部分を 取り除く<br/>

triggerから呼び出されるIVM_immediate_maintenanceの最初にqueryをこの関数でrewriteする。
IVM_immediate_maintenanceの
  rewrittenは、差分のtemptable作成に使用
  rewritten2は、差分のtemptableを使ったmatviewの更新に使用
(ここは既存と同様)



#### __ivm_exists_count__
exists句内の条件を満たしたか判断するために、__ivm_exists_count__を追加しています。<br/>
差分計算時にこの__ivm_exists_count__について(counting algorithmの処理により)差分計算することで、exists句の条件を継続して満たしているか判断します。<br/>

EXISTS句の条件はつまり、サブクエリの結果行数(count)が > 0 であるという条件と同義であるため、countをサブクエリ内に追加しその値をもとに、EXISTS条件のtrue/falseを判断する。

通常のIMMV
* ivm_count > 0であれば、ivm_countの数だけMV上に重複タプルがあるので、その分表示
* 0になると、行が無くなるので、mvから削除

EXJSTSの場合：
* ivm_exists_count > 0 であれば、EXISTS句の条件を満たしているので1行だけ表示
* 0になると、EXISTS条件を満たしていないのでmvから削除



EXISTS句を複数個使用できるよう、列名は__ivm_exists_count_X__とした。Xは 0以上～EXISTS句の数まで。
`apply_delta`時には、差分を計算したRTEが`__ivm_exists_cout_X__`を持っていた場合、__ivm_count__の代わりにそれの列名を使用して差分適用を行う。
`apply_delta`で差分反映前にcount列を確認することで、FROM句とEXISTS句に同じテーブルが使われていても、それぞれ適切なcount列を使用して処理できる。


rewrite_query_for_counting_and_aggregation()のrewrite処理にも__ivm_exists_count__を追加。

また、隠しカラムが増えるため、Rwrite処理のApplyRetrieveRuleにも処理を追加しています。


### CREATE INCREMENTAL MATERALIZED VIEWのチェック制約
サブクエリがあった場合、EXISTS句であればエラーを返さないよう修正



### support subquery in FROM clause

This is needed for LATERAL subquery which is created by EXISTS subquery.

#### CreateIVMTriggersOnBaseTables
basetableのrelidを取得するので、rteにサブクエリがあった場合は、再帰的にサブクエリ内も探索するように修正

#### rewrite_query_for_preupdate_state
更新前テーブル(xmin < trigger_xid OR (xmin = trigger_xmin && cmin < trigger_cmin))を取得し、basetableを置き換える処理。

更新前テーブルの位置の探索をsubqueryの階層構造に対応するために再帰処理化。
再帰処理化するに伴い、stack_depthが足りなくなりがちだったため、内部の2重loopの順番を変更。

また、このときbase_Tableの位置情報を、MV_TriggerTableのrte_indexes(int型)に記録していたが、subqueryの階層構造を考慮すると、値一つでは位置情報を特定できないため、intのリストに変更。

#### calc_delta()
サブクエリに対応していなかったため、サブクエリに対応するように修正
rte配下にsubqueryがあってもindexをLISTを使って探索し、basetableを見つける。

#### register_delta_ENRs()
query内にbase tableがある場合、空のENRを作成する。
query内にサブクエリがあった場合にもbase tableを探索できるよう再帰的な関数(checkQueryHasRtable_walker)を追加。

## 制約

### サブクエリ対応

#### targetlistにサブクエリは使えない
もともとからある制約。Oracleも同様。

#### FROM句のsubqueryはシンプルなもののみ
集約やGROUP, (DISTINCT, LIMIT/OFFSET)などpull up できないものは使えない。

#### WHERE句のサブクエリ内でサブクエリは使用できない
現状だとEXISTSのみ対応しているので、EXISTS内でEXISTSは使用できない。

### EXISTS句

#### 集約関数と一緒に使用できない
この手法では、主テーブルの結合キーごとに__ivm_exisits_count__を追加することにより、EXISTSの条件を満たしているかを判断している。
そのため、主クエリで集約関数を使用した場合、集約により複数行が1行に統合されるため、各行ごとにある__ivm_exists_count__の情報が消えてしまうため、差分更新が正常にできなくなる。

#### EXISTSはWHERE句のAND配下でのみ使用可能
ORやNOT条件内でEXISTS条件を使用することはできない。




## 現状の課題
### ~~対応していないパターンへのチェック処理がない~~ 反映済

これはもちろん追加予定です。
subqueryに対しても、EXISTSもしくはFROM句の単純なsubqueryのみを許可する必要があります。
FROM句のsubqueryに対するチェック制約が正確にできていない可能性があるので調査予定(おそらくT_SubPlan扱いなのではなかろうか)

**2019/11/07 追記** <br/>
以下のパッチで制約のチェック処理およびテストを追加<br/>
https://github.com/thoshiai/pgsql-ivm/commit/f8cb480fe2b2279f89a011a9d5650926074fe064

### ~~WHERE句の条件は、EXISTS句のみ~~ 反映済
AND条件で他の条件は追加できるように修正予定。OR条件は、複雑になるので今のところ無理。
また、現状はEXISTS句は一つしか使えない。(これは、__ivm_exists_count__という固定カラムを使っているため)

**2019/11/05 追記** <br/>
以下のpatchにより、AND条件は利用可能。<br/>
https://github.com/thoshiai/pgsql-ivm/commit/6799a6cd03155ccfe5a3ca2d265b5ca559f2c244


### ~~EXISTS句内で定義されているテーブルがEXISTS句の外にあると予期せぬ動作をする。~~ 反映済
これは、現状ベーステーブルの差分計算時に条件を付けずに__ivm_count__の代わりに__ivm_exists_count__を使っているのが原因です。
apply_delta時に対象のtableの位置が"LATERAL subquery"内だった場合のみ__ivm_exists_count__を使うように条件を変更すれば問題ないかと思います。

** 2019/11/07 追記** <br/>
以下のpatchにより、EXISTS句内と同じテーブルをFROｍ句で可能に
https://github.com/thoshiai/pgsql-ivm/commit/ddfb1cbd949b4c7639e45cebc4d909e958e59259

