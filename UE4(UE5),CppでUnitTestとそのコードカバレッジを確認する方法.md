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
Github版UnrealEngine5.1 (Tag: Branch_5.1.0-release)\
(Github版UnrealEngine4.27 など、UE4でも可能です)\
VisualStudio Community 2019

OpenCppCoverage v0.9.9.0

## カバレッジレポートの確認までの手順

- [事前準備](#事前準備)
  - [OpenCppCoverageのインストール](#opencppcoverageのインストール)
  - [テスト対象のプロジェクトの準備](#テスト対象のプロジェクトの準備)
  - [OpenCppCoverageの実行時に渡す引数を構成するコンフィグファイルを作成する](#opencppcoverageの実行時に渡す引数を構成するコンフィグファイルを作成する)
- [OpenCppCoverageを通してUEのテストを実行する](#opencppcoverageを通してueのテストを実行する)
- [レポートを確認する](#レポートを確認する)


### 事前準備
1. OpenCppCoverageのインストール
2. テスト対象のプロジェクトの準備
   1. 本ドキュメントでは最初から準備する。既存プロジェクトで行う場合、適宜置き換えて下さい
3. OpenCppCoverageの実行時に渡す引数を構成するコンフィグファイルを作成する

#### OpenCppCoverageのインストール
- OpenCppCoverageの[Githubリリースページ](https://github.com/OpenCppCoverage/OpenCppCoverage/releases)からインストーラをDLして、インストールする\
インストールウィザード中に環境変数に追加するチェックがあるので、チェックが入っていることを確認して、インストールを完了させる

#### テスト対象のプロジェクトの準備
- UE5エディタで新規プロジェクトを作成\
プロジェクトは、ゲームのカテゴリからBlankのプロジェクトを選択。プロジェクト名はMyNewCppProjectとした
- テスト対象とするシンプルなクラスを作成する\
コンテンツブラウザで右クリック->新規C++クラス から作成。親クラスはBlueprintFunctionLibraryを選択し、クラスタイプはPublic、ファイル名はhogeBPFLibraryとした。(パスは自動入力に従う)\
シンプルに計算結果を返すだけの関数を一つだけ実装する。テスト結果がわかりやすいよう、条件分岐を含めておく
```hogeBPFLibrary.h
// hogeBPFLibrary.h
// Fill out your copyright notice in the Description page of Project Settings.

#pragma once

#include "CoreMinimal.h"
#include "Kismet/BlueprintFunctionLibrary.h"
#include "hogeBPFLibrary.generated.h"

/**
 * 
 */
UCLASS()
class MYNEWCPPPROJECT_API UhogeBPFLibrary : public UBlueprintFunctionLibrary
{
	GENERATED_BODY()
public:
	UFUNCTION(BlueprintCallable, Category = "hogeFunctions")
	static int32 hogeFunction(int32 arg1, int32 arg2);
	
};
```
```hogeBPFLibrary.cpp
// hogeBPFLibrary.cpp
// Fill out your copyright notice in the Description page of Project Settings.


#include "hogeBPFLibrary.h"

int32 UhogeBPFLibrary::hogeFunction(int32 arg1, int32 arg2)
{
	if (arg1 <= 0)
	{
		return -1;
	}
	const int32 sumVal = arg1 + arg2;
	return sumVal;
}
```

- テストクラスを作成する\
これはエディタではなくIDEなどから行う。Epic公式の[AutomationSpecのドキュメント](https://docs.unrealengine.com/4.26/ja/TestingAndOptimization/Automation/AutomationSpec/)に記載の作法を参考に、Source/Private/Tests/にhogeBPFLibrary.spec.cppを作成

```hogeBPFLibrry.spec.cpp
// hogeBPFLibrry.spec.cpp
#include "../../Public/hogeBPFLibrary.h"
#include "Misc/AutomationTest.h"

BEGIN_DEFINE_SPEC(hogeSpec, "MyNewCppProject.hogeBPFLibrary.hogeSpec01", EAutomationTestFlags::ProductFilter | EAutomationTestFlags::ApplicationContextMask)
UhogeBPFLibrary* hogeClass;
int32 argIntZero = 0;
int32 argIntTwo = 2;
int32 argIntFour = 4;
END_DEFINE_SPEC(hogeSpec)
void hogeSpec::Define()
{
    Describe("Execute()", [this]()
        {
            BeforeEach([this]()
                {
                    hogeClass = NewObject<UhogeBPFLibrary>();
                    hogeClass->AddToRoot();
                }
            );
            It("should return true when recieve -1", [this]()
                {
                    TestEqual("recieve -1", hogeClass->hogeFunction(argIntZero, argIntTwo), -1);
                });

            It("should return true when recieve 6", [this]()
                {
                    TestEqual("recieve 6", hogeClass->hogeFunction(argIntTwo, argIntFour), 6);
                });
            AfterEach([this]()
                {
                    hogeClass->RemoveFromRoot();
                }
            );
        });
}
```

作成後、エディタのセッションフロントエンドから正常にテスト出来ることを確認しておく\
![SpecTestCheck](https://user-images.githubusercontent.com/85291293/203578947-e4c02f2b-9722-4aed-bd57-6d950613a91c.png)



#### OpenCppCoverageの実行時に渡す引数を構成するコンフィグファイルを作成する
- OpenCppCoverage実行時の動作を調整する\
カバレッジレポートの対象にするソースや対象外にするソースの指定、動作の調整、レポートの出力形式などを調整出来る\
実行時にコマンドライン引数でも指定出来るが、コンフィグ用ファイルに記述してまとめて設定出来るので利用する\
今回は以下のように設定した(#のある行はコメントになり認識されない)
```OccConfig.txt
# レポートに含めるソースのパス。解析するソースのうちこのパスを含むソースのみレポートが出力される
sources=Source\MyNewCppProject
# テストソース自体のレポートは含めない
excluded_sources=*\Private\Tests\*
# ヘッダファイルのレポートは含めない
excluded_sources=*.h
# HTML形式でレポートを出力する
export_type=html
```
作成したコンフィグファイルは、プロジェクトのルートに TestReports ディレクトリを作成し、そこに配置する\
`G:\UnrealProjects\MyNewCppProject\TestReports\OccConfig.txt`

### OpenCppCoverageを通してUEのテストを実行する
UEのEditorを、テスト用の引数を付与してコマンドラインから実行することで、エディタ(GUI)を立ち上げずにテストを実行出来る。これをOpenCppCoverageを通して行うことで、テストのカバレッジレポートを出力する\
コマンドとしては以下のようになる\
`opencppcoverage --config_file={コンフィグファイル} -- "{エンジンディレクトリ}\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "G:\UnrealProjects\MyNewCppProject\MyNewCppProject.uproject" -ExecCmds="Automation RunTests MyNewCppProject; Quit" -NullRHI -log`

コンフィグで指定しない場合、コマンドを実行したディレクトリにレポートが出力される。\
事前準備でコンフィグファイルを配置したディレクトリ(`G:\UnrealProjects\MyNewCppProject\TestReports\`)でcmdを起動して、そこで上記コマンドでOpenCppCoverageを実行する。\
UnrealEditor-Cmd.exeが起動して、テストが実行される。終了すると、`CoverageReport-YYYY-MM-DD-HHhMMmSSs`の書式でディレクトリが生成されていて、中にはHTMLでテストのカバレッジレポートが出力されている。

### レポートを確認する
- index.htmlを開いて、出力されたレポートを確認する\
`G:\UnrealProjects\MyNewCppProject\Binaries\Win64\UnrealEditor-MyNewCppProject.dll` をクリックすると、解析したソースの内レポート対象にしたソース達のカバレッジ一覧が表示される\
見たいソースをクリックすると、詳細なカバレッジ結果を確認出来る。実行した行は緑、実行されなかった行は赤で色付けされる\
![cover75](https://user-images.githubusercontent.com/85291293/203580771-0aee5f15-ee20-47cb-8edc-d916be466474.png)


想定通りカバレッジを計測できているか確認するため、テストソースを調整する\
まずカバレッジが100％にならないようにIt()を一部コメントアウトしてテストする。\
![75Test](https://user-images.githubusercontent.com/85291293/203580937-774583e6-e228-4b17-beae-9ab5fdc87388.png)

この時のカバレッジレポート\
![cover75](https://user-images.githubusercontent.com/85291293/203580980-92a8d99a-3d08-4e53-a3a9-562d32a8d775.png)


次に100％になるようにコメントを外してテストする\
![FullTest](https://user-images.githubusercontent.com/85291293/203581007-818a4933-619a-4eac-89f9-885b0ae228dc.png)

この時のカバレッジレポート\
![cover100](https://user-images.githubusercontent.com/85291293/203581033-e689ac80-b2f2-4080-ab1c-86e0cf062082.png)

無事結果が変わっていて、正常にカバレッジの計測とそのレポートとなっていることが確認出来た\

## 参考にさせて頂いた資料・サイトなど
| 資料・サイト | 内容 | 補足 |
|--|--|--|
| https://docs.unrealengine.com/4.26/ja/TestingAndOptimization/Automation/AutomationSpec/<br>https://docs.unrealengine.com/4.26/ja/TestingAndOptimization/Automation/TechnicalGuide/ | UE4のAutomationTestingの公式ドキュメント |  |
| [ Google test + UE4 automation test + code coverage - C++](https://forums.unrealengine.com/t/a-template-for-c-project-with-test-environment-google-test-ue4-automation-test-code-coverage/145881)<br>https://github.com/NansPellicari/UE4-TPL-CppWithTestEnv | カバレッジレポートを見やすく整えるフローのテンプレートプロジェクト<br>OCCとUE4の連携の参考に。 |  |
| [Unreal C++でRubyのRSpecっぽくテストを書く](https://qiita.com/torini/items/6b34a27650ba31f29919) | AutomationSpecテストの作成の参考に。 |  |
| [[UE4] 自動テストの追加方法](http://historia.co.jp/archives/698/)<br>[[UE4] コマンドから自動テストを実行してみる](https://historia.co.jp/archives/9805/) | UE4のテストとCLI実行の参考に。他にもCLIのオプションなどの参考になる記事もあった。 |  |
|  |  |  |