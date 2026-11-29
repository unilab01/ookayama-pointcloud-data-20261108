# Ookayama Point Cloud Data (2026-11-08 + 11-21 runs, rebuilt 2026-11-30)

[Ookayama Point Cloud Viewer](https://unilab01.github.io/ookayama-pointcloud-viewer/colormap/) が読み込む点群データです（GitHub Pages で配信）。

- `fusion_1130/`: Potree 2.0 形式（BROTLI）、5887 万点。
  11/08 と 11/21 午後の 8 走行を RTK FIX を基準に統合し、床の二重を高さだけ動かして 1 枚にそろえ、カメラ画像から面の色を付け、さらに照明の色かぶり（道路の青紫など）を床の色から推定して割り戻した地図（5 cm サーフェル、色付き 2.85 億点）を、GitHub Pages の 1 GB 制限に収まるよう間引いたもの。色の付いた点は 13 cm、色の付かなかった点（灰色）は 25 cm ごとに位置と色を平均しています。
  2026-11-30 版: 11/21 16:33 の走行のうち RTK FIX が途切れて東へ約 3 m ずれていた区間（開始から 775–995 秒）の点と画像を除いて作り直し、壁の二重を解消した。
  以前の版（fusion_1127、v2、v1）は git の履歴に残っている。
- `octree.bin` は GitHub の 1 ファイル 100 MB 制限のため `octree_000.zip`… に分割し、`metadata.json` の `octreeParts` に各ファイルの開始バイトを記録しています。拡張子 `.zip` は、GitHub Pages が `.bin` を gzip で配って Range 読み込みが壊れるのを避けるためで、中身は Potree 2.0 のままです（`hierarchy.zip` も同じ）。
- 作り方: tsubame-colormap の fusion（T16 + floorfix）の照明補正版 color_wb/ を `web/export_las_pages.py --color-voxel 0.13 --gray-voxel 0.25` で LAS にし、PotreeConverter 2.1.1（`--encoding BROTLI --attributes rgb`）で変換して `web/split_octree.py` で分割。
