# Isabelle/HOL入門っぽく書いた備忘録

# とりあえず読めばよいもの。
インストールディレクトリ/doc/tutorial.pdf

## 証明ファイル
まず、theoryの名前を決める。ToyThoeryとか。ここではOrdinalScaleとしてみる。その場合は

     theory OrdinalScale

* ファイル名の拡張子はthyで、ファイル名の本体部分は、theory名と一致させる。ここではOrdinalScale.thyということになる。
* インポートするtheoryがあれば、それをimportsから始まる行に記述する。
Aincrad
FairyDance
PhantomBullet
MothersRosario
というtheoryをインポートするとすると、

     imports Aincrad FairyDance PhantomBullet MothersRosario

と書けばよい。全体としては次のようになる。

     theory OrdinalScale
     imports Aincrad FairyDance PhantomBullet MothersRosario
     begin
        宣言とか定義とか証明
     end