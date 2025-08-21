clipboard 概要
このページでは新規のプロダクトのバックエンド開発において、保守性を高めることを目的とし、ソフトウェアの設計思想を導入するための指針やメリット等を解説する。

triangular flag 現状の課題・問題点
マゼラン等のプロダクトでは開発ガイドラインは定められているものの、特定のアーキテクチャが採用されていないため、以下の課題・問題点が発生する可能性が高い。

課題・問題点

詳細

コード保守性の低下

特定のアーキテクチャやDDDに基づくモジュール化やレイヤリングの手法を使用しない場合、コードの保守性が低下する可能性があります。コードが散在していたり、ビジネスルールが分散してしまったりすることで、変更が困難になります。

可読性・統一性の低下

アーキテクチャやモジュール化の指針がない場合、他の開発者やチームメンバーがコードを理解しにくくなる可能性があります。

テストの困難さ

特定のアーキテクチャやDDDに基づくモジュール化は、単体テストや統合テストのしやすさを向上させます。一方で、アーキテクチャがない場合、テストの設計や実行が困難になります。

可変性と拡張性の制限

特定のアーキテクチャやDDDに基づく設計は、将来の変更や機能の追加に対して柔軟性と拡張性を提供します。しかし、それらの原則がない場合、既存のコードを変更する際に予期しない影響が生じる可能性があります。

ドメイン知識の欠如

特定のアーキテクチャを使用せずに開発を進めると、ビジネス要件やドメインの複雑性を反映した適切なモデル化が行われない可能性があります。

３層アーキテクチャについて
マゼラン等でも暗黙的に使用されている3層アーキテクチャは一般的によく使用されてきました。


３層アーキテクチャの問題点
ビジネスロジックがファットになるのが一番の問題点！

例えば皆さんも過去にxxxService,xxxLogicという数百、数千行を超えるクラスをメンテナンスした経験はないでしょうか？(当社のシステムの話ではありません)

コードが追えない

属人化された知見の塊

仕様を追加するとすぐバグる

テストがしにくい

どのようにクラスを分割したらいいかわからない

よくあるのが、規約に100行までとか書いてあっても、分割方法の指針がないので、Logic1,Logic2。。。と意味のない分割になるパターンも・・・crying face 

なぜこうなるのか？
ビジネスロジックに含まれる責務が多すぎるため

ビジネスロジックをさらに分割することで解決する！

上記を解決するためにDDD(&クリーンアーキテクチャ)を導入する！

blue book クリーンアーキテクチャとは？
クリーンアーキテクチャは、ソフトウェアシステムの設計における戦略で、各レイヤーが独立性と責任を持つことでテストしやすく、保守性を高め、変更に強いシステムを作るソフトウェア設計の一つです。優れたアーキテクチャの共通点を集約して汎用化したモデルがクリーンアーキテクチャであり、2013年にC. Martin氏が提唱しました。簡素で拡張性があり、ソフトウェアがビジネスのニーズに対応し続け、長期間にわたってメンテナンスや変更に強いアプリケーションを作ることができます。クリーンアーキテクチャは、どんなソフトウェアにも適用可能な普遍的なアーキテクチャです。とりわけ当社で採用しているSpringフレームワークとはとても相性がいいです。(知らぬ間に既に取り入れているエッセンスもあるかもしれません)他の言語(GoやPythonやPHP…)でも使用されたりしますが、Springが個人的に一番やりやすいと思います。(Java or Kotlin)

また、クリーンアーキテクチャやDDD等のアーキテクチャは様々なテック企業で導入が進められています（Google,NETFLIX,CyberAgent…）

クリーンアーキテクチャの概念
依存性逆転の原則

上位モジュールが下位モジュールに直接依存するのではなく、抽象に依存することで、柔軟性と再利用性を高める。

レイヤーの分割

アプリケーションをドメイン、アプリケーション、インターフェース、インフラストラクチャの4つのレイヤーに分割することで、各レイヤーの責務を明確にし、依存関係を制御する。

単一責任の原則

クラスは1つの責務を持ち、変更の理由が1つに限定されるべきである。

DDDの原則

ドメインの知識やルールをモデルに表現し、ビジネス要件を解決するための一貫性のある設計を実現する。

クリーンアーキテクチャのレイヤー
下記の図はかなり有名なので皆さんもちらっと見かけたことがあるかもしれませんが、クリーンアーキテクチャの概要を示しています。図で定義されている各レイヤーについて解説します。


Enterprise Business Rules

アプリケーションの基盤となるビジネスルール、ロジック、要件を格納しています。この核には「エンティティ」と呼ばれるクラスとインターフェースの型が含まれ、アプリケーションが利用するビジネスルールをカプセル化します。ドメインは他のレイヤーに依存することはありません。

light bulb 簡単にいうと→ビジネス仕様を集結させたレイヤー

Application Business Rules

エンティティを使用して具体的なユースケース（ビジネス 仕様）を実行します。ここでは、アプリケーションの操作を制御し、エンティティと外部の要素（データベース、UI、外部サービスなど）の間の通信を管理します。ユースケースはエンティティを使い、特定のビジネス仕様を達成します。

light bulb 簡単に言うと→ユースケースを達成するためにエンティティを組み立てて実現するレイヤー

Interface Adapters

データをビジネスロジックが理解できる形式から外部（UI、DB、外部APIなど）の形式に変換します。データの永続化やユーザーインターフェースとの相互作用などが含まれます。たとえば、データベースから取得したデータをエンティティが使用できる形式に変換したり、逆にエンティティのデータをデータベースが理解できる形式に変換するなどの役割を果たします。

light bulb 簡単に言うと→コントローラーや他API等の外部との接続を実現するレイヤー

Frameworks & Drivers

最も外側のレイヤーで、具体的な技術を使用する部分です。フレームワーク（例えば、Webフレームワーク）、DB、UI、APIなどがここに含まれます。このレイヤーは、具体的な技術の詳細を他のレイヤーから隔離し、アプリケーションの他の部分がこれらの詳細に依存しないようにします。

light bulb 簡単に言うと→リポジトリ実装等のよりインフラに近い部分を担うレイヤー

warning ちなみにこの各レイヤー名と実際のパッケージ構成の名称は異なるので注意してください。

blue book DDD(ドメイン駆動設計)とは？
クリーンアーキテクチャで言う、Enterprise Business Rulesをどのように設計・構築していくか？を具体的に定めた思想である。ビジネスルールを中心とし、顧客と開発者が業務を戦略的に理解し、共通の言葉を使いながらシステムを発展させる手法となり　具体的にはチームで共通の言語「ユビキタス言語」を定め、ビジネスの概念をドメインモデルに反映し、ビジネスドメインのロジックを表現します。

DDDを採用すると何がいいか？
複雑性への対処

アプリケーションで最も複雑な側面はビジネスルールです。DDDはその対処法を提供します。ドメイン駆動設計では、ビジネスドメインを分析し、ドメインモデルを構築することで、複雑さを管理し、問題の本質に焦点を当てることができます。

柔軟性と保守性の向上

DDDは、ビジネスの変化に対応する柔軟性と、ソフトウェアの保守性を向上させる効果があります。ビジネスルールをドメインに明確に表現することで、変更が局所化され、コードの変更がドメインの一部に影響を与えるだけで済みます。これにより、ビジネスの要求変更や新たな機能の追加に迅速かつ効果的に対応できます。また、ビジネスルールがそのままコードに落とされるのでソースコードを見れば仕様が理解できます。

ドメインエキスパートとの連携

DDDでは、ドメインエキスパートとの密な連携が重要視されます。ドメインエキスパートの知識と洞察に基づいてドメインモデルを構築し、彼らとの協力を通じてビジネスの価値を最大化することができます。この連携により、ソフトウェア開発がより意義深くなり、ビジネスの成果に貢献することができます。

具体的にどのように実装する？
DDDでより重要な実装パターンを以下に記載し、順番に解説していきます。

エンティティ

値オブジェクト

リポジトリ

集約

ファクトリ

※ドメインサービスとか境界付けられたコンテキストとかCQRS等々は別ページで記載する

エンティティ(アンチパターン)
わかりやすいようにまずはアンチパターンの実装を見ていきます。



@Getter
@Setter
public class AntiTask {
    private ULID taskId;
    private String taskName;
    private LocalDate dueDate;
    private int postPoneCount;
    private TaskStatus taskStatus;
}
上記エンティティでは属性の定義のみでドメイン知識を持っていません。この状態を「ドメインモデル貧血症」と呼びます。

上記をユースケースで使用する場合の問題点について解説します。



public class CaosTaskUseCase {
    private final TaskRepository taskRepository;
    public CaosTaskUseCase(TaskRepository taskRepository) {
        this.taskRepository = taskRepository;
    }
    public void createTask(ULID id, String name, LocalDate dueDate) {
        var task = new AntiTask();
        task.setTaskId(id);
        task.setTaskName(name);
        task.setTaskStatus(TaskStatus.COMPLETED);// X 完了状態でタスクを生成してる
        task.setPostPoneCount(-1);// X  マイナス値を設定できてしまう
        // X  期日を設定し忘れる
        taskRepository.save(task);
    }
}
上記の実装はORマッパー等を使用した際によく見られる一般的なものです。問題点は以下の通りです。

不整合なデータが作成できる：Setterを無制限に公開しているため、どのクラスからも不整合なデータを作成することができてしまう。

仕様を記載する場所がばらけてしまう：タスクを生成したりタスクの状態したりするパターンは業務上たくさんあります。このパターンを調査したい場合、公開されているTaskのSetterを使用しているクラスを一つずつ調査する必要があります。すべての参照を確認するのは時間もかかり、コードを辿るコストが高くなり、複雑さを招くためバグを埋め込むリスクが高くなります。

エンティティ(ドメイン知識を持つ)
アプリケーション内で一意の識別子を持つオブジェクトであり、状態と振る舞いを持ちます。同一性・可変性・カプセル化の制約を満たす、一貫性を保つために重要な役割を果たします。サンプルとして、ドメイン知識を持ったTaskエンティティを作成してみます。

ルール/観点：同一性(idで区別する)、可変性(値を代入できる(Setterは公開しない)、カプセル化(ビジネスルールが外部に漏れないこと)



@Getter
//@Setter => 不整合データを作成させないためにSetterは有効にしない
public class Task {
    private final ULID taskId;
    private final TaskName taskName;
    private final DueDate dueDate;
    private final int POSTPONE_LIMIT = 1; // 2.
    private int postPoneCount;
    private TaskStatus taskStatus;
    // ファクトリ
    public static Task of(@NotNull TaskName taskName, @NotNull DueDate dueDate) {
        if (dueDate.isBefore(LocalDate.now())) {
            throw new IllegalArgumentException("完了日に未来日は設定できません");
        }
        return new Task(new ULID(), taskName, TaskStatus.PENDING // 1.
            , dueDate, 0);
    }
    // タスクを延期する
    public void postPone() { // 3.
        // 延期は3回までとする
        if (this.postPoneCount < POSTPONE_LIMIT) {
            throw new IllegalArgumentException("延期できるのは1回までです");
        }
        this.postPoneCount++;
    }
}
1.2.3.でドメイン知識を表現しています。publicなsetterは公開していないため、想定外の値が設定されることはありません。このクラスを見るだけでタスクのドメインの知識がわかるようになり、可読性と保守性が上がることが理解できると思います。このエンティティを使用してユースケースを実装してみます。



public class CreateTaskUseCase {
    private final TaskRepository taskRepository;
    public CreateTaskUseCase(TaskRepository taskRepository) {
        this.taskRepository = taskRepository;
    }
    public void execute(TaskName name, DueDate dueDate) {
        // 生成時のビジネスルールや制約がなくなっている！
        var task = Task.of(name, dueDate);
        taskRepository.save(task);
    }
}
public class PostponeTaskUseCase {
    private final TaskRepository taskRepository;
    public PostponeTaskUseCase(TaskRepository taskRepository) {
        this.taskRepository = taskRepository;
    }
    public void execute(ULID taskId) {
        // 生成時のビジネスルールや制約がなくなっている！
        var task = taskRepository.findBy(taskId);
        task.postPone();
        taskRepository.save(task);
    }
}
上記のユースケースでは、ドメイン知識を表現する実装を全く持たなくなりました。結果としてコードの記載量が減り、ビジネス上のユースケースのような抽象度が高い記述になりました。このように実装上どのように実現するかは隠蔽され何をしたいかだけをユースケースに記載することができるようになりました。これらのアプローチにより、ビジネスを継続的にソフトウェアに反映することが実現しやすくなることがわかると思います。

値オブジェクト
ユニークな識別子(IDとか)を持たずにその値自体で完全に定義されるオブジェクトです。例えばお金や単価などを値オブジェクトとして表現します。値オブジェクトは以下の性質を持ちます。

等価性：金額オブジェクトの値が100円だった場合、別の金額も100円だった場合は双方を同じとみなします。エンティティの場合はIDによって識別するため同じにはなりません。観点として二つをなら並べた際に値が同じ場合に等価とみなしたい場合は値オブジェクト、社員のように同姓同名でも別としてみなしたい場合はエンティティとします。

不変性：値オブジェクトは一度作成するとその後変更することはできません。値を更新する場合は新しい値オブジェクトを作成します。変更ができないため、データの不整合や予期せぬ副作用を引き起こす可能性が低くなります。

再利用性：値オブジェクトは単純で再利用しやすいため、コードの重複を避けることができます。

上記の性質を踏まえ、サンプルを提示します。



@EqualsAndHashCode(callSuper = false) //1.※
@Value //2.
public class Money {
    int amount;
    String currency;
    public static Money of(int amount, String currency) {
        if (amount < 0) // 3.
            throw new IllegalArgumentException("0未満を設定することはできません。");
        return new Money(amount, currency);
    }
    public Money add(Money money) { //3.
        return new Money(this.amount + money.amount, this.currency);
    }
}
Money値オブジェクトを作成しました。この値オブジェクトは金額と通貨を持ちます。1.では値を比較するためのメソッドを実装することで等価性を検証することができ、2.でfinalが付与されるため、不変性を保証します。3.では金額を生成・加算する際のビジネスルールをカプセル化し再利用性と保守性を向上させます。この値オブジェクトをエンティティで使用してみます。
※上記は等価性の説明をするため、@EqualsAndHashCodeをつけましたが、実際は@Valueだけで、equalメソッドが生成されるので不要です。



@Builder
@Getter
public class Wallet {
    private ULID id;
    private Money money;
    // お金を収納する
    public void putMoney(Money money) {
        // 通貨が違う場合は財布にしまえない
        if (!this.money.getCurrency().equals(money.getCurrency())) {
            throw new IllegalArgumentException(
                "既に別の通貨がしまわれています。: " + this.money.getCurrency() + " vs " + money.getCurrency());
        }
        this.money = new Money(this.money.getAmount() + money.getAmount(), money.getCurrency());
    }
}
Walletのエンティティを作成しました。WalletクラスでMoneyオブジェクトを使用することで、お金というドメインの操作を安全かつ明確に表現することができます。

例えばこれが値オブジェクトではなく、プリミティブ型をそのまま渡す設計の場合、引数の値が何表すのが不明確であり、異なる通貨を混在させて計算するようなバグが発生する可能性があります。また、Moneyオブジェクト内にあるルール（例えばマイナス値は許可しない等々）をMoneyを扱うエンティティの全てに実装する必要があるので可読性と再利用性が低下します。以上の理由から、値オブジェクトを使用することで様々な課題を解決し、保守性を向上することができます。

リポジトリ
データの永続化や操作を抽象化するインターフェースです。リポジトリはドメインモデルからデータアクセスの詳細を隠蔽し、データベースやデータストアとのやり取りを簡素化します。リポジトリはエンティティや集約の取得や保存、クエリの実行などを提供し、データの一貫性と保守性を向上させます。値オブジェクトで作成したWalletエンティティのリポジトリを考えてみます。



interface WalletRepository {
    Wallet findById(ULID id);
    void save(Wallet wallet);
}
public class WalletDataSource implements WalletRepository {
    // インメモリデータストアとする
    private final Map<ULID, Wallet> storage = new HashMap<>();
    @Override
    public Wallet findById(ULID id) {
        return storage.get(id);
    }
    @Override
    public void save(Wallet wallet) {
        storage.put(wallet.getId(), wallet);
    }
}
上記のWalletRepositoryでのメリットは以下の通りです。

永続化の詳細の隠蔽: クライアントコードはリポジトリを介してWalletエンティティを取得するため、永続化の詳細を理解する必要がありません。たとえば、データベースがどのように動作するか、SQLがどのように記述されているかなどを知る必要がありません。

交換可能性: インターフェースを通じてリポジトリを定義することで、後から永続化メカニズムを変更することが容易になります。たとえば、上記の例ではインメモリのストレージを使用していますが、将来的にはデータベースに移行することも容易です。(よって例えばO/Rマッパーの戻りのクラスをそのまま返すことは禁止です)

テストの容易さ: インメモリリポジトリなどのスタブを使用することで、エンティティの操作を容易にテストすることができます。

これらのメリットによりソフトウェアの保守性や拡張性が向上します。

集約化
集約は、関連するエンティティと値オブジェクトをまとめて一つの単位として扱うためのパターンです。集約はルートエンティティを持ち、ルートエンティティを通じて内部のオブジェクトを操作します。集約はビジネスルールやデータの整合性を保つために重要であり、トランザクションの範囲や変更の一貫性を制御します。以下にショッピングカートと商品のエンティティを例にサンプルを作成してみます。



@Builder
@Value
public class ShoppingItem {
    ULID id;
    String name;
    Money price;
}
@Builder
@Value
public class ShoppingCart {
    ULID ulid;
    @Builder.Default
    Map<ULID, ShoppingItem> items = new HashMap<>(); // 1.
    public void addItem(ShoppingItem shoppingItem) {
        if (items.containsKey(shoppingItem.getId())) {
            throw new IllegalArgumentException("既にカートに商品が追加されています。");
        }
        // 2.
        items.put(shoppingItem.getId(), shoppingItem);
    }
}
上記のエンティティでは、ShoppingCartをルートとし、Itemエンティティを保持しています。この集約単位でトランザクションの制御を行うため、商品がこのaddItem以外で追加することができないため、整合性が保たれます。またエンティティのメリットでもあげましたが、集約を通じてビジネスルールを適用するため、仕様が変更・追加された時も修正する箇所が明確になり保守性が向上します。

ファクトリ
複雑なエンティティや集約の生成を担当します。ファクトリは適切なパラメータやビジネスルールに基づいてオブジェクトを生成し、生成の詳細を隠蔽します。オブジェクトの生成ロジックを分離することで、コードの再利用性やテスト容易性を高めます。ファクトリを使用しない場合、一般的にはコンストラクタに直接値を渡して生成しますが、複雑な場合に可読性が下がります。これを解決するためのサンプルコードを以下に記載します。



@Builder
public class User {
    ULID userId;
    String name;
    String password;
    public static class UserBuilder {
        ULID userId;
        String name;
        String password;
        public static String hashPassword(String password) {
            // ...ハッシュ化する
            return password;
        }
        public User build() {
            // 必須チェックとかがあれば記載する...
            // パスワードをハッシュ化する
            var hashPassword = hashPassword(password);
            return new User(new ULID(), name, hashPassword);
        }
    }
}
上記のサンプルでは、ファクトリとしてUserBuilderを使用し、build時に必要なパスワードのハッシュ化や検証ロジックをファクトリ内に隠蔽します。これにより、エンティティの生成が複雑になった場合でもエンティティ自体のコードはシンプルでわかりやすく保つことができます。

開発の進め方
DDDではプロダクトと連携を密にすることで効果を最大限に発揮することができます。ビジネスルールを定義するドメイン(エンティティ)の認識を共有するため、最初の段階で以下の資料をなるべく作成した方がいいです。最低でもユビキタス言語は定めないと、プロダクトとの意思疎通に齟齬が発生する可能性が高いです。

ユビキタス言語：開発者とビジネスの専門家が共通の言葉を使い、コミュニケーションを円滑にするための共通の言語。

ユースケース図：ソフトウェアの機能や利用者との関係を表現する図。

ドメインモデル図：ビジネスドメインの概念や要素、それらの関係を図で表現する。

これらの資料をもとにエンティティから作成していくと良いでしょう。具体的な実装順としてのおすすめは以下の通りです。

ドメインモデルを作成する

ユースケースを作成する

adapter(apiやDBアクセス部分)を作成する

この順でなくても開発者ごとに役割を分けるのも一つの案だと思います。ビジネスルールを深く理解した方がドメインモデルを作成し、他の開発者はinterfaceから作成する…等々(ただこの場合ドメインモデル作成に負荷が偏る)

上記のモデリングの仕方も別のページで解説していきたいと思います。
