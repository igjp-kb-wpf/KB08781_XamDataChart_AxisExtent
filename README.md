# XamDataChart グラフの右側の余白を増やしたい

XamDataChart で、グラフの右側の余白を増やすサンプルです。
Y 軸の `AxisLabelSettings.Location` を `OutsideRight` にして、`Extent` プロパティで余白の量を指定します。

詳しい解説は、KB 記事「[XamDataChart グラフの右側の余白を増やしたい](https://kb.jp.infragistics.com/?p=8781)」を参照してください。

## ポイント

- [MainWindow.xaml](XamDataChart_AxisExtent/MainWindow.xaml): 2 つ目の `NumericYAxis` (`yAxis2`) の `AxisLabelSettings` に、`Location="OutsideRight"` と `Extent="100"` を指定しています。
- [MainWindow.xaml.cs](XamDataChart_AxisExtent/MainWindow.xaml.cs): グラフにバインドするサンプルデータ (`MainModel`) を用意しています。

## 実行方法

Visual Studio でソリューション `XamDataChart_AxisExtent.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics WPF 2022 Volume 1 (22.1) のアセンブリを参照します。実行には、この製品のインストールが必要です。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
