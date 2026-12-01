---
title: OpenTelemetry Transformation Language が v1 に到達
linkTitle: OTTL v1
date: 2026-10-27
author: '[Tyler Helmuth](https://github.com/TylerHelmuth) (Grafana Labs)'
issue: 12163
sig: Collector SIG
default_lang_commit: 67559fc8ef7d330029c28378342ee152fb6072d4
cSpell:ignore: Genesys Helmuth ottl SigNoz xottl xprofile
---

[OpenTelemetry Transformation Language (OTTL)](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/b21bf1a21be57988b655aa03ff664dbb250d6a99/pkg/ottl) が v1 になりました。opentelemetry-collector-contrib v0.164.0 以降、OTTL はトレース、メトリクス、ログについて安定版となります。

v1 のリリースは、OTTL がテスト、ベンチマーク、ドキュメント、テレメトリに関する Collector の[「stable」の安定性基準](https://github.com/open-telemetry/opentelemetry-collector/blob/ebfdf90d82abe991c69554b31f2efc4a96622803/docs/component-stability.md#stable)を満たしたことを意味します。さらに、1.x 全体に対する互換性の約束も伴います。OTTL ステートメントを書く場合、構文と標準関数は後方互換に保たれます。OTTL の上に独自のコンポーネントを構築する場合も、Go API は互換に保たれます。

## What the v1 guarantee covers

v1 への昇格に先立ち、私たちは[文法のすべてのトークン、型、機能をレビュー](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50217)しました。[言語リファレンス](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/b21bf1a21be57988b655aa03ff664dbb250d6a99/pkg/ottl/LANGUAGE.md)に文書化されているものはすべて、1.x の間は固定されます。パス、リテラル、演算子、関数呼び出し、`where` 句が対象です。マイナーリリースで新しい構文を追加することはありますが、既存の構文を削除したり、その意味を変えたりすることはありません。

1.x の存続期間中、[標準関数セット](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/b21bf1a21be57988b655aa03ff664dbb250d6a99/pkg/ottl/ottlfuncs/README.md#function-stability)から関数を削除したり、既存のシグネチャを後方互換でない形に変更したりすることはありません。ある 1.x リリースに対してパースできるステートメントは、後のすべての 1.x リリースに対しても同じようにパースでき、同じように動作します。

この約束には代償があります。標準セットに追加する関数はすべて恒久的なものになるため、v1 以前のように関数を追加し続けることはできません。新しい関数はまず実験的（experimental）なものとして始まります。それらは [`xottl` モジュール](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/b21bf1a21be57988b655aa03ff664dbb250d6a99/pkg/ottl/xottl/ottlfuncs/README.md)に置かれ、それらを使うステートメントは [`pkg.ottl.functions.enableExperimental`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/b21bf1a21be57988b655aa03ff664dbb250d6a99/pkg/ottl/documentation.md#feature-gates) フィーチャーゲートを有効にしたときだけパースできます。`xottl` は 0.x でバージョン管理されるため、実験的な関数はどのリリースでも変更や消滅があり得ます。

関数は[昇格基準](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/b21bf1a21be57988b655aa03ff664dbb250d6a99/pkg/ottl/ottlfuncs/README.md#promotion-to-standard)を満たすと標準セットへ移ります。実験的な関数として少なくとも2回のマイナーリリースを経ていること、完全なテストとドキュメントがあること、変更の提案が開かれていないこと、ユーザーからの実際の需要があることが必要です。昇格によってシグネチャは固定されるため、実験期間はその関数の引数や振る舞いが間違っていると伝えるための時間です。

意図的に保証の対象外としているものもいくつかあります。

- [ラムダ駆動の関数](/blog/2026/lambda-powered-function-land-in-ottl/)（`Filter`、`MapEach`、`MapKeys`、`Any`、`All`、`Find`、`Reduce`、`When`）は実験的であり、今も `ottl.functions.enableLambda` フィーチャーゲートが必要です。
- プロファイルのサポートは開発中であり、別途 0.x でバージョン管理される [`xprofile` モジュール](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/b21bf1a21be57988b655aa03ff664dbb250d6a99/pkg/ottl/contexts/xprofile/README.md)へ移りました。
- `SliceGetter` のような実験的な Go API は `xottl` にあります。

contrib に同梱される transform プロセッサー、filter プロセッサー、その他のコンポーネントは実験的な関数を登録しますが、デフォルトではオフです。試すには、対応するフィーチャーゲートを有効にしてください。例えば `--feature-gates=pkg.ottl.functions.enableExperimental` です。カスタムビルドは不要です。

## What changes when you upgrade

v1 に至るまでのリリースで、私たちは 1.x 全体に持ち越したくないものを整理しました。`Base64Decode` のような長く非推奨だった関数や古いプロファイル関数を削除し、`ottl.PanicDuplicateName` や `ottl.contexts.enableOTelColContext` など、すでに stable に到達していたフィーチャーゲートも削除しました。v0.164.0 では `ottl.set.allowNil` ゲートが削除されます。これらのゲートを今も Collector に渡している場合は、アップグレード前に取り除いてください。

複数のリリースを一気に飛ばす場合は、あなたのバージョンから v0.164.0 までの間の `pkg/ottl` に関する [contrib の変更履歴](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/b21bf1a21be57988b655aa03ff664dbb250d6a99/CHANGELOG.md)のエントリを読んでください。

## How we got here

OTTL は 2022 年に、transform プロセッサーの設定言語として始まりました。今日、opentelemetry-collector-contrib の14のコンポーネントが設定で OTTL を受け付けます。

- プロセッサー: transform、filter、tail sampling、adaptive tail sampling、log deduplication、lookup、partitioning、span pruning
- コネクター: routing、count、sum、signal to metrics
- エクスポーター: Honeycomb marker、NATS

[2026 Collector アンケート](/blog/2026/otel-collector-follow-up-survey-analysis/)では、transform プロセッサーと routing コネクターの両方が、2025年から大幅な利用増を示しました。

OTTL の安定化は、Collector SIG の[「Stable by Default」](/blog/2025/stability-proposal-announcement/)の取り組みの一部であり、[最も使われている Collector コンポーネントを安定化する](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/44130)という、より大きな取り組みの一部でもあります。私たちは2026年4月に [OTTL 安定化トラッキング Issue](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/47305)を開き、夏の間にテスト、ドキュメント、オブザーバビリティの要件に取り組みました。より難しかった問いは、関数セットにとって「固定」が何を意味すべきかでした。その答えは [#50927](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50927) で出され、実験的な関数のプロセスはそこから生まれました。

[卒業リクエスト](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/51068)には、New Relic、Grafana Labs、SigNoz、Genesys から本番利用の支持が集まりました。New Relic は顧客が使わないホストメトリクスを捨てることで、取り込みコストを削減しています。Grafana Labs は自社の Grafana Cloud パイプラインで、すべてのシグナルにクラスタとネームスペースの属性をコピーしています。SigNoz は、顧客が取り込み量を制御する手段として filter プロセッサーの条件を文書化しています。Genesys は OTTL を使って Prometheus メトリクスを OpenTelemetry にマッピングし、CloudWatch メトリクスを処理しています。New Relic と SigNoz はどちらも、自社の Collector ディストリビューションに OTTL ベースのコンポーネントを同梱しています。これらの支持が揃ったことで、[#51236](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51236) がトレース、メトリクス、ログを stable へ昇格させました。

## What comes next

OTTL が v1 になった今、次は transform プロセッサーです。私たちは[それを stable へ昇格させる作業を積極的に進めて](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/47306)おり、そのテスト、ドキュメント、設定、オブザーバビリティのレビューはすでに完了しています。

ラムダ関数とその Go API を v1 の保証に加える作業も進めています。ラムダはキャッシュ以来 OTTL に追加された最大の機能で、関数の書き方を完全に変え、OTTL では以前扱えなかった変換シナリオを可能にします。ラムダを使っている方は、[Collector Contrib リポジトリ](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues)で Issue の形でフィードバック（良かった点・悪かった点）を送ってください。プロファイルシグナルが安定したら、`xprofile` を v1 の保証に加えることも検討します。

協力したい方にとって、実験的な関数は最も始めやすい場所です。試してみて、ユースケースに合わないときは Issue を開いてください。質問に答えたり、プルリクエストをレビューしたり、[`pkg/ottl`](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues?q=is%3Aopen+is%3Aissue+label%3Apkg%2Fottl) ラベルの付いた Issue を引き受けたりすることもできます。OTTL が初めての方は、[テレメトリの変換](/docs/collector/transforming-telemetry/)から始めて、CNCF Slack の `#otel-collector` チャンネルで私たちを見つけてください。
