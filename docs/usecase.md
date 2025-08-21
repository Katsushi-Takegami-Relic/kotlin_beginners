1. アプリケーションそのものの考え方
アプリケーションを分ける際は、あるアプリケーションと依存が発生する場合、そのアプリケーションが落ちてしまっても稼働できる、を前提として設計します。具体的には

データベースインスタンスはアプリケーションで内包する

Web API 経由で依存が発生しない。キューイングで実現する

失敗時の考慮は必須

依存関係は一方向厳守

がポイントです。これらができないと判断した場合はまずはモノリシックサービスで実装しましょう。

1.1 インスタンスはアプリケーションで内包する
MySQL でいうところのデータベースは一般的にはスキーマで、稼働しているマシンが同じだが、領域を論理的に分離しているものになります。  

徹底解説マイクロサービス 〜マイクロサービスのメリット、デメリット、なぜマイクロサービスを選択するのか〜 /why do you choose microservices architecture 

スクリーンショット 2024-05-16 10.35.05.png
1.2 Web API 経由で依存が発生しない。キューイングで実現する
マイクロサービスのメリットは別のサービスとの依存関係をなくすことを目的としてます。

そのため、たとえば、健康相談アプリケーションがユーザーの歩数ポイントから取得したい、というような要件が発生した場合、Web API 経由でのアクセスではなく、イベントパターン (イベントソーシング) でのデータ同期を検討します。Web API 経由でのリアルタイムでのアクセスの場合、健康相談が稼働していても、ポイントが落ちてしまったら健康相談が共倒れするからです。

Web API パターンだと上流と下流の依存度が高くなる。ポイントの APP/DB が 単一障害点になる。

スクリーンショット 2024-05-28 13.58.27.png
 

ドメインイベントを使って非同期で別アプリケーションの DB に同期していく。自律性は高まるものの複雑さはあがる。マイクロサービスでやるには機能追加・運用における自律性を高めることが目的なので、マイクロサービスである場合はこちらをまず検討する。

 

スクリーンショット 2024-05-28 15.39.54.png
 

1.3 別の Web での書き込みは非同期で行い失敗時も考慮する
別の Web アプリケーションへの書き込みが行われた場合、トランザクションが分かれます。そのため、上記の Web API 経由での書き込みだと、上流でエラーが発生した場合でも、下流では正常終了して矛盾したデータが作成される可能性があります。書き込みが行われる場合は、Web API 経由での変更は行わせない様にして、イベントパターンで解決し、問題があった場合は巻き戻しができるようにします。(Saga パターン)

スクリーンショット 2024-05-16 11.12.48.png
 

以上が考慮できない場合、共通モジュールに永続化ようのリポジトリをコンポーネント化して、後述のドメインイベントでワントランザクションで処理します。

1.4 サービス間の依存関係は一方向
マイクロサービスをするメリットは、あるサービスが落ちていても問題なく、サービスが依存していないことになります。そのため、メルカリShopsはマイクロサービスとどう向き合っているか | メルカリエンジニアリング にあるように、サービス間が双方向依存にあるのは間違った設計です。

デプロイ順を気にしないといけない

あるサービスが落ちたら動かない

といった弊害がでます。また、マイクロサービスは独立して稼働するので、アプリケーションごとに DB のインスタンスもそれぞれ独立して存在する必要があります。

こういった発想ができない場合、まだモノリシックサービスにした方がマシです。すぐさまアプリケーションをなにかに統合しましょう。

2. Adapter
Spring MVC でいうところの、Controller です。

2.1. REST で実装する
Magellan はまったく REST で実装されていません。REST で実装することで、Controller をリソースごとに集約して凝集度を上げられます。今後は
Open API 作成ガイドライン を元に REST で設計することを徹底します。なお、ネイティブ To ネイティブはパフォーマンスが要求される場合、gRPC の導入を検討します。

翻訳: WebAPI 設計のベストプラクティス - Qiita 

❌

HTTP Method で動詞が確定しているのに、パスに、get や register という動詞を入れて REST のルール違反になっています。このような実装はせず、↓に書いた様に、リソースを設計して、リソースごとに Controller を作成します。



@RestController
class UserController {
    @GetMapping("/getUser")
    fun getUser() {}
    @PostMapping("/registerUser")
    fun registerUser() {}
}
2.2 パスに定数は使わない
Controller レイヤーのパスを切るために定数にしていますが、原則再利用しないので定数化する意味がありません。むしろ、grep したときに、

定数クラスにジャンプ

定数メンバーをコピーしてジャンプ

とステップが多くなり効率が悪くなります。

❌



object CommonConst {
  const val USER = "/user"
}
@RestController
class UserController {
    @GetMapping(CommonConst.USER)
    fun get() {}
    @PostMapping(CommonConst.USER)
    fun register() {}
}
⭕️



@RestController
@RequestMapping("/users")
class UserController {
    @GetMapping
    fun get() {}
    @PostMapping
    fun register() {}
}
3. Application Service
実現したい機能を進行させる部分です。この部分に業務的なロジックはかいてはいけません。あくまで、部品を利用して機能を実行するだけになり、業務的なロジックは部品に閉じ込めてこのレイヤーに流出させない様にします。

3.1 インターフェースは利用しない
アプリケーションサービスの実装を隠しても嬉しいことはないです。むしろ実装に到達するまでジャンプする回数が増えて面倒です。無意味なインターフェースを用意するのはやめましょう。

❌



interface MyService {
    fun doService()
}
class MyServiceImpl : MyService {
    override doSerivice() {}
}
⭕️



class MyService {
    fun doSerivice() {}
}
3.2 関心ごとは少なくする
関心ごとを if で分岐させているアプリケーションサービスが多数見受けられますが、if で分岐させようなメソッドの切り方は「制御結合」になってモジュール結合度があがり、凝集度が低くなっておりメソッドにする意味がなくなります。if が下記のようにはいるようならば共通的に切り出したい部分を別途モジュールに分離させます。

↓ TEKUTEKU とか PLUGIN とか、ONLINE_CLINIC とか個別の関心ごとが入り込んでいて単一的機能に切り出されていなく凝集度はとても低い一方、分岐が多数入って利用元が利用先の事情を知っている結合度が高くなっています。こうなると、もしも、attrs.add(AttributeType.builder().name(CLINIC_ADMIN_ROLE_HIERARCHY).value(form.getRoleHierarchy()).build()) の実装を削除するといった仕様変更が入った場合、PLUGIN, オンライン診療、てくてく、といった if の分岐条件のすべてのケースで signUp のリグレッションテストを QA に依頼しないといけません。影響範囲がとても大きくなるのでこういった if の分岐は絶対にやめましょう。



        if (TEKUTEKU_ADMIN_USER_POOL_NAME.equals(form.getUserPoolName())
            || TEKUTEKU_HT_ADMIN_USER_POOL_NAME.equals(form.getUserPoolName())
            || PLUGIN_CLIENT_USER_POOL_NAME.equals(form.getUserPoolName())
            || ONLINE_CLINIC_ADMIN_USER_POOL_NAME.equals(form.getUserPoolName())) {
            StringBuilder builder = new StringBuilder();
            Random random = new Random();
            for (int i = 0; i < 14; i++) {
                char c = (char)(random.nextInt(26) + 'a');
                builder.append(c);
            }
            builder.append("X3");
            res.setTemporaryPassword(builder.toString());
            if (ONLINE_CLINIC_ADMIN_USER_POOL_NAME.equals(form.getUserPoolName())) {
            	// CLINIC ADMIN専用 オンライン診療システム
                // 役割 医師（doctor）、事務員（staff）、テスト（tester）
            	// https://htkk.atlassian.net/browse/MAAC-14
            	if (!StringUtils.hasLength(form.getRoleHierarchy())) {
					throw new BadRequestBusinessException(ErrorMessageType.VALIDATE_FAILED, "");
				}
            	attrs.add(AttributeType.builder().name(CLINIC_ADMIN_ROLE_HIERARCHY).value(form.getRoleHierarchy()).build());
            }
            build = AdminCreateUserRequest.builder()
            		.userAttributes(attrs)
            		.username(form.getUserName())
	                .messageAction(MessageActionType.SUPPRESS)
	                .temporaryPassword(res.getTemporaryPassword())
	                .userPoolId(
	                    awsCredentialsInfo.getCredentialsMap().get(form.getUserPoolName()).get(COGNITO_USER_POOL_ID))
	                .build();
        } else {
        	AttributeType attributeType = AttributeType.builder().name("email").value(form.getEmail()).build();
        	attrs.add(attributeType);
            build = AdminCreateUserRequest.builder()
            		.userAttributes(attrs)
3.3 変数の冒頭の排除と無駄な変数宣言をなくす
一時変数を冒頭で一通り宣言して、あとで一時変数を使うという COBOL のような実装がありますが、どこでその一時変数が使われているかわからなくなり、可読性が著しく低下します。また、一時変数に入れると、参照が一つ追加されます。参照が増えると参照元を間違える可能性があがり、バグの可能性があがります。そもそも一時変数を使わないことを考えます。

❌
一番最初に永続化するオブジェクトを取得してきたあと、一時変数にいれた値はそのまま最後まで使われず放置される。



val purchase = purchaseRepoitory(userId)
if (purchase == null) {
    return
}
// 典型的なドメイン貧血症。ドメインオブジェクトが知っているべき知識がアプリケーションサービスに流出している
val fee = purchase?.unitPrice * purchase?.purchaseCount
...
長いロジック
...
...
...
val billing = Billing(userId = purchase.userId, total = fee)
billingRepository.add(billing)
⭕️
利用するタイミングでオブジェクトを取得し、さらに一時変数という戦略をとらずそもそもカプセル化してオブジェクトに計算させる



...
長いロジック
...
...
...
purchaseRepoitory(userId)?.let {
    billingRepository.add(billing = Billing(userId = purchase.userId, total = purchase.total))
}
class Purchase(val userId: UserId, val fee: Fee, val unitCount: UnitCount) {
     val total = fee * unitCount
}
// 増田さんは、お金といっても 1億とか使うはずがないようなものは値オブジェクトにして振る舞いを持たせて上限を規定すべし、という派閥です。
// 自分は仕様が明確にそうであると PO と相談して決まったらそうするべきだと思いますが、 DB の桁にあふれなければ、明確に仕様を決めることができない、というような場合は、
// エンジニアが勝手にこんなくらいが上限だろうと決めて値オブジェクト制限を持たせてはいけない、と考えます。
// この考え方はすべてのオブジェクトで値オブジェクトとしてふるまいをどうするか、と決める際に適用するべきで、エンジニア手動で実装してはいけません。
typealias Fee = Int
typealias UnitCount = Int
3.4 集約の永続化は一個だけ
 トランザクションで永続化する集約 (だいたいテーブルみたいな意味) は 1つだけ、を意識します。それ以上の集約を永続化したい場合は、集約を巨大にしてはいけません。理想は、非同期処理にして、結果生合成を使ってデータが正しくなる様にします。ただしそういうことは難しいので、なんらかの集約を永続化させたら、ドメインイベント (~ が起きたとき ~ するの考え方をモデリングしたもの) を同期 (1 トランザクション内) で使って永続化します。理想は上述の Saga パターンのようなものが必要になります。しかし、それが不可能である場合は、割り切って、1 トランザクションに複数の集約を永続化させますが、コンテキストが変わることが想定されるのでリポジトリ経由での永続化は一つだけ、という形にしときます。



class UserService(
    val userRepository: UserRepository,
    val userCreatedEventService: UserCreatedEventService
) {
    fun create(userId: UserId) {
        // 集約の永続化。見た目上 1 つだけしか永続化していない
        val user = userRepository.add(User(userId))
        // ユーザーの集約が生成されたので、それをトリガーになにかする。理想は上述の Saga パターンの様な形式で非同期で別エンティティを作っていく。
    　　　　　　　　val event = UserCreated(user)
        // その他の集約について、理想は非同期で pub/sub で永続化する。それが厳しい場合は、ワントランザクションで割り切って見た目上、集約を 1 つだけにする。
        // ポイントは「ユーザーが作成されたとき」というビジネス上の関心ごとをソースコードに切り出して、ユーザーが作成されたらなにが発生するのか、をソースコードで表現すること
        userCreatedEventService.publish(event)
    }
}
3.5 クエリとコマンドを分ける
一般的にコマンド (書き込み) は一行ずつ処理することが大半です。また、変更において特別なビジネスロジックが入ってきます。一方で、クエリ (検索) は単純にデータを取得するだけです。これを考慮すると、クエリとコマンドを同じモデルでやってもつらくなる場合が非常に多いです。アプリケーションサービスのパッケージは、

usecase
 |- query
       |- UserQueryService.kt
 | - command
       |- UserUpdateServce.kt

といった具合に別物に分けてしまいます。クエリの場合、Repository のパターンを使うと辛くなるので、単なる DTO を返すだけのクエリを直接実装してしまいます。

3.6 複雑なクエリはやめる
複雑になるようなクエリは書いてはいけません。クエリのパッケージのクラスは SQL を書きますが、シンプルである必要があります。

❌

単価 * 個数という「計算」というビジネス要件をクエリに埋め込むと碌なことにならずみずらくなる



select id, name, unit_price * number as billing_price from billing where month = '2024-01-01'
あるいは リポジトリから取得してユースケースで計算させるパターンもよく見ますが、カプセル化ができておらず、トランザクションスクリプトになってドメイン貧血症になります。



val billing = billingRepository(userId)
val fee = billing.fee * billing.unitPrice
この手のことをやる場合、コマンドにて、計算を実行して、さらにドメインオブジェクトに計算の責務を持たせて業務知識を、アプリケーションサービスではなくエンティティに持たせて、その上で永続化をします。そうすると、クエリオブジェクトにシンプルなクエリで値を取得させるような設計を目指します。

⭕️



 class Billing(val id: String, val name: String, unit_price: Int, number: Int, billingDate: LocalDate) {
     val billingPrice = unit_price * number
 }
 val billing = Billing(id = "1", name = "john", unit_price = 130, number = 3, billingDate = LocalDate.of(2021,1,1))
 billingRepository.add(billing)
計算というロジックをコマンドに取り入れて、クエリします。



select * from billing where billing_date = '2021-01-01'
程度の内容にします。

この発想は CQRS のアイデアから来ています。元となるデータがなにであったかを「ジャーナル」として残した方が追跡可能になるので、場合によっては、DynamoDB にイベントをいれて非同期で、リード用のデータを作る様なしかけも用意します。

CQRS の紹介

AWSでCQRS Event Sourcing するにはどうすればいいのか 

4. バッチの場合
極力バッチにならないように設計するべきですが、やむを得ず、バッチにせざるを得ない場合、アプリケーションサービスから Query 用のオブジェクトを使う、Repository を使う、といった設計にします。Repository は後述の様にシンプルにするべきなので、極力永続化のときに、バッチに沿ったデータ生成を検討します。どうしてもl、バッチ専用の複雑なクエリが必要になったらそのユースケースにそった Query をクラスとして部品化します。

5. 集約
リポジトリから取得/永続化される単位です。1 テーブルにマッピングされることもあるし、複数テーブルにマッピングされることもあります。いずれにしても、1 個以上のエンティティを含んだ論理的な単位です。1 個以上ではあるが、巨大な集約にすると、

インスタンス化しずらい

永続化がしずらい

の問題が出ます。そのため、ID によって集約を管理する方法をまず検討します。

❌



// ユーザーの集約は契約エンティティをもっている
class User(
    val userId: UserSub,
    val agreements: List<Agreement>,
)
// この場合インスタンス化しようとすると、常に完全な状態で Agreement (契約) を生成しないといけなく、テストなどで面倒だし密結合になる
User(
    userId = UserSub("r3fdsfds-fdsfds"),
    agreements = listOf(
         Agreement(
             id = ContractId("1"),
             userId = UserSub("dsrfewrew-fdsfds"),
             ...
          )
    )
)
⭕️



// ユーザーの集約は契約エンティティの識別子をもっている、リポジトリなどで複数アクセスがでるがインスタンスが軽量になり疎結合になる
class User(
    val userId: UserSub,
    val agreements: List<AgreementId>,
)
参考
集約・巨大な集約の問題点についてはここに書かれているので熟読してください

実践DDD本 第10章「集約」～トランザクション整合性を保つ境界～ 

6 エンティティ
エンティティは id で一意に識別できるインスタンスです。リポジトリから取得された集約がエンティティであったり、あるいは集約がエンティティを含んでいます。事実上 RDB のテーブルから取得されますが、テーブルとは別物として考えます。理由としてはテーブル設計に問題がある場合、問題があるままでプログラミングでモデリングすると扱いの都合テーブルそのままのデータを取得する場合がありますが、絶対にプリミティブのみのプロパティにはなりません。

❌

テーブルのスキーマを露出されてしまっている。プリミティブで表現してしまっている



class User(
    val userPrimaryKey: String,
    val sub: String,
    val birthday: String,
    val phoneNumber: String,
)
⭕️

userPrimaryKey というデータベースの都合はビジネス上関係ないので露出させない。値オブジェクトを利用する。



class User(
    val sub: Sub,
    val birthday: LocalDate,
    val phoneNumber: PhoneNumber,
)
参考資料

詳細を語ると長くなるので下記を読んでください。

実践DDD本 第5章「エンティティ」 ～一意な識別子で同一性を識別～ 

DDD基礎解説：エンティティ、値オブジェクトってなんなんだ - little hands' lab 

7. リポジトリ
リポジトリと Dao は明確に違います。リポジトリはドメインモデル (集約) の CRUD をしますが、ユースケースを考慮しません。一方、Dao はデータベースそのままのモデルをユースケースに沿って設計します。リポジトリは、データベースの存在を隠蔽しますが、Dao はむしろ表に出します。Dao である場合は、複雑なクエリを書きますが、リポジトリパターンの実装では、条件に入ってくるのはエンティティの id にマップされたものだけになります。

7.1 リポジトリはインターフェースを用意する
上述の無駄なインターフェースを用意しない、という話がありましたが、リポジトリはインターフェースを用意します。これは、リポジトリには、SQL という技術基盤の実装が入り込むため、domain 層 (ビジネス層) から切り離したいためです (逆にいうと、Application Service は技術基盤への依存がないので切り離したいものがない) 。

❌



package jp.co.htkk.coreplatform.domain.model // domain 
// domain レイヤーに infrastructure のレイヤー (JOOQ や DB の都合、いわゆる技術基盤)がはいるのは NG。
import jp.co.htkk.coreplatform.infrastructure.jooq.tables.User.Companion.USER
import org.jooq.DSLContext
@Repository
classd UserRepository(
     private dsl: DSLContext,
) {
    fun get(userId: UserId): User? {
         ....
    }
    fun put(user: User): User {
         ....
    }
    fun update(user: User): User {
        ....
    }
    fun delete(userId: UserId) {
         ....
    }
}
⭕️

domain
アプリケーションサービス (application) は、このインターフェースしかしらない。実装に興味はない。



package jp.co.htkk.coreplatform.domain.model // domain
interface UserRepository {
    fun get(userId: UserId): User? // 0 件取得がありうる
    fun put(user: User): User // 登録
    fun update(user: User): User  // 更新 (JPA の save のような upsert は責務が重くなるのでやめる)  
    // delete についてはインスタンスを取得する必要がないようであれば userId を渡してしまって良いと思われます。
    fun delete(userId: UserId)// 削除
}
infrastructure
依存関係逆転の原則を使って、infrastructure レイヤーから domain の依存にする



package jp.co.htkk.coreplatform.infrastructure // infrastructure
import jp.co.htkk.coreplatform.domain.model.UserRepository
@Repository
classd JooqUserRepository(
     private dsl: DSLContext,
) : UserRepsitory {
    override fun get(userId: UserId): User? {
         ....
    }
    override fun put(user: User): User {
         ....
    }
    override fun update(user: User): User {
        ....
    }
    override fun delete(userId: UserId) {
         ....
    }
8  DB アクセスレイヤー (Repository の実装)
DB アクセス部分については、クリーアーキテクチャでは一番外側にある、DB のレイヤーになります。この部分は、application はこのレイヤーのことは知りません。このレイヤーになんらかの依存関係を持たせたい場合、依存関係逆転の原則を使って、ドメインレイヤーにインターフェースを配置して、アプリケーションはインターフェースしか知らないようにします。

8.1 シンプルなクエリ
リポジトリは、CRUD をしますが、特に、クエリについては非常にシンプルなものにします。今、マゼランにいたるところにある複雑なクエリは持ってはいけません。あのようなメソッドを作らない代わりに、コマンドクラスでクエリしやすい様に永続化します。

❌ 

ユースケースを意識しすぎ。また、findTop という DB の都合がドメイン上に漏れ出ている。もはや Dao と同じなので、Repository と名前つけるのがおかしい。



interface BillingRepository {
    @Query(value =
            " SELECT" +
                    "     id" +
                    "     , user_id" +
                    " FROM (" +
                    "   SELECT * FROM t_individual_billing_info " +
                    "   WHERE user_id = :userId" +
                    "   AND delete_flg = 0" +
                    "   ORDER BY gmt_modified DESC " +
                    "   LIMIT 1" +
                    " ) individual_billing_info" +
                    " WHERE individual_billing_info.user_status IN (:userStatus) "
            , nativeQuery = true)
    fun findTopByUserIdOrderByGmtCreatedDesc(userId: UserId): Billing?
}
⭕️

どのユースケースから使われても良いシンプルな設計。原則は、id (エンティティを特定する一意の識別子) 以外で検索しない



interface BillingRepository {
    fun findBy(id: BillingId): Billing
}
8.2 永続化もシンプルに
insert/update/delete の永続化を実施する際も複雑な条件を持たせてはいけません。id だけを条件にする設計を最優先させます。理由としては DB のレイヤーにビジネスロジック (条件) が入り込んでしまうことを防ぐためです。

❌

誕生日やステータスを渡してクエリを駆使するなどして条件を使って insert したり update したりしようとしている。複雑すぎで repository の責務を超えていてる。



class UserRepositoryImpl 
(private val dsl: DSLContext)
: UserRepository {
     private val dao: UserDao(dsl.configuration())
     // ステータスを渡してエンティティを複数とる、というのはリポジトリの責務ではありません。
     // そもそもこんなユースケースが発生しないような設計を検討してください。(例：処理対象候補を格納するテーブルを作る。処理対象ではなくなったイベントが発生したらオンラインでテーブルから削除していく、など。)
     // もはやどうにもならない、ということであった時は、やむなくクエリサービスを別途作ることを検討します。
　　　override fun get(staus: UserStatus): List<User> {
       return dao.fetchOneByUserId(userId.value).map {
             User(id = ...)
         }
     }     
     // 誕生日や電話番号でクエリはしない。なぜなら識別子はユーザー ID であるため
     override fun get(phoneNumber: phoneNumber) = dao.fetchOneByUserId(phoneNumber.value).let {
         User(id = ...)
     }
     // 誕生日や電話番号でクエリはしない
     override fun get(birthday: BirthDay) = dao.fetchOneByUserId(birthday.value).let {
         User(id = ...)
     }
　   // 別テーブルにアクセスして複雑すぎ
　　　override fun put(birthday: BirthDay) {
            dsl.insertInto(this).columns(
                USER.NAME,
                USER.BIRTHDAY,
                USER.NICKNAME,
                USER.PHONE_NUMBER
            ).select(
                USER.NAME,
                USER.BIRTHDAY,
                USER.NICKNAME,
                USER.PHONE_NUMBER
            ).from(USER)
                .where (USER.BIRTHDAY.le(user.birthday.value)
                    .and(USER.DELETED_AT.isNull))
     }
     // join をかけている。責務が大きくなっている。また、ユーザーを永続化させるのに、userId を渡している。カラムもユーザーエンティティの永続化ターゲットを含めていない
     override fun updateContract(userId: UserId) {
            dsl.update(USER)
                .set(USER.SUB_AGREEMENT_ID, SUB_AGREEMENT.ID)
                .where(USER_ID.eq(userId.value))
                .join(
                   SUB_AGREEMENT
                ).on(
                    USER.SUB.eq(SUB_AGREEMENT.USER_ID)
                )
                .execute()
         return user
     }
     // delete も同様に、join や select を駆使したことをしない。
     // またエンティティとしてモデリングされていない、SOME_TABLE までついでに削除している。たまたま、消さないといけないものだが、UserRepository の責務としては多すぎる。
     // domain イベントを使うなどして非同期で別途削除できるかを検討する。
     override fun delete(userId: UserId) = dao.fetchOneByUserId(userId.value).let {
           val results = dsl.selectFrom(SUB_AGREEMENT).where(SUB_AGREEMENT.USER_ID.eq(userId.value)).fetch()
           result.forEach {
                dsl.deleteFrom(SOME_TABLE).where(SOME_TABLE.eq(it.id)).execute()
           }
           dsl.deleteFrom(USER).where(USER.eq(userId.value)).execute()
     }
}
⭕️

非常にシンプルな実装。理想はテーブルの ID だけをあてるだけで CRUD が実現できるようにする。



class UserRepositoryImpl 
(private val dsl: DSLContext)
: UserRepository {
     private val dao: UserDao(dsl.configuration())
     override fun get(userId: UserId) = dao.fetchOneByUserId(userId.value).let {
         User(id = ...)
     }
　　　override fun put(user: User) {
         dsl.insertInto(USER).set(
             mapOf(
               USER.NAME to user.name,
               USER.BIRTHDAY to user.birthday.value,
               USER.NICKNAME to user.nickname,
               USER.PHONE_NUMBER to user.phoneNumber.value
          ).execute()
     }
     // リポジトリパターンでは全部のカラムを指定して置き換えを実現
     override fun update(user: User) {
          dsl.update(USER)
            .set(USER.NAME, user.name)
            .set(USER.BIRTHDAY, user.birthday.value)
            .set(USER.NICKNAME, user.nickname)
            .set(USER.PHONE_NUMBER, user.phoneNumber.value)
            .where(USER.ID = USER.id.value)
            .execute()
         return user
     }
     override fun delete(userId: UserId) {
         dsl.deleteFrom(USER).where(USER.ID.eq(userId.value)).execute()
     }
}
 

現状、MyBatis, Spring Data JPA, JOOQ とバラバラですが、JOOQ で一本化します。JOOQ は、DDL から DB のオブジェクトのソースコードを自動生成でき、DB のスキーマ(flyway の DDL) と ソースコードが一致する可能性が最も高く、実行時例外が起きる可能性が最も低いためです。

9. JOOQ を使いたい理由
JOOQ を使うメリットを列挙します。

9.1 flyway の DDL 定義から DB アクセスのオブジェクトを生成できる
JOOQ を使うと flyway の DDL から、JOOQ が利用する

テーブルオブジェクト

Dao

Pojo

Record

外部キー制約

インデックス

を生成できます。スキーマの定義が flyway 経由で変えられる場合、変更がソースコードに即座に反映されるので、カラムがドロップした、などの時に影響箇所をコンパイラで発見できます。

9.2 型安全で SQL をかける
JOOQ が生成したクラスを使うと、型安全に SQL を書くことができます。また、IntelliJ などの IDE の補助で候補を出しながら実装できます

9.3 DB スキーマを構築できる
単体テストのためにスキーマ定義をインメモリデータベース上に展開するとき、JOOQ のリソースを使うと簡単にデータベースの構築ができます。

9.4 単体テストの精度をあげる方法が提供されている
DBの変更を伴うユースケースにおいて単体テストを実装する際、該当のカラムが変更されたか、の観点での単体テストは必須です。JOOQ は Dao を規定で用意しているので、Dao オブジェクト経由で取得した際に、カラムの値が想定通りに変更されているか、をアサートを容易にできます。



fun testPhoneNumberChnage() {
    val newPhoneNumber = DomainFixtures.phoneNumber()
    val response = mockMvc.changePhoneNumber(newPhoneNumber.value)
    UserDao(dsl.configuration()).fetchOneByUser("userId").let {
        assertThat("電話番号が変更されていること", it.phoneNumber, `is`(newPhoneNumber.value))
    }
}
10. MyBatis を採用したくない理由
MyBatis については Spring のサポートの観点、JOOQ で補償された部分がないための壊れやすさの観点から採用しない方が良いと判断します。

10.1 サポートの観点
通常、Spring Boot の依存関係は、Spring が問題発生しないよう、Dependency Management を管理してくれています。



<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-dependencies</artifactId>
  <version>3.1.6</version>
</parent>
上記の定義をみると、



<properties>
  <activemq.version>5.18.3</activemq.version>
  <angus-mail.version>1.1.0</angus-mail.version>
  <artemis.version>2.28.0</artemis.version>
バージョンが固定されます。そのため、利用元では、



        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
ところが、Spring Initializer で MyBatis を依存に加えた場合、Spring で依存関係のバージョンを書いてくれないので、MyBatis の場合は、バージョンを自分で指定する必要があります。



        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter</artifactId>
            <version>3.0.2</version> <!-- 全然別系統のバージョン -->
        </dependency>
Spring Boot のバージョンアップごとに都度このバージョンがどうなったかを確認する必要が生じて、それを忘れてしまう可能性があります。

10.2 壊れやすい
現状の使い方だと、MyBatis はテーブル名、列名を書くときに特別のクラスを利用せず、生のクエリを文字列で表現しています。



    @Update(
        "UPDATE `user` SET sub = #{sub}, phone_number = #{phoneNumber},  " +
            "gender_name = #{genderName}, birthday = #{birthday}, nick_name = #{nickName},user_type = #{userType}, created_at = #{createdAt}, updated_at = #{updatedAt}, deleted_at = #{deletedAt} " +
            "WHERE id = #{id}",
    )
    fun update(user: UserDto)
万が一、テーブル、列のドロップ、あるいは列名の変更が発生した場合、影響箇所として発見するためには Grep しないといけません。

10.3 OGNL がわかりずらい
MyBatis で Bulk Insert をするなどした際、手続きが必要になる場合があります。この場合、OGNLを利用します。



    @Insert("<script>"
          + "<if test='form.sleepTime != null and form.sleepTime.size() != 0'>"
          + "<foreach collection ='form.sleepTime' item='item' index='index' separator=';' close= ';'> "
          + "INSERT INTO sleep_time_t (transaction_id, user_id, value, creation_date) "
          + "VALUES (#{transactionId}, #{userId}, #{item.value}, #{item.dateTime}) "
          + "</foreach>"
          + "</if>"
一応なんでもできますが、デバッグができない上、可読性が低いです。

11. JPA を採用しない理由
JPA については一番 Spring Boot のサポートが厚いので採用候補としては良いと思います。

ただし、いくつか欠点があると考えています。

11.1. Entity に DB の情報を埋む必要がある
domain オブジェクトとして扱いたいエンティティに DB 情報を埋め込む場合があります。これを回避するためには JPA とは異なるオブジェクトを定義しないといけないですが、冗長です。



@Entity // Spring Data JPA がわかるよう DB のオブジェクトであることを示す
class User(
    @field: Embededdable // 値オブジェクトであることを示すため Embededdable が必要
    val userId: UserId,
    @field: OneToMany // DB で 1 対 多である関係性を示す
    @field:JoinColumn(name = "team_id") // DB でFKを管理しないといけない
    val teams: List<Team>,
)
11.2 JpaRepository というインフラストラクチャに依存しないといけない
JpaRepository は Spring Data JPA というインフラストラクチャの持ち物ですが、リポジトリはこの仕組みに依存します。リポジトリに実装の都合が入り込みます。



interface UserRepository: JpaRepository<UserId, User> {
    fun findById(userId: UserId)
}
