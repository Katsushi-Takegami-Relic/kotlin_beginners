テストの粒度
エントリーポイントである、Controller に対して、API テストを実装します。

テスト単位

 

アダプター層・アプリケーション層

ホワイトボックス的

可能な限りテストケースをユースケースレベルに落とし、粒度を粗くします。

粒度の細かいテストはドメイン層・インフラストラクチャ層に回します

ドメイン層・インフラストラクチャ層

ブラックボックス的

テスト設計において、品質を担保するために網羅しておくべき 一般的なテスト観点を記述します。

具体的には API の入り口です。

Spring Boot でのテストを最小限にする
Spring Boot  を使って単体テストを書くとテストの起動に時間がかかり開発効率が落ちます。

単体テストの効率を上げるため、コンポーネント単位でのテストを実施します。

テストケースの粒度はコンポーネントレベルで次第に荒くなっていきます。

どういうことか
レイヤーごとに単体テストを書きます。Spring Boot が必要なレイヤーのみ Spring Boot を起動させて単体テストを書きます。

ドメイン層
境界値やパターン網羅などのテストを実施します。StandardLinkCode というドメインオブジェクトで例示します。



class StandardLinkCode private constructor(
    override val value: String,
) : ValueClass() {
    /**
     * 連携コードの生成に失敗した場合のエラー
     */
    class CodeGenerationError(
        override val message: String,
    ) : IError
    companion object {
        /**
         * 連携コードで使用可能な文字のセット
         */
        private val ALLOWED_CHARS: List<Char> = ALLOWED_LETTERS + ALLOWED_DIGITS
        /**
         * コードが有効な形式かどうかをチェックする。
         * 最低限 1 つの大文字アルファベットと 1 つの数字が入ることを必須とする
         */
        internal fun String.isValid() =
            all { ALLOWED_CHARS.contains(it) } &&
                any { it.isUpperCase() } &&
                any { it.isDigit() }
        /**
         * 新規に連携するコードを生成する。
         */
        tailrec fun create(): StandardLinkCode =
            (1..8)
                .map { ALLOWED_CHARS.random() }
                .joinToString("")
                .let {
                    return if (it.isValid()) {
                        StandardLinkCode(it)
                    } else {
                        create()
                    }
                }
        /**
         * 既存からコードを生成する
         */
        fun of(value: String): Either<CodeGenerationError, StandardLinkCode> =
            when {
                value.length != 8 -> CodeGenerationError("コードは8桁である必要があります").left()
                !value.all { ALLOWED_CHARS.contains(it) } -> CodeGenerationError("コードは大文字英数字のみです").left()
                !value.isValid() -> CodeGenerationError("コードは少なくとも1つの大文字アルファベットと1つの数字を含む必要があります").left()
                else -> StandardLinkCode(value).right()
            }
    }
}
このテストは、各種文字種などのパターンを全網羅します

テスト観点は下記のようなものがあります。

create()メソッドのテスト
* 8桁の有効なコードが生成されること - 生成されるコードが8桁で、大文字英数字のみ、I・Oを含まないことを確認
* 複数回実行しても有効なコードが生成されること - 100回実行して毎回有効なコードが生成されることを確認
* 生成されるコードが毎回異なること（高確率） - 50回生成して重複が少ないことを確認
* 生成されるコードにIとOが含まれないこと - 100回生成してI・Oが含まれないことを確認認

CodeGenerationErrorのテスト
* エラーメッセージが正しく設定されること - エラーオブジェクトのメッセージ設定を確認
* IErrorインターフェースを実装していること - インターフェース実装の確認

ValueClassの継承テスト
* 同じ値のStandardLinkCodeは等価であること - 等価性とハッシュコードの一致を確認
* 異なる値のStandardLinkCodeは非等価であること - 異なる値での非等価性を確認
* toStringが値を返すこと - 文字列表現の確認

境界値テスト
* 許可される文字のみで構成された8桁のコード（アルファベット・数字両方含む）が有効であること - * 許可文字セットの境界値テスト
* 数字のみまたはアルファベットのみのコードが無効であること - 文字種組み合わせの境界値テスト
* 7桁と9桁のコードが無効であること - 長さの境界値テスト

インフラストラクチャ層
主に Dao/Repository の実装部分の単体テストを書きます。

このテストを作る際の検討事項は下記です。

JOOQ の DSLContext から Dao/Repository の実装をオブジェクトを自分で生成します

生成する Dao/Repository は DaoRegistry/RepositoryRegistry に登録します

例
DSLContext から Dao/Repository をレジストリに登録します

DaoRegistry



object CfsDaoRegistry {
    val segmentDao = SegmentDao(dsl = dslContext) // ht-test-module にて定義済み
    val realTimeSegmentDao = RealTimeSegmentDao(dsl = dslContext)
}
RepositoryRegistry



package jp.co.htkk.admin.l2admin.cfs.testtool.registry
import jp.co.htkk.admin.l2admin.cfs.infrastructure.JooqFilterTagRepository
import org.jooq.DSLContext
object CfsRepositoryRegistry {
    val filterTagRepository = JooqFilterTagRepository(dslContext)
}
テスト実行
これらのリポジトリを単体テストに AbstractJooqTestClass を継承して実行します。Spring Boot が起動せず、DB の構築が行われます。



class JooqSegmentSetConditionRepositoryTest : AbstractJooqTestClass() {
    @Test
    @DisplayName("新規登録/更新/存在チェックをまとめてテスト")
    fun testAddAndUpdate() {
        // 新規登録のテスト
        // Given
        val segmentSetConditionForAdd =
            SegmentSetConditionFixtures
                .create(
                    segmentSetConditionId = null, // 新規登録なのでIDはnull
                    name = "登録したセグメント集合条件",
                    explanation = "登録したセグメント集合条件の説明文",
                    segmentIds =
                        listOf(
                            segmentDto1.segmentId,
                            segmentDto2.segmentId,
                        ).map { SegmentId.fromDb(it) },
                )
        // When static スターインポートを使うことでグローバルに repository にアクセス可能
        filterTagRepository.add(
            segmentSetCondition = segmentSetConditionForAdd,
            createdBy = HtAdmin(userSub = UUID.randomUUID().toString(), userName = "登録者"),
        )
}
fixture パターン
Fixtures パターンを用意してテスト用のデータを構築できるようにします。

デフォルト値をセットして利用元がテストで気にしない項目は自動的にセットします

Fixtures クラスは、データ生成の責務はありますが、永続化の責務はないです。副作用のないクラス設計にします。



object SegmentSetConditionDtoFixtures {
    fun create(
        segmentSetConditionId: Long? = null,
        name: String = "セグメント集合条件${UUID.randomUUID()}", // カラムにユニーク制約があるので被らないようにする
        explanation: String? = null,
        createdBy: String = UUID.randomUUID().toString(),
        updatedBy: String = UUID.randomUUID().toString(),
        createdAt: LocalDateTime = clock().now(),
        updatedAt: LocalDateTime = clock().now(),
    ) = SegmentSetConditionDto(
        segmentSetConditionId = segmentSetConditionId,
        name = name,
        explanation = explanation,
        createdBy = createdBy,
        updatedBy = updatedBy,
        createdAt = createdAt,
        updatedAt = updatedAt,
    )
}
DB について
DB は開発用 DB を使うと、どこでも単体テストができる、という状況から遠ざかります。

これを避けるため、H2 などのインメモリ DB を利用します。

注意点
H2 などのインメモリ DB は非常に高速ですが、やはり多くのデータの出し入れをしているとテストが遅くなっていきます。テストクラスの終了前後で、テストデータの投入をする必要がありますが、すべてのテストクラスでデータの出し入れをすると時間がかかってしまいます。そこで、テストが起動する最初に、

マスタデータ
DBUnit などで CSV 定義して一括投入

トランザクションデータ
CSV でデータを用意するとつらすぎるので、Domain Object などを任意の形で投入するテストヘルパーメソッドを作って投入

というルールで運用を考えています。イメージとしては、各テストクラスは基底の親クラスを実装して、親クラスの Companion Object / Static 初期化子で DB の初期化を行うにとどめます。



class abstract AbstractBaseClass {
    companion object {
        fun init() {
           // DB の初期化
        }
    }
}
アプリケーションサービス層からのテスト
ユースケースのテストケースを網羅したテストを実施します。AbstractJooqTestClass を継承してクラスを作成します。

リポジトリのテストケースで作成した、DaoRegistry/RepositoryRegistry を利用できるようになっているので、都度インスタンスをテストで生成する必要がないです。



class FilterTagCreateServiceTest : AbstractJooqTestClass() {
    @DisplayName("createメソッドのテスト")
    @Test
    fun create_ok() {
        withSetupAndRollback(
            setup = {},
            test = { txDsl ->
                // 自前でアプリケーションサービスを生成する
                val sut = FilterTagCreateService(filterTagRepository)
                val command = CreateFilterTagCommand(
                    filterTagName = "ABC会社向けフィルタタグ",
                    explanation = "ABC会社向けのフィルタタグです"
                )
                val actual = sut.create(createdBy = HtAdminFixture.default, command = command)
                assertThat(actual.filterTagId).isNotNull()
                assertThat(actual.filterTagName).isEqualTo(command.filterTagName)
                assertThat(actual.updatedBy).isEqualTo(HtAdminFixture.expectedDefaultUserName)
                assertThat(actual.status).isEqualTo(FilterTagStatus.UNUSED)
                assertThat(actual.explanation).isEqualTo(command.explanation)
            }
        )
    }
API テスト
インクリメンタル開発では修正により副作用が生じ、API の入出力（Input/Output）が意図せず変わってしまうことがあります。たとえば、DTO の項目削除がクライアント側に破壊的影響を与えることもあります。これを防ぐため、Spring Boot の機能を用いて API の入出力をテストし、仕様の変化を検知できるようにします。

注意点
API テストの段階では多くのテストケースが完了していることになります。

以下 2 点程度の確認をするにとどめてテストケースを肥大化させないよう設計してください。

Input のバリデーション、メッセージ確認

正常系のアウトプット

方法
API のテストについては、MockMvc にて実施します。
エンドポイント名は、一度しか書かない様にしてください。

悪い例
テストケースごとに users というエンドポイント名を書いています。users が複数回出てくるのでを grep するときに何個も候補が出てきてみずらくなります



class UserTest {
    @Test
    @DisplayName("クエリパラメーターを指定なしでユーザーを取得できること")
    fun testUserGet() {
        val response = mockMvc.perform(
        MockMvcRequestBuilders.get("/users") // users というエンドポイント
            .header(
                "Authorization",
                "Bearer .....",
            )
    ).andReturn().response
    assertThat("レスポンスステータスが 200 であること", response.status, `is`(200`))
    }
    @Test
    @DisplayName("クエリパラメーターを指定してでユーザーを取得できること")
    fun testUserGet() {
        val response = mockMvc.perform(
             MockMvcRequestBuilders.get("/users?sub=324234-124gsz") // users というエンドポイント
            .contentType(MediaType.APPLICATION_JSON)
            .content(objectMapper.writeValueAsString(body))
            .header(
                "Authorization",
                "Bearer .....",
            )
    ).andReturn().response
    assertThat("レスポンスステータスが 200 であること", response.status, `is`(200`))
    }    
}
良い例
テストする API は関数にして、エンドポイントを書く回数は一度にする。



fun MockMvc.getUser(queryString: String?): MockHttpServletResponse {
      return perform(
             MockMvcRequestBuilders.get("/users".let { if (queryString == null) it else "/" }) // users というエンドポイント
            .contentType(MediaType.APPLICATION_JSON)
            .content(objectMapper.writeValueAsString(body))
            .header(
                "Authorization",
                "Bearer .....",
            )
    ).andReturn().response
}
単体テストでの AWS の接続
Role の設定を適切に行なっています。AWS に依存した Cognito, S3 などのリソースのアクセスは可能です。モックの必要性がありません。

AWS 以外の外部サービス接続
モックします。外部アクセスする実装はコンポーネント化してモックできるように設計してください。
