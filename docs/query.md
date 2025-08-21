ドキュメントの目的
コンテキストが必要な場合は、スキーマの導入すること。スキーマを超えたデータアクセスはなんらかのモジュールを介してアクセスすること。少なくとも、クエリモデルは必ず API 設計してデータにアクセスすることを、共通認識としたい

スキーマを分ける意味
スキーマを分けるモチベーションは、「コンテキストを分ける」になります。

コンテキストを分ける意味は、ある状況下において意味が変わってくる概念を区別するためになります。

例えば契約のコンテキストでは「法人認証コード」という概念があります。法人認証コードは Helpo を契約している団体に対してユニークに割り当てられる 3 桁の文字列です、例えば、A 社について、64T というように、数字 + 3 桁の値になっています。

スクリーンショット 2025-02-19 15.20.23.png
法人認証コードは「健診」のコンテキストでも借用しています。(いわゆる共有カーネル) 単に、団体でる場合においては、問題ないのですが、健診データについては所属しているユーザーの法人は重要ではなく「トクホ」であるということがフォーカスされます。「トクホ」を利用しているユーザーについて、なんらかの団体に属しているので、その団体の法人認証コードをセットすることはできますが、健診のコンテキストのモチベーションは、「トクホのユーザーを区別する」ということになります。契約コンテキストの法人認証コードの概念を当てはめられません。健診文脈ではトクホユーザーの「法人認証コード」(という名前が正確ではないかもしれない) については、利用しているグループを識別します。

スクリーンショット 2025-02-19 15.20.37.png
同じコンテキストにまとめてしまうと意味がごちゃごちゃになってしまうので、コンテキストが違うことを明確にするためにスキーマを分けています

なお、本来は DB インスタンスを分けることが DDD 的なコンテキストの分割になりますが、設計の難度があがるので、便宜的にスキーマを分けています。

背景
 マイグレーションの DDL にスキーマ名を含めて記述して JOOQ が吐き出したソースコードを自動生成したことによって、
スキーマ名を指定した SQL でのデータ横断利用が実現できるようになりました。しかし、取り決めなしにJOOQ の自動生成したソースコードを利用したり、スキーマで論理的なコンテキストを作らないと問題が起きやすいことがわかりました。

問題点とは
利用元で欲しいデータの SQL を書くと、下記の問題点があることがわかりました。

最適なクエリをかけない

修正箇所がちらばる (これは影響が絞られるとのトレードオフ、ただし、影響を見ながら全体修正した方が結果的にはメンテしやすい)

依存関係の特定のしやすさ

ケーススタディ
利用者の健康診断の結果が、core_platform  のスキーマに配置しました。このデータが欲しいことがわかっていた機能が、「マイカルテ」(モバイルアプリ) であったためです。ログインしたユーザーが自分自身の健康診断結果を表示するために利用するので、core_platform にユーザーの健診データを取得する　Web API (GET /my-examination-results) を作成して、クエリモデルでデータを取得しました。

ところが、利用者はモバイルアプリだけではありませんでした。ケアコネ (健康相談) でも相談者の健康診断の結果をみたいことがわかりました。

そこで起きた問題がこれです。

https://htkk.sharepoint.com/:p:/r/sites/Well-Gate/_layouts/15/Doc.aspx?sourcedoc=%7BBFEC9628-9C7F-462E-AFCC-4A58309C1CF6%7D&file=%E5%81%A5%E8%A8%BA%E3%83%86%E3%82%99%E3%83%BC%E3%82%BF%E3%82%A4%E3%82%B7%E3%83%A5%E3%83%BC.pptx&action=edit&mobileredirect=trueご使用の OneDrive アカウントを接続 

健診データ取り込み時に、なにも考えずに永続化するとクエリが複雑になることがわかったことがあったりました。この設計で健康診断のデータ取得のクエリが大幅に簡単になりますが、トレードオフとして健康診断結果取り込みの設計に関する知識が必要になりました。
core-platform ではその知識をレビューで拾うことができました。

ケアコネではその知識が拾われませんでした。

解決策
前提としてスキーマ (コンテキスト)が異なるということは、そのスキーマに精通していない人にとっては複雑であると感じる設計が入ることがあります。
どうしても別のコンテキストにアクセスする場合、一般的には Web API を利用します。

このアプリケーションでも、別にスキーマにアクセスする場合、API 経由でアクセスします。

API は、helpo-domain に配置します。

利用する API は
CQS  (Command Query Separation) の クエリモデルでアクセスします。

クエリモデルは REST API 同様に、クライアント (消費者)の事情が入り込まない疎結合な設計にします。

少し無駄なデータを取得するとしても汎用的に利用できるようにします。

配置先は、application/query の下にします。

Web API ではなく、モジュールとして API 設計することで、コンパイラの恩恵を受けながら、リソース取得のコンポーネントを部品化できます。

Dao は原則 internal
dao オブジェクトは原則 DB のデータ構造をそのまま扱います。DB の事情はスキーマの外に漏らしたくありません。そのため、internal (モジュール内でのみの利用) を前提とします。クエリサービスが public に展開されており、クエリサービスが Dao を利用するを目指したいです。



// 外部コンテキストのやり取りであるので adapter として扱う
package jp.co.htkk.l3admin.medicalexamination.adapter.query
class ExaminationResultQuery(private val dao: ExaminationResultDao) {
      fun listBy(fiscalYears: FiscalYear): List<ExaminationResultResource> {
          return dao.getBy(EXAMINATION_RESULT.REFERENCED_FISCAL_YEAR.eq(fiscalYear.value)).let {
              // 単に DB のデータ構造を露出するだけでは要件が足りないユースケースである場合は、REST API のようにResource 設計する
              ExaminationResultResource(
              ...
              )
          }
      }
      fun getBy(userId: UserSub): List<ExaminationResultResource> {
           return dao.getBy(EMPLOYEE.HELPO_USER_ID.eq(userId.value))
      }
      fun listBy(condition: Condition): List<ExaminationResultResource> // => Condition を使うと DB の都合がスキーマ外に露出するので極力避けたいところ


// レイヤーはインフラストラクチャ
package jp.co.htkk.l3admin.medicalexamination.infrastructure.dao
// JOOQ の Dao を使ってもよいが、シンプルではない事情が入り込む場合は自前で Dao を作る
internal class ExaminationResultDao(val dsl: DSLContext) {
    // internal で閉じているので condition を引数で受け取ってもギリギリ OK
    fun getBy(condition: Condition): List<ExaminationResultRecord>{
    } 
}
コマンドの配置先はケースバイケース
CQS のコマンド (書き込み) については、ケースバイケースで考えざるを得ない、、、と考えています。

例えば、健康診断結果の永続化は、mes のスキーマをターゲットとする mes アプリで行います。自分自身のコンテキストで永続化を行います。(そのうち、別のクライアントも出てきますが)

一方で、マイカルテの PHR については、モバイルアプリ (== core-platform から) の永続化のみになります。マイカルテは my-karte スキーマを持っているので、core_platform スキーマとは異なるコンテキスト、ということになります。しかし、そもそもコンテキストを分けるべきものなのか？という疑問もあります。というのも、モバイルアプリユーザーが自分自身のデータとして PHR を投入する以外のユースケースが存在していないためです。

データが投入される入り口が複数存在する可能性は、データを取得する利用者が複数存在する可能性よりも、体感的に低い、と感じられることもあり、

複数のデータ投入方法が出る以外、原則、自分自身のコンテキストの helpo-domain に配置してしまいます。

コマンド API の設計
コマンドの API を設計する場合、query と同様に、adapter レイヤーに配置します。

インターフェースは、プリミティブを中心に構成された、Resource クラスになります。

リソースオブジェクトをドメインオブジェクトに変換して、リポジトリ経由で永続化します。

 



// 外部コンテキストのやり取りであるので adapter として扱う
package jp.co.htkk.l3admin.medicalexamination.adapter.command
class ExaminationResultCommand(private val repository: EmployeeExaminationRepository) {
       fun save(examinationResultResource: ExaminationResultResource) {
            repository.save(examinationResultResource.toDomain())
       }
}
Repository
Repository は集約を取り出すためのドメインオブジェクトです。集約は、DB のオブジェクトとは異なり、値オブジェクトを持つオブジェクトです。必ずしも、DB 定義に引きづられたスキーマを持つ必要がありません。

例えばこのような形になります。



data class EmployeeExamination(
    val employeeExaminationKey: EmployeeExaminationKey,
    val employeeName: String,
    val subAgreementCode: SubAgreementCode,
    val gender: Gender,
    val dateOfBirth: LocalDate,
    val examinationCourse: String?,
    val medicalFacilityName: String?,
    val totalExaminationResultJudgementClassification: String?,
    val oemLastUpdated: LocalDateTime,
    val employeeExaminationResults: List<EmployeeExaminationResult>,
) {
    val corporateAuthCode = employeeExaminationKey.corporateAuthCode
    val employeeNo = employeeExaminationKey.employeeNo
    val examinationDate = employeeExaminationKey.examinationDate
}
Repository と Dao を区別する理由は、ドメインのロジックをドメインオブジェクト (エンティティ) に持たせたい、ということになります。例えば、「請求」の計算について

Repository パターンの場合
「請求」エンティティにドメインオブジェクトに計算ロジックを入れられます。「請求」(あまりにシンプルすぎるので無理やりになっちゃっていますが、、、いわんとしていることを拾ってもらえれば幸いです。)



class Billing(
    val transactionId: TransactionId,
    val userId: UseId,
    amount : Amount
    unit: UnitPrice,
) {
    val total: Amount = amount * unit
}
interface BillingFactory {
      // billing を生成するファクトリメソッド
      fun create(userId: UserId, amount: Amount): Billing
}
エンティティ側で生成した total を永続化する。ロジックがエンティティに入って OOP の原則にも一致する。transactionId は、ファクトリメソッド内で生成。単価などは事前にファクトリメソッド



interface BillingRepository {
    fun add(billing: Billing): Billing
}
Dao パターンの場合
DB の構造を露出した DTO を扱う。計算が、手続きに露出する。場合によっては類似ロジックが散財する。

Dto 生成時に計算するパターン
手続き部分にロジックが入る



class BillingDto(
    val id: Long,
    val userId: String,
    val amount : Int,
    val totalPrice: Int,
) 
class ItemDto(
    val id: Long,
    val unitPrice: Long,
)
dao.insert(
BillingDto(
    id = 1,
    userId = userId,
    amount = amount,
    totalPrice = totalPrice * unitPrice
))
永続化時に計算するパターン
Dto を使わず、Dao のインターフェースを増やす。ユースケースに依存してメソッドが多くなりがち。手続きにロジックが入り込む



class BillinDao {
     fun updateTotalPrice(id: String, userId: String, amount: Int, itemId: String) {
         val item = itemDao.fetchOneById(itemId)
         dsl.update(BILLING).
         set(TOTAL_PRICE, item.unitPrice * amount)
     }
}
クエリで算出するパターン
合計金額は永続化せずに、クエリで算出 (単価が変わると金額が変わる、といったような問題はいったんここでは重要ではないので忘れるとして) クエリにロジックが入り込む。類似したことをやりたいときに、式がバラバラとコピペされていく可能性がある。



class BillingDao {
     fun billing(transactionId: String): BillingDto {
          return select
              unit_price,
              amount,
              item.unit_price * amount as total_price,          
          from
              billing
          where
     }
}
 

依存関係
クエリとコマンドの依存関係を示します。

自分のコンテキスト以外でのデータアクセスが発生したら Query/CommandService を helpo-domain に配置して、クライアントにアクセスさせます。

なお、課金のようにバッチ・オンラインでリポジトリが分かれているが、同じコンテキストになるパターンなどがあるので、すべてこのパターンに乗る、というわけではないのでご注意を。

Query
クエリサービスは Dao に依存します。コンテキストの境界の外にいるクライアントは、QueryService 経由でデータにアクセスします。Query はドメインオブジェクトを扱わないです。クライアントに返すのは DTO になります。

同一コンテキストでのアクセス
helpo-domain にあるリソースは dao だけになります。

スクリーンショット 2025-02-20 15.42.31.png
別コンテキストからのアクセス
helpo-domain に QueryService が配置されます

スクリーンショット 2025-02-20 15.42.40.png
Command
コマンドは、リポジトリ (ドメインオブジェクト) に依存します。インターフェースに対して、リポジトリの実装が依存します。リポジトリの実装は必要に応じて、Dao に依存して、必要なデータを取得します。

Command はドメインオブジェクトを扱います。クライアントはドメインオブジェクトを扱います。

1 コンテキストでのみ永続化が発生する場合
コマンドについては再利用のモチベーションが低い可能性がクエリより高いので、helpo-domain 上には dao のみ配置されるパターンが多くなるように思われる。

スクリーンショット 2025-02-20 15.43.54.png
複数コンテキストで永続化が発生する場合 (レアケース)
スクリーンショット 2025-02-20 15.44.00.png
