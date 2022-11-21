本稿ではSolverとLoadCoordinator (LC)間の通信によるオブジェクトの受け渡しについて説明します。

CMAP-DeepBKZではCMAPLAPライブラリをベースに作成されており、
CMAPLAPで用意されている通信APIを用いてプロセス間のオブジェクトの受け渡しを行います。
さらにCMAPLAPの通信APIはUG frameworkの通信APIを使用しています。

UGではParaCommクラスにて具体的なオブジェクトの通信が定義されています。
(1) MPIライブラリを用いて通信を行うものと、(2) スレッド通信として擬似的にMPI通信を模した実装の2種類がありますが、ここではMPI通信の場合を例に紹介を進めます。

## Case 1: Solver → LC

まず一つ目の例としてRankAで実行中のDeepBKZアルゴリズムがLCに基底を送信する場合を考えます。
CMAP-DeepBKZでは基本的にはstatusメッセージとして自身の基底+alphaの情報をLCに送信します。

下記のコードがその実装例です。基底はint型で送信するのが前提となっているため、（念の為）基底をintにcastしてから送信しています。

[CmapExDeepBkz::sendStatus](https://github.com/nariaki3551/cmapdeepbkz/blob/e6625d0a7bace73c64845ed429d4464345cb493a/src/ug_deepbkz/cmapDeepBkzParaSolver.cpp#L218-L228)
```cpp
   void sendStatus(
         )
   {
      ParaCMapLAP::LatticeBasis<int> _basis = L->basis.template cast<int>();
      cmapLapParaSolver->sendSolverState(
            _basis,
            -1,   // blocksize
            -1,   // number of tours
            -1    // running time
            );
   }
```

memo: intではなく
