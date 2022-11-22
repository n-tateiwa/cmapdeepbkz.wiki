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

![](https://user-images.githubusercontent.com/21208556/203188063-d5ed88ee-910f-4cad-9bc3-e3a677b15872.png)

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

## Case2: LC → Solver

2つ目の例としてLCからSolverへ基底を送信する場合の通信手順を説明します。

![](https://user-images.githubusercontent.com/21208556/203188387-4070c760-3236-42c4-ae7b-1c9559ef8259.png)

### LCからMPI_ISendの呼び出し

LCからSolverへ基底を送信する場合は、まず基底送信用のParaBasisオブジェクトを作成します。ParaBasis::send()を実行すると、行列情報が直列化されて指定したプロセスへ情報をMPI_ISendにより送信されます。Case1と同様にシステムメモリを介して通信は行われ、相手のプロセスのシステムメモリに情報が格納されます。

### システムメモリからParaSolverへの情報の取り出し

Rank Aが基底を受信しているかはCase1と同様にMPI_IProbeを用いて行われ、その受信メッセージのタイプ、この場合は基底を受信しているため、それに応じたハンドラを呼び出します。
CMAP-DeepBKZでは単に、ParaSolverが受信した基底を保持するだけです。[CMapLapParaSolver::processTagBasis](https://github.com/nariaki3551/cmapdeepbkz/blob/748fde4bad146ab6c779d697a97dd842e733237c/src/ug_cmaplap/cmapLapParaSolver.cpp#L895-L926)

### アルゴリズムへ基底の受け渡し

ParaSolverがすでに受信した基底を保持しているので、アルゴリズムサイドは好きなタイミングでその基底を取り出すことができます。もしアルゴリズムがアクセスする前に新しい基底を受信した場合は、前に受け取った基底は破棄され新しく受信した基底のみ保持されます（ここは仕様でそうなっており、変更は可能）。

ParaSolverが持つ基底を取り出すのは[CMapLapParaSolver::getReceivedBasis](https://github.com/nariaki3551/cmapdeepbkz/blob/748fde4bad146ab6c779d697a97dd842e733237c/src/ug_cmaplap/cmapLapParaSolver.h#L533-L544)で行えます。注意が必要なのは、ParaSolverから基底を取り出した後はParaSolverからその基底が破棄されるので、アルゴリズムが同一の基底を取り出せるのは基本的に1回です。（また、新しい基底をLCから受け取れば、それをアルゴリズムが受け取り可能になります。）

### それ以外の注意

ここでSolverプロセスの中で、ParaSolverは独立したスレッドで動いている**わけではありません**。そのためアルゴリズム側から定期的にParaSolverの受信に関するメソッド[cmapLapParaSolver::iReceiveMessages](https://github.com/nariaki3551/cmapdeepbkz/blob/748fde4bad146ab6c779d697a97dd842e733237c/src/ug_cmaplap/cmapLapParaSolver.cpp#L1244-L1317)を実行する必要があります。もし、このメソッドを実行しないと受信したメッセージをシステムメモリからユーザーメモリへ移動させることができません。LCとSolverでは基底の情報以外にもTaskであったり、それ以外の命令（アルゴリズムの終了リクエストや、基底の送信リクエストなど）も送られてくるため、ある程度高頻度に呼び出すことを推奨します。
