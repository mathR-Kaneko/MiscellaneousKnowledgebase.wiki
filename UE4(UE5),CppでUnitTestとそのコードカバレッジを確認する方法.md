## 概要
UE4(UE5), C++のプロジェクトでAutomationSpec方式でUnitTestを行う方法と、テストのカバレッジレポートを出力・確認する方法


## このページで扱うこと
UE4でAutomationSpec方式のテストの作成方法とテスト実行方法(カバレッジ確認が主目的のため最低限)\
テスト実行時の、カバレッジを取る方法とそのレポートの確認方法(HTMLメイン、XMLでも出力出来るが今回は扱わない)\
C0水準でのカバレッジレポート

## このページで扱わないこと
Windows以外でのカバレッジ確認方法\
C1以上の水準でのカバレッジレポート\
CI/CDへの組み込み

## 確認環境
Github版UnrealEngine5.1 (Tag: Branch_5.1.0-release)
VisualStudio Community 2019

OpenCppCoverage v0.9.9.0

## 参考資料・サイトなど