# 履歴書スタイル

## 比較

`rireki.sty` の主要な変更点（B5 → A4）:

| 項目 | B5版（オリジナル） | A4版 |
|------|-------------------|------|
| 用紙サイズ | 182×257mm | 210×297mm |
| 枠の幅 | 149.5mm | 172mm |
| 名前欄の幅 | 98mm | 113mm |
| 住所欄の幅 | 117mm | 135mm |
| 履歴リスト 1行の高さ | 7.68421mm | 8.0mm |
| 履歴リスト 前半行数 | 19行 | 22行 |
| 説明幅 | 124.5mm | 147mm |
| ページ1原点 | (20, 24) | (23, 28) |
| ページ2原点 | (12.5, 24) | (15, 28) |
| 氏名住所枠の高さ | 66.5mm | 74mm |
| 学歴職歴枠(p1)の高さ | 152mm | 182mm |
| 免許・資格枠の高さ | 75mm | 78mm |
| 志望の動機枠の高さ | 51mm | 65mm |
| 本人希望記入欄枠の高さ | 52mm | 65mm |
| 電話欄幅 | 32.5mm | 37mm |

※ 写真位置・各罫線位置・コンテンツ配置も比例調整

## 以下オリジナルREADME

```
 
  Copyright (c) 1996, 1998, 1999, 2000, 2003, 2004, 2006,
	2013, 2014, 2016, 2020
  Tama Communications Corporation. All rights reserved.
 
  Redistribution and use in source and binary forms, with or without
  modification, are permitted provided that the following conditions
  are met:
  1. Redistributions of source code must retain the above copyright
     notice, this list of conditions and the following disclaimer.
  2. Redistributions in binary form must reproduce the above copyright
     notice, this list of conditions and the following disclaimer in the
     documentation and/or other materials provided with the distribution.
 
  THIS SOFTWARE IS PROVIDED BY THE AUTHOR AND CONTRIBUTORS ``AS IS'' AND
  ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
  IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
  ARE DISCLAIMED.  IN NO EVENT SHALL THE AUTHOR OR CONTRIBUTORS BE LIABLE
  FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
  DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS
  OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
  HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
  LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY
  OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF
  SUCH DAMAGE.
 
                ----------------------------------

履歴書スタイル(B5サイズ x 2)

						2020/6/30 有限会社多摩通信社

履歴書を作成するためのスタイルファイルです。

一度必要事項を埋めてしまえば、後はいくらでも履歴書が生成出来ますので、
就職活動の合理化が図れます。


対応LaTeX:
	upLaTeX またはluaLaTeX
漢字コード:
	UTF-8
履歴書サイズ:
	B5 x 2 (市販のものと同じ大きさです)
出力用紙:
	B5用紙
	B5用紙2枚に見開きイメージで印刷しますので、2枚並べてB4用紙に
	コピーしてお使いください。
最新のものは下記の場所にございます。

	http://www.tamacom.com/rireki-j.html

------------------------------------------------------------------------------
[使用方法]
------------------------------------------------------------------------------

1. 履歴書の必要事項を記入する

	rireki.tex をコピーして、注釈を参考にしながら必要項目を記入します。
	一度rireki.tex をそのままコンパイルして出力してみることをおすすめします。

	学歴と職歴の間に空行を入れるには \空行挿入 オプションを指定します。

2. luaLaTeX を使用する場合の設定

	rireki.tex の上部の \lualatextrue を有効にします。

3. PDF ファイルを生成する

	(upLaTeX の場合)
	$ uplatex rireki
	$ dvipdfmx -p jisb5 rireki.dvi

	(luaLaTeX の場合)
	$ lualatex rireki
	
4. PDFファイルを出力する

	Adobe Reader を用いて紙に出力します。
	プリンタがない場合は、コンビニのプリントサービスを利用します。

------------------------------------------------------------------------------
[トラブルシューティング]
------------------------------------------------------------------------------

o 本スタイルファイルは、UTF-8で記述されています。
  ご使用のTeXがUTF-8版でない場合は、rireki.sty およびrireki.tex をご使用の
  TeXの対応コードに変換した上で、ご利用ください。

o 不具合などございましたら、弊社問い合わせ窓口までメールでご連絡いただければ
  幸いです。

------------------------------------------------------------------------------
[履歴書猿人のご紹介]
------------------------------------------------------------------------------

「履歴書猿人」(https://www.tamacom.com/engine/rireki2/) という履歴書作成のための
Webアプリケーションを公開しております。TeX の知識なしにTeX の履歴書が作成でき、
様々なカスタマイズも可能です。ご利用いただけると幸いです。

それではご健闘をお祈り致します。
```
