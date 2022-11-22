本稿ではSolverとLoadCoordinator (LC)間の通信によるオブジェクトの受け渡しについて説明します。

CMAP-DeepBKZではCMAPLAPライブラリをベースに作成されており、
CMAPLAPで用意されている通信APIを用いてプロセス間のオブジェクトの受け渡しを行います。
さらにCMAPLAPの通信APIはUG frameworkの通信APIを使用しています。

UGではParaCommクラスにて具体的なオブジェクトの通信が定義されています。
(1) MPIライブラリを用いて通信を行うものと、(2) スレッド通信として擬似的にMPI通信を模した実装の2種類がありますが、ここではMPI通信の場合を例に紹介を進めます。

## Case 1: Solver → LC

まず一つ目の例としてRankAで実行中のDeepBKZアルゴリズムがLCに基底を送信する場合を考えます。
CMAP-DeepBKZでは基本的にはstatusメッセージとして自身の基底+alphaの情報をLCに送信します。
下の図は通信順序のアウトラインを示しています。

![](https://user-images.githubusercontent.com/21208556/203181515-51fd63c3-377f-4bd9-b986-ee0e1b50ffbc.png)

### Algorithm が ParaSolver　への送信要請

まずアルゴリズム側がParaSolverにstatusの送信要請を行います。
[CmapExDeepBkz::sendStatus](https://github.com/nariaki3551/cmapdeepbkz/blob/e6625d0a7bace73c64845ed429d4464345cb493a/src/ug_deepbkz/cmapDeepBkzParaSolver.cpp#L218-L228)がその実装例です。基底はint型で送信するのが前提となっているため、（念の為）基底をintにcastしてから送信しています。

### ParaSolver から MPI_ISend　の呼び出し

ParaSolverの中でstatus情報を直列化してからMPI_ISendを呼び出します。MPIを用いた通信ではメモリ空間の中のユーザーから触れないシステムメモリを介して行われます。
MPI_ISendの場合は相手側のシステムメモリに情報を（一方的に）送りつけるため、まずシステムメモリに送信情報のバッファを作成し、
相手の、ここではLCのプロセスにデータを送信、それは相手のプロセスで受信されシステムメモリに格納されます。

### MPI_IProbe　と MPI_IRecv　によるstatusの受信

LCでは常に受信メッセージの確認をしています。MPI_IProbeを用いることで、今どの種類のメッセージが受信済み（ユーザーにとっては受信待ち）の状態なのかを判別することができます。もしstatusメッセージが受信済みであれば、statusメッセージ用のハンドラを呼び出してその処理を行います。CMAP-DeepBKZでは受け取った基底の順序を比較して、必要であればGlobal基底の更新を行います。[cmapDeepBkzParaLoadCoordinator::processTagSolverState](https://github.com/nariaki3551/cmapdeepbkz/blob/748fde4bad146ab6c779d697a97dd842e733237c/src/ug_deepbkz/cmapDeepBkzParaLoadCoordinator.cpp#L108-L290)

### processTagSolverStateによる受信メッセージの処理

基底の比較はGSOベクトルノルム列を用いて行われます。コードとしては[Lattice::isMoreReducedThan](https://github.com/nariaki3551/cmapdeepbkz/blob/748fde4bad146ab6c779d697a97dd842e733237c/src/laptools/Lattice.cpp#L813-L840)に実装されてある通りです。（Global基底はsharedLatticeとして管理しています。）　もし受信した基底がGlobal基底よりも小さければそれをglobal基底を入れ替えます [コード](https://github.com/nariaki3551/cmapdeepbkz/blob/748fde4bad146ab6c779d697a97dd842e733237c/src/ug_deepbkz/cmapDeepBkzParaLoadCoordinator.cpp#L207-L228)。 もしそうでなければ、逆にGlobal基底をSolverに送信します　[コード](https://github.com/nariaki3551/cmapdeepbkz/blob/748fde4bad146ab6c779d697a97dd842e733237c/src/ug_deepbkz/cmapDeepBkzParaLoadCoordinator.cpp#L229-L239)。
