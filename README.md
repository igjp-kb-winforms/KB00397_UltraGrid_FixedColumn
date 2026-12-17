# UltraGrid 列を固定する方法

UltraGrid で、特定の列を固定して、横スクロールしても常に表示されるようにするサンプルです。
`UseFixedHeaders` を有効にして、固定したい列のヘッダの `Fixed` を `True` にします。

詳しい解説は、KB 記事「[UltraGrid 列を固定する方法](https://kb.jp.infragistics.com/?p=397)」を参照してください。

## ポイント

- [Form1.cs](UltraGrid_FixedColumn_CS/Form1.cs): `DisplayLayout.UseFixedHeaders` を `true` にして、`ID` 列の `Header.Fixed` を `true` にしています。

## 実行方法

Visual Studio でソリューション `UltraGrid_FixedColumn_CS.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.2 です。
Infragistics Windows Forms v19.1 のアセンブリ (`Infragistics4.*.v19.1`) への参照が必要です。サンプルには含まれていないため、該当する版の製品をインストールするか、参照を設定し直してください。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
