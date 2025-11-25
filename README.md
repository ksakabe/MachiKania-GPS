# MachiKania-GPS

MachiKaniaでGPS受信モジュール（GY-NEO6MV3）を使用するプログラムのです。

GPS受信モジュールは電源投入後､測位に成功すると測位結果を`NMEA（National Marine Electronics Association）`形式のテキストデータとしてシリアル通信で出力しています。MachiKaniaでこれを受信し､必要なデータを含むセンテンスを抜き出して処理します。

