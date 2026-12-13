# laragear/webauthnからlaravel/passkeysへの移行手順。登録済みのパスキーも引き継ぐ

laragear/webauthn で作ったパスキーのログインを、今もそのまま動かしていないだろうか。このパッケージは開発が終わっている。[README](https://github.com/Laragear/WebAuthn) の1行目にも、laravel/passkeys に置き換えられたと書いてある。

困るのは、登録済みのパスキーだ。移行先の README に、既存の鍵を引き継ぐ手順は無い。日本語と英語で探した範囲でも見つからなかった。

なので、自分で変換した。利用者には何も頼んでいない。本番の変換で失敗した行は0件で、私のパスキーも登録し直さずに使えている。受け皿のテーブル、変換コード、流す順番、laragear の消し方まで、手順として書いておく。

[[TOC]]

---

## 環境・前提

- PHP 8.3 / Laravel 12
- MySQL 8.0
- laragear/webauthn 4.1.0
- laravel/passkeys 0.2.1 で着手し、途中で 0.3.0 へ
- web-auth/webauthn-lib 5.3.9（laravel/passkeys が内部で使う）。これから入れるなら 5.3.18 以上。理由は最後に書く

laragear の 4.x は Laravel 12 までしか対応していない。5.x に上げる手もあったが、開発が終わったパッケージに認証を預け続けるのは避けたかった。

コードは仕事で使ったものを要所だけに縮め、テーブル名などを一般的な名前に直してある。

## なぜ再登録を頼まなかったのか

いちばん簡単なのは「お手数ですが、パスキーを登録し直してください」と案内することだ。コードは1行も要らない。

やめた理由は2つある。

まず、こちらの都合の移行で利用者に手間をかけたくなかった。パッケージの開発が終わったことは、利用者には関係が無い。

もう1つは、問い合わせと離脱が怖かった。ある朝、いつもの指紋でログインできなくなる。そこで画面の案内を読んで登録し直してくれる人ばかりではない。そのまま来なくなる人もいる。

変換コマンドは最初の版で約200行になった。テストはその3倍ある。それでも、利用者に頼むより自分が書くほうを選んだ。

## 移行の流れ

1. laragear を残したまま laravel/passkeys を入れ、受け皿のテーブルを作る
2. 変換コマンドを書いて本番へ出し、dry-run で確かめる
3. ログインと登録の画面を laravel/passkeys に切り替える
4. すぐに変換を1回だけ流す
5. 日を置いて laragear を消す

大事なのは 3 と 4 の順番だ。逆にすると、消したはずの鍵が生き残る。理由は後で書く。

## 受け皿のテーブルを作る

laragear と laravel/passkeys は同時に入れておける。

```bash
composer require laravel/passkeys
php artisan vendor:publish --tag=passkeys-migrations
```

User には両方の trait を付ける。

```php
use Illuminate\Foundation\Auth\User as Authenticatable;
use Laragear\WebAuthn\Contracts\WebAuthnAuthenticatable;
use Laragear\WebAuthn\WebAuthnAuthentication;
use Laravel\Passkeys\Contracts\PasskeyUser;
use Laravel\Passkeys\PasskeyAuthenticatable;

class User extends Authenticatable implements PasskeyUser, WebAuthnAuthenticatable
{
    use PasskeyAuthenticatable, WebAuthnAuthentication;
}
```

laravel/passkeys は、入れただけでログインや登録のルートを足す。切り替えるまでは、AppServiceProvider の register で止めておく。

```php
Passkeys::ignoreRoutes();
```

マイグレーションは、流す前に2か所を見る。

1つ目は credential_id の長さだ。laragear の id は 510 文字で、標準の 255 文字だと長い ID が入らない。どの環境でも広げておく。

```php
$table->string('credential_id', 510)->unique();
```

2つ目は user_id の型だ。標準のままだと bigint unsigned になる。昔の Laravel から使っていて users.id が increments（int unsigned）なら、型が合わずに MySQL の 3780 で止まる。その場合は foreignIdFor の行を書き換える。

```php
$table->unsignedInteger('user_id');
$table->foreign('user_id')->references('id')->on('users')->cascadeOnDelete();
```

型は本番の DB で確かめてほしい。うちは本番だけ符号付きの int で、migrate がここで止まった。符号付きなら unsignedInteger ではなく integer にする。

## 変換コマンドを書く

### 列の対応

パスキーの秘密鍵は、利用者の端末かパスワードマネージャーの中にある。サーバーが持っているのは公開鍵と付属の情報だけだ。だからサーバー側の置き場所を変えても、公開鍵と ID が正しく移っていれば、端末側は引っ越しに気づかない。

対応はこうなる。左が laragear の「webauthn_credentials」、右が laravel/passkeys の「passkeys」だ。

- id → credential_id: どちらも base64url。laragear 側は末尾に「=」が付くことがあるので落とす
- public_key → credential の中の公開鍵: PEM から COSE へ作り直す。COSE は WebAuthn で使う公開鍵の形式で、中身は CBOR というバイナリ
- user_id → credential の中の userHandle: 登録のときに端末へ渡した利用者の ID。UUID を24バイトの値に直す。後で説明する
- counter → credential の中の counter: そのまま引き継ぐ
- rp_id → 移さない。今の RP ID（パスキーを使うドメイン）と同じかどうかだけ確かめる
- alias → name
- disabled_at → 移さない。値が入っている行は飛ばす

public_key は APP_KEY で暗号化されて入っている。DB を直接読んでも中身は分からないので、laragear のモデルを通して読む。つまり、**変換が終わるまで laragear は消せない**。

### 変換コード

行を1つ受け取って、新しいテーブルに入れる部分がこれだ。無効な行、RP ID が違う行、変換済みの行は、この手前で除いておく。

```php
use App\Models\User;
use Laragear\WebAuthn\Models\WebAuthnCredential;
use Laravel\Passkeys\Actions\StorePasskey;
use ParagonIE\ConstantTime\Base64UrlSafe;
use Symfony\Component\Uid\Uuid;
use Webauthn\CredentialRecord;
use Webauthn\TrustPath\EmptyTrustPath;

private function import(StorePasskey $store, User $user, WebAuthnCredential $row, bool $dryRun): string
{
    $publicKey = $this->cosePublicKey((string) $row->public_key);

    if ($publicKey === null) {
        return '対応外の鍵';
    }

    $record = CredentialRecord::create(
        publicKeyCredentialId: Base64UrlSafe::decodeNoPadding(rtrim((string) $row->id, '=')),
        type: 'public-key',
        transports: array_values((array) ($row->transports ?? [])),
        attestationType: 'none',
        trustPath: EmptyTrustPath::create(),
        aaguid: Uuid::fromString($row->aaguid ?: '00000000-0000-0000-0000-000000000000'),
        credentialPublicKey: $publicKey,
        userHandle: base64_decode(str_replace('-', '', (string) $row->user_id), true),
        counter: (int) ($row->counter ?? 0),
    );

    if (! $dryRun) {
        $store->createPasskey($user, $row->alias ?? 'Passkey', $record);
    }

    return '変換';
}
```

保存は自前で INSERT せず、パッケージの「createPasskey」に任せた。JSON の形を自分で真似しなくて済む。戻り値の文字列は、理由ごとの件数を数えるのに使う。

公開鍵を COSE に直す部分はこう書いた。

```php
use CBOR\ByteStringObject;
use CBOR\CBORObject;
use CBOR\MapItem;
use CBOR\MapObject;
use CBOR\NegativeIntegerObject;
use CBOR\UnsignedIntegerObject;

private function cosePublicKey(string $pem): ?string
{
    $details = openssl_pkey_get_details(openssl_pkey_get_public($pem));

    // ES256（P-256）
    if ($details['type'] === OPENSSL_KEYTYPE_EC && $details['ec']['curve_name'] === 'prime256v1') {
        return (string) MapObject::create([
            $this->item(1, UnsignedIntegerObject::create(2)),    // kty: EC2
            $this->item(3, NegativeIntegerObject::create(-7)),   // alg: ES256
            $this->item(-1, UnsignedIntegerObject::create(1)),   // crv: P-256
            $this->item(-2, ByteStringObject::create(str_pad($details['ec']['x'], 32, "\0", STR_PAD_LEFT))),
            $this->item(-3, ByteStringObject::create(str_pad($details['ec']['y'], 32, "\0", STR_PAD_LEFT))),
        ]);
    }

    // RS256
    if ($details['type'] === OPENSSL_KEYTYPE_RSA) {
        return (string) MapObject::create([
            $this->item(1, UnsignedIntegerObject::create(3)),    // kty: RSA
            $this->item(3, NegativeIntegerObject::create(-257)), // alg: RS256
            $this->item(-1, ByteStringObject::create($details['rsa']['n'])),
            $this->item(-2, ByteStringObject::create($details['rsa']['e'])),
        ]);
    }

    return null; // Ed25519 など。移行先の検証器が受け付けない
}

private function item(int $key, CBORObject $value): MapItem
{
    return MapItem::create(
        $key >= 0 ? UnsignedIntegerObject::create($key) : NegativeIntegerObject::create($key),
        $value,
    );
}
```

P-256 と RSA 以外は null を返し、上の「対応外の鍵」になる。

本番の変換は webauthn-lib 5.3.9 で流した。記事に載せた形のコードは、5.3.18 でも P-256 と RSA の署名の検証まで通している。

### userHandle は UUID の文字列でも16バイトでもない

laragear は UUID からハイフンを抜いた16進の32文字をブラウザに渡す。うちの登録画面は、それを base64 として復号してから端末に渡していた。結果は24バイト。UUID の16バイトではない。ここを間違えると、署名が正しくても userHandle の不一致でログインを拒否される。

laragear に付いてくる JS でも、後継の Webpass でも同じ24バイトになる。登録画面の JS を自分で書いたなら、user.id をどう復号しているかを先に確かめてほしい。やり方が違えば、変換の式も変わる。

### 座標の先頭のゼロが消える

openssl は P-256 の座標を返すとき、先頭のゼロのバイトを落とす。上のコードで32バイトに揃えているのはそのためだ。Claude に鍵を600本作らせたら、7本が32バイトに足りなかった。約1%。テストで1、2本試しただけなら、まず気づかない。

### dry-run が失敗を隠す

最初の版の dry-run は、組み立ての前に「変換できます」と数えていた。これだと、値のおかしい行が本番で初めて失敗する。Codex にレビューさせたら、そこを突かれた。書き込みの直前まで同じ処理を通して、保存だけを飛ばすのが正しい。

## 切り替えてから、変換を1回だけ流す

私の最初の計画は、切り替えの前に変換を済ませておくものだった。止まる時間が無くて良さそうに見える。これも Codex に止められた。

変換してから切り替えるまでの間に、利用者が旧画面でパスキーを消したとする。消えるのは古いテーブルの行だけで、新しいテーブルには有効な鍵が残る。消したはずの鍵でログインできてしまう。

だから、本番ではこう進める。

1. 変換コマンドだけを先に出し、dry-run で失敗、対応外、RP ID の不一致が0件なのを確かめる
2. 画面の JS を @laravel/passkeys に替え、ignoreRoutes と旧画面のルートを消してデプロイする
3. すぐにもう一度 dry-run を流す
4. 変換を1回だけ流す

1 を飛ばすと、変換できない行に気づくのが、旧画面を消した後になる。2 から 4 までの数分は、パスキーでログインできない。パスワードでは入れるが、利用の少ない時間を選んだほうがいい。

変換を1回だけにするのにも理由がある。新しい画面でパスキーを消しても、パッケージ標準の削除では古いテーブルの行が残る。そこで変換を流し直すと、消した鍵が戻ってくる。うちは laragear を消すまでの間、削除のときに古い行の disabled_at も埋めるようにした。

## 変換しても救えないパスキーがある

- Ed25519 の鍵: webauthn-lib 5.3.9 の標準の検証器は ES256 と RS256 だけを受け付ける
- PIN などの本人確認が無いセキュリティキー: laravel/passkeys は本人確認を必須にしていて、設定ファイルに外す項目は無い
- 端末に利用者の情報を保存していないセキュリティキー: 変換は成功するのに、ログインの候補に出てこない
- iOS の Safari で userHandle が化けたもの: バイナリの値を UTF-8 として扱う不具合だ。[報告](https://github.com/laravel/passkeys-server/issues/41) があり、0.3.0 の [対策](https://github.com/laravel/passkeys-server/pull/42) は新しく登録する分だけが対象

本人確認は、処理のクラスを差し替えて外す案も検討した。でも、それでは認証が弱くなる。やめた。

3つ目は dry-run でも見つからない。laravel/passkeys の標準のログインは、ID を指定せずに端末へ鍵を探させる。laragear の既定は、端末への保存を「できれば」と頼むだけだ。保存されていない鍵が混ざっていてもおかしくない。これはソースを読んでの判断で、実機では試していない。

最後の1つは他人事ではない。変換したパスキーの userHandle は、まさにバイナリの24バイトだ。本番で変換した後、自分の iPhone の Safari で試した。入れた。PC でも入れた。

ただし、実機で確かめたのは私のパスキーだけだ。全部の端末で大丈夫だとは言えない。パスワードやメールでの再設定など、別の入口は残しておいてほしい。

## laragear を消す

変換を流した後、日を置いてもう一度 dry-run を流してから消した。見るのは「変換」の件数だけでは足りない。変換が0件でも、失敗が1件あれば、その人の鍵は置き去りになる。失敗、対応外、RP ID の不一致が全部0で、終了コードも0なのを確かめた。

消すのは、パッケージ、config/webauthn.php、User に付けた laragear の trait とインターフェース。config/auth.php の driver を「eloquent-webauthn」にしていたら、「eloquent」に戻す。

変換コマンドも一緒に消した。その前に、テスト用の鍵で変換済みの行を作って固定のデータとして残し、ログインのテストに使っている。作った道具が無くなっても、できた行の形は守れる。

古い webauthn_credentials テーブルは、同じリリースでは消さない。うちの migrate はアプリの入れ替えより先に走る。同じリリースで消すと、入れ替わるまで動いている古いコードが、もう存在しないテーブルを読みに行く。

## 1.0 前のパッケージに認証を預けるのか

laravel/passkeys は 0.3.0 で、まだ 1.0 ではない。正直、不安は残っている。0.3.0 でも Laravel 11 が対象から外れ、userHandle の形式が変わった。

移行の後には、webauthn-lib にも脆弱性の勧告が6件出た。5.3.13 より前が対象で、うちは CI の検査がビルドを止めて気づいた。その後も、5.3.14 から 5.3.17 までを対象にした別の勧告が出ている。この記事のとおりに移すなら、webauthn-lib は 5.3.18 以上にして、composer audit も流してほしい。

それでも、開発が終わったパッケージに残るよりはましだ。laragear に脆弱性が見つかっても、直してくれる人がもういない。勧告を追いかけるのは面倒だが、直した版が出てくるだけいい。

移す前に2つだけ見てほしい。登録画面の JS が user.id をどう復号しているかと、本番の users.id の型だ。この2つが分かれば、あとは上の順番で進められる。

---

Laravel の本番で踏んだ罠は、ほかにも書いている。

- [Bref 3移行でLambdaが250MB超過と全ページ500。upgrade guideに無い2つの罠](https://note.com/morodomi/n/n46c4f0994299)
- [CloudFront配下でLaravelがhttpsにならない問題](https://note.com/morodomi/n/n039a1427c995)

同じ移行で別の罠を踏んだ方は、コメントで教えてください。

## ハッシュタグ候補

#Laravel, #パスキー, #WebAuthn, #PHP, #エンジニア
