# 2026-10

生命動態のデータサイエンス / DATA SCIENCE FOR GENOME DYNAMICS [DS2]  
[K-LMS](https://lms.keio.jp/courses/148118)  
[Syllabus](https://gslbs.keio.jp/syllabus/detail?ttblyr=2026&entno=25014&lang=en)

----------

## Class Schedule & Materials
**講義日程と資料**

- [授業カレンダー](https://www.sfc.keio.ac.jp/contact/class_calendar.html) | [Class Calendar](https://www.sfc.keio.ac.jp/en/contact/class_calendar.html)
  - [2026年度 SFC授業カレンダー（2026.9.10更新）](https://www.keio.ac.jp/files/bac19d34f81c2e377e21ffc9fb4e8679620adb59150334dc836e429f1208c4a6) | [SFC Calendars for 2026（Update September 10, 2026）](https://www.keio.ac.jp/files/8d4e8dd50c18496e1ce1439aa1581c95df0c536c87a33ef8c612dc38737d0421)
- 2026-10-06 No. 1 - イントロダクション Introduction
  - [R RStudio](#r-rstudio)
  - 課題1 [assignment 1](https://github.com/haruosuz/DS4GD/blob/master/2026-10/CaseStudy.md#assignment-1)
- 2026-10-13 No. 2 - R言語入門 Introduction to R
  - [scripts_ds4gd.zip](https://github.com/haruosuz/DS4GD/raw/master/2026-10/scripts_ds4gd.zip) my_chapter_installr.R
  - 課題2 [assignment 2](https://github.com/haruosuz/DS4GD/blob/master/2026-10/CaseStudy.md#assignment-2) my_setup_packages.R
- 2026-10-20 No. 3 - DNA配列解析(1) DNA Sequence Statistics (1)
  - データの検索 [NCBI Datasets](https://github.com/haruosuz/DS4GD/blob/master/CaseStudy.md#ncbi-datasets)
  - ゲノムの特徴 [Genome signature](https://github.com/haruosuz/DS4GD/blob/master/CaseStudy.md#genome-signature)
  - [scripts_ds4gd.zip](https://github.com/haruosuz/DS4GD/raw/master/2026-10/scripts_ds4gd.zip) my_chapter1_dna1.R
  - 課題3 [assignment 3](https://github.com/haruosuz/DS4GD/blob/master/2026-10/CaseStudy.md#assignment-3)
- 2026-10-27 No. 4 - DNA配列解析(2) DNA Sequence Statistics (2) | more introduction to R
  - [scripts_ds4gd.zip](https://github.com/haruosuz/DS4GD/raw/master/2026-10/scripts_ds4gd.zip) my_chapter2_dna2.R
  - 課題4 [assignment 4](https://github.com/haruosuz/DS4GD/blob/master/2026-10/CaseStudy.md#assignment-4)
- 2026-11-03 No. 5 - DNA配列解析(2) DNA Sequence Statistics (2) | sliding window | k-mer
  - [scripts_ds4gd.zip](https://github.com/haruosuz/DS4GD/raw/master/2026-10/scripts_ds4gd.zip) my_chapter2_dna2.R
  - 配列類似性検索 NCBI BLAST [blastn](https://github.com/haruosuz/DS4GD/blob/master/CaseStudy.md#blastn)
- 2026-11-10 No. 6 - タンパク質配列データベース UniProt | ドットプロット Dotplot
  - [scripts_ds4gd.zip](https://github.com/haruosuz/DS4GD/raw/master/2026-10/scripts_ds4gd.zip) my_chapter4_align.R
  - 配列類似性検索 NCBI BLAST [blastp](https://github.com/haruosuz/DS4GD/blob/master/CaseStudy.md#blastp)
- 2026-11-17 No. 7 - [Online] ペアワイズ配列アラインメント Pairwise Sequence Alignment
  - [scripts_ds4gd.zip](https://github.com/haruosuz/DS4GD/raw/master/2026-10/scripts_ds4gd.zip) my_chapter4_align.R
  - 課題7 [assignment 7](https://github.com/haruosuz/DS4GD/blob/master/2026-10/CaseStudy.md#assignment-7)
- 2026-11-18 ～ 2026-11-24 三田祭（準備・片付含む） Mita Festival (Prep / clean up)
- 2026-12-01 No. 8 - [Online] 相同 Homolog
  - 相同性のテスト [Test the homology](https://github.com/haruosuz/DS4GD/blob/master/CaseStudy.md#blast_2_sequences)
  - 課題8 [assignment 8](https://github.com/haruosuz/DS4GD/blob/master/2026-10/CaseStudy.md#assignment-8)
- 2026-12-08 No. 9 - [Online] 中間発表 [Midterm presentation](#midterm-presentation)
  - [scripts_ds4gd.zip](https://github.com/haruosuz/DS4GD/raw/master/2026-10/scripts_ds4gd.zip) my_test1_dna.R | my_test2_kmer.R | my_test3_dotplot.R
- 2026-12-15 No. 10 - [Online] 系統樹の推定 Phylogenetic Tree Inference using UPGMA
  - 系統樹の一般的構造 [The general structure of a phylogenetic tree](https://pmc.ncbi.nlm.nih.gov/articles/PMC11117635/#bioengineering-11-00480-f001)
  - 課題10 [assignment 10](https://github.com/haruosuz/DS4GD/blob/master/2026-10/CaseStudy.md#assignment-10)
  - [scripts_ds4gd.zip](https://github.com/haruosuz/DS4GD/raw/master/2026-10/scripts_ds4gd.zip) my_tree_aa/my_tree_aa.R
- 2026-12-22 No. 11 - [Online] 多重整列と系統樹 Multiple Alignment and Phylogenetic trees
  - 課題11 [assignment 11](https://github.com/haruosuz/DS4GD/blob/master/2026-10/CaseStudy.md#assignment-11)
  - [scripts_ds4gd.zip](https://github.com/haruosuz/DS4GD/raw/master/2026-10/scripts_ds4gd.zip) my_assignment_5_msa_tree.R
- 2026-12-27 ～ 2027-01-04 K-LMS停止期間 / K-LMS Suspension Period (9:00 a.m. Dec 27 to morning Jan 4, tentative)
- 湘南藤沢キャンパス一斉休業 Office closed（12/28～1/5）※1月5日は授業
- 2027-01-05 No. 12 - 外群 Outgroup
- 2027-01-12 No. 13 - 最終レポート Final report
  - [scripts_ds4gd.zip](https://github.com/haruosuz/DS4GD/raw/master/2026-10/scripts_ds4gd.zip) my_ds4gd_report.R
  - 最終課題 [assignment final](https://github.com/haruosuz/DS4GD/blob/master/2026-10/CaseStudy.md#assignment-final)
- 2027-01-19 No. 14 - [Online] 最終回 final class
  - 最終発表 [Final presentation](#final-presentation)

----------
## Midterm presentation
**中間発表**

Presentation time: Maximum of 3 minutes per person. Share your midterm report (`my_ds4gd_report.html` file) and explain your sequence analysis findings. For example, describe the genome sequence analyzed (length, GC content, and k-mer rho statistic) and the pairwise alignment of homologous protein sequences (query and subject sequences obtained via BLAST search, dotplot, and alignment statistics).

発表時間：1人あたり最大3分。中間レポート（`my_ds4gd_report.html` ファイル）を画面共有し、配列解析の結果を報告する。例えば、解析したゲノム配列の特徴（配列長、GC含量、k-mer rho統計量）や、相同タンパク質配列のペアワイズアラインメント（BLAST検索で取得したクエリと類似配列、ドットプロット、アラインメントの統計量）について説明する。

----------
## Final presentation
**最終発表**

Presentation time: Maximum of 3 minutes per person. Submit a video (`.mp4` file) that shares your screen to show the contents of your final report (`my_ds4gd_report.html` file) and explains your sequence analysis findings. Showing your face on camera is not required, but ensure that the report contents are visible on screen. For example, describe the genome sequence analyzed, the protein-coding sequence (CDS) used as the query and the subject sequences obtained in the BLAST search (homologous sequences used for alignment and phylogenetic analysis), and the rooted phylogenetic tree (ingroup, outgroup, sister group).

発表時間：1人あたり最大3分。最終レポート（`my_ds4gd_report.html` ファイル）の内容を画面共有し、配列解析の結果を報告する動画ファイル（`.mp4`）を提出する。自身の顔をカメラで映す必要はないが、作成した `.html` ファイルのレポート内容を画面に映して示すこととする。例えば、解析したゲノム配列、BLAST検索でクエリとしたタンパク質コード配列（CDS）と得られた類似配列（アラインメントや系統解析に用いた相同配列）、有根系統樹（内群、外群、姉妹群）について説明する。

----------
## References
**参考文献**

- [2011-06-10 Avril Coghlan - "A Little Book of R For Bioinformatics"](https://github.com/haruosuz/r4bioinfo/tree/master/R_Avril_Coghlan)
- [CAMPBELL BIOLOGY, 11th edition ; キャンベル生物学 原書11版, 丸善出版, (2018/3/20), 1704p.](https://www.maruzen-publishing.co.jp/book/b10112384.html)
  - 26章 系統と生命の樹 [Phylogeny and the Tree of Life (pdf)](https://www.maruzen-publishing.co.jp/files/書籍営業部/講義用資料/2018/キャンベル11授業用パワポサンプル26_Lecture_Presentation.pdf)

----------
## R RStudio

- [Posit Cloud (formerly RStudio Cloud)](https://github.com/haruosuz/r4bioinfo/blob/master/references/RStudioCloud.md)
  - 2023.12.12 | 52:32 | "Posit Cloud (旧：RStudio Cloud) を用いて生物配列データ解析に取り組む @ AJACSオンライン18" https://doi.org/10.7875/togotv.2023.087
  - 2021-03-18 | 04:00 | "RStudio Cloud を使ってウェブブラウザ上でR(Studio)を利用する" https://doi.org/10.7875/togotv.2021.022
- 2023/02/01 | Equitable Equations | Learn R in 39 minutes https://www.youtube.com/watch?v=yZ0bV2Afkjc
- 2022/07/12 | 20:20 | 白黒パンダの統計教室 | 基礎から始める　R言語を使った統計解析　第１回『RとRstudioのインストールと初期設定』 https://www.youtube.com/watch?v=vdTte2Wsx1I
- 2022/04/17 | 13:01 | 三木 健miki takeshi | RStudioで広がる統計解析：RStudioのインストール https://www.youtube.com/watch?v=GtR1qCB-tfc
- 2021/02/16 | 5:23 | R Programming - DDS | "How to download and install R and RStudio" https://youtu.be/TFGYlKvQEQ4
- 2020-01-25 | 5:17 | Pydemy | "R - Install R and R Studio on Windows, Mac, Linux (2020) - R Programming Tutorial for Beginners" https://youtu.be/YBAWVNWiZlU
- 2020-10-11 | 6:00 | R for Ecology | "R for Ecologists (lesson 1) Installing R and RStudio" https://youtu.be/YKvkXKeGoa8
- 2019/08/27 [Introduction to R Programming - Data Science Dojo](https://www.youtube.com/playlist?list=PL8eNk_zTBST8j2BU5HYFQogdCjtrHyQAx)
- 2018.04.08 | 5:18 | "統計解析ソフト「R」の使い方 〜Rの導入・パッケージの導入・作図・統計解析の基本編〜" https://doi.org/10.7875/togotv.2018.098
- 2017.05.12 | 7:42 | "RStudioでRを直感的に使おう MacOS版 2017" https://doi.org/10.7875/togotv.2017.043
- 2014.02.21 | 11:06 | "RStudioでRを直感的に使おう" https://doi.org/10.7875/togotv.2014.008

<img src="https://d33wubrfki0l68.cloudfront.net/8a64bb047429d7ae0e2acae35c40e421e6439bf6/80e5d/diagrams/rstudio-editor.png" alt="https://r4ds.had.co.nz/workflow-scripts.html" width=50%>

----------

