# ことのおこり
ARMで機能てんこ盛りだけど安価なボードが秋月で買えた。先日、HDDが飛んでしまって過去に作った開発環境やソースコードが無くなった(涙

ので。それを機にネット上のリポジトリにコードを置くことにした。
# ハードウェア
秋月で購入。
[秋月のSTM32F4Discovery](http://akizukidenshi.com/catalog/g/gM-05313/)

# ソフトウェア

## 開発環境
### Launchpad + Eclipse
今時（2014年2月）のお勧めな ARM用GCC は
[Launchpad提供のGNU Tools for ARM Embedded Processors ](https://launchpad.net/gcc-arm-embedded)
らしい。以前はMentorGraphics提供の[Sourcery CodeBench Lite Edition](http://www.mentorg.co.jp/embedded-software/sourcery-tools/sourcery-codebench/editions/lite-edition/)だったのだが、ユーザ登録が必要なこともあるが、
[ねむいさんによると使い勝手や性能もlaunchpad 製のほうがよいらしい。](http://nemuisan.blog.bai.ne.jp/?cid=7429)有益な情報に感謝。

### [CooCox CoIDE](http://www.coocox.org/CooCox_CoIDE.htm)  
最近知った ARM専用の IDE.さすがに専用品だけあって、使いやすい! STMicro やNXT、Atmel 等のいろんなベンダー製のマイコンに対応しており、スタートアップルーチンやリンカスクリプトがついて来る。とても楽。
## [周辺機器のサンプルコード](https://github.com/kzono/stm32f4_Discovery/wiki/%E5%91%A8%E8%BE%BA%E6%A9%9F%E5%99%A8%E3%81%AE%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%82%B3%E3%83%BC%E3%83%89)
