# Emonkak/Di

emonkak/d1 は Dependency Injection(DI) を実現するためのいわゆるDIコンテナを提供するフレームワークです。
[brick/di](https://github.com/brick/di) と [guice](https://github.com/google/guice) にインスパイアされて作成しました。

## Requirements

- PHP 5.4 or higher
- HHVM

## Getting Started

[Composer](https://getcomposer.org/) を利用してインストールします。

```
$ composer require emonkak/di
```

以下は実際に動作するコード例です。

```php
<?php
use Emonkak\Di\Cache\ApcCache;
use Emonkak\Di\Container;

// デフォルト実装
$container = Container::create();

// `Foo` の依存を解決して値を実体化する
$foo = $container->get(Foo::class);

assert($foo instanceof Foo);
assert($foo->bar instanceof Bar);
assert($foo->bar->baz instanceof Baz);
assert($foo->baz instanceof Baz);

class Foo {
    function __construct(Bar $bar, Baz $baz) {
        $this->bar = $bar;
        $this->baz = $baz;
    }
}
class Bar {
    function __construct(Baz $baz) {
        $this->baz = $baz;
    }
}
class Baz {}
```

## Architecture

emonkak/di は依存の解決を3つのフェーズに分解して行います。
これによって純粋に依存のみを表現したオブジェクト(*Dependency*)が得られるので、これをそのままキャッシュして効率化することができます。
*Dependency* からは単に値を生成するだけではなく、依存を表現したクラス関係図を生成したり、インスタンスを生成するためのコードを生成することもできます。

1. Defining Phase

    依存性解決のための定義(*Definition*)をコンテナ(*Container*)に対して登録するフェーズです。

    例えば `FooInterface` の実装として `FooImpl` を用いるというように、インターフェイス(抽象)に対してクラス(実装)を指定するなどします。
    このフェーズはアプリケーションの実行時に必ず実行する必要がありますが、定義以外の操作を何もしないので処理は非常に軽量です。

2. Resolving Phase

    *Definition* から依存(*Dependency*)の解決を行うフェーズです。

    例えば `FooImpl` は `BarImpl` と `BazImpl` に依存している等の情報を *Container* に登録された *Definition* から収集して *Dependency* を生成します。
    このフェーズではリフレクションやアノテーションの解決が必要になるので、処理は非常に重いものになります。
    しかし *Dependency* はシリアライズ可能なので一度解決した依存をキャッシュすることで、このフェーズの処理をキャッシュにより高速に解決することができます。

3. Materializing Phase

    *Dependency* はある値についての依存情報をすべて保持していますが、それそのものは値ではありません。
    値を得るためには *Dependency* を実体化させる必要があります。
    それを行うのがこのフェーズです。

    例えば `FooImpl` が依存する `BarImpl` と `BazImpl` のインスタンスを生成して、それを `FooImpl` のコンストラクターに与えてインスタンスを生成するなどします。
    インスタンス生成の他に *Dependency* からクラス関係図図を生成するなどの操作を行こともできます。

全体の流れとしては *Container* に *Definition*  を登録する。それを元に *Dependency* を生成し、さらにそこから値を実体化するという流れになります。
実際のコードで表すと以下のようになります。

```php
// Initialize the container.
$container = Container::create();

// Defining Phase: Register `FooInterface` definition to the container.
$container->bind(FooInterface::class)->to(FooImpl::class);

// Resolving Phase: Resolve `FooInterface` dependency.
$dependency = $container->resolve(FooInterface::class);

// Materializing Phase: Materialize `FooInterface` dependency.
$value = $container->materialize($dependency);  // => `FooInterface` instance
```

## How to use
### コンテナを作成する

コンテナの実装としては [`Emonkak\Di\Container`](https://github.com/emonkak/php-di/blob/master/src/Container.php) と、[Pimple](http://pimple.sensiolabs.org/) をバックエンドとして利用する [`Emonkak\Di\PimpleContainer`](https://github.com/emonkak/php-di/blob/master/src/PimpleContainer.php) が提供されています。
双方とも共通の [`Emonkak\Di\AbstractContainer`](https://github.com/emonkak/php-di/blob/master/src/AbstractContainer.php) を継承して実装されています。
ここでは `Container` について解説します。

`Container` はコンストラクターに3つの引数を持ちます：

- [`Emonkak\Di\InjectionPolicy\InjectionPolicyInterface`](https://github.com/emonkak/php-di/blob/master/src/InjectionPolicy/InjectionPolicyInterface.php): 依存性注入に関する方針
- `ArrayAccess` `$cache`: Dependency のキャッシュを格納するオブジェクト
- `ArrayAccess` `$pool`: 値(シングルトンインスタンス)を格納するプール

```php
use Emonkak\Di\Cache\ApcCache;
use Emonkak\Di\Container;
use Emonkak\Di\InjectionPolicy\AnnotationInjectionPolicy;

// アノテーション解析と依存をAPCにキャッシュする場合
$container = new Container(
    AnnotationInjectionPolicy::create(),
    new ApcCache('version_string'),     // DependencyのキャッシュをAPC上に格納する
    new \ArrayObject()  // Singletonインスタンスを配列に格納する
);
```

これらの引数を省略してインスタンスを作成するファクトリメソッドも定義されています：

```php
use Emonkak\Di\InjectionPolicy\DefaultInjectionPolicy;

$container = Container::create();

// 上記は以下のコードと等価
$container = new Container(
    new DefaultInjectionPolicy(),
    new \ArrayObject(),
    new \ArrayObject()
);
```

### 値(インスタンス)を生成する

値(インスタンス)を生成するには `AbstractContainer::get()` を利用します。
`AbstractContainer` は [`Interop\Container\ContainerInterface`](https://github.com/container-interop/container-interop/blob/master/src/Interop/Container/ContainerInterface.php) を実装しているので、`get()` はここから継承されたメソッドです。

*Container* に設定されていない依存でも、`InjectionPolicyInterface` によって解決可能であればそれが利用されます(いわゆるAuto-Wiring)。

```php
use Emonkak\Di\Container;

$container = Container::create();
$foo = $container->get(Foo::class);

assert($foo instanceof $foo);
assert($foo->bar instanceof $foo->bar);

class Foo
{
    public function __construct(Bar $bar)
    {
        $this->bar = $bar;
    }
}

class Bar
{
}
```

### 依存性注入の方針を設定する

依存性注入の方針は `InjectionPolicyInterface` で表され、*Container* のコンストラクター経由で設定できます。

`InjectionPolicyInterface` の実装としてはデフォルトの [`Emonkak\Di\InjectionPolicy\DefaultInjectionPolicy`](https://github.com/emonkak/php-di/blob/master/src/InjectionPolicy/DefaultInjectionPolicy.php) と、
[doctrine/annotations](https://github.com/doctrine/annotations) によるアノテーションを利用する [`Emonkak\Di\Injection\AnnotationInjectionPolicy`](https://github.com/emonkak/php-di/blob/master/src/InjectionPolicy/AnnotationInjectionPolicy.php) が提供されます。
`AnnotationInjectionPolicy` でアノテーションが見つからない場合には、処理はデフォルトの `InjectionPolicyInterface` にフォールバックされます(明示的に設定しなければ `DefaultInjectionPolicy` にフォールバック)。

`InjectionPolicyInterface` は以下のメソッドを持ちます。

- `\ReflectionMethod[] getInjectableMethods(\ReflectionClass $class)`

    依存を注入することができるメソッド(セッターインジェクションの対象)の一覧を取得します。

    `DefaultInjectionPolicy` では常にどのメソッドも対象としません。

    `AnnotationInjectionPolicy` では `Emonkak\Di\Annotation\Inject` アノテーションが付いているものが対象となります。

    ```php
    /**
     * @Inject
     */
    public function setFoo(Foo $foo)
    {
        ...
    }
    ```

- `\ReflectionProperty[] getInjectableProperties(\ReflectionClass $class)`

    依存を注入することができるプロパティ(プロパティインジェクションの対象)の一覧を取得します。

    `DefaultInjectionPolicy` では常にどのプロパティも対象としません。

    `AnnotationInjectionPolicy` では `Emonkak\Di\Annotation\Inject` アノテーションが付いているものが対象となります。

    ```php
    /**
     * @Inject
     */
    private $foo;
    ```

- `string getParameterKey(\ReflectionParameter $param)`

    ある関数かメソッドのパラメータ(引数)について、どのような依存を注入するのかを示すキーを取得します。

    `DefaultInjectionPolicy` ではクラス名の type annotation が付いていればそのクラス名を返し、無ければパラメータ名の頭に `$` を付けた文字列を返します(例：`$foo`)。

    `AnnotationInjectionPolicy` ではメソッドに対する `Emonkak\Di\Annotation\Qualifier` アノテーションから依存する値を示す文字列を返します。
    関数に対するアノテーションについてはサポートされないので単に無視される点に注意して下さい。

    ```php
    /**
     * @Inject
     * @Qualifier(foo=FooImpl::class)
     */
    public function setFoo(Foo $foo)
    {
        ...
    }
    ```

- `string getPropertyKey(\ReflectionProperty $param)`

    クラスのプロパティ(インスタンス変数)について、どのような依存を注入するのかを示すキーを取得します。

    `DefaultInjectionPolicy` では常にプロパティ名の頭に `$` を付けた文字列を返します(例：`$foo`)。

    `AnnotationInjectionPolicy` ではプロパティに付いた `Emonkak\Di\Annotation\Qualifier` アノテーションから依存する値を示す文字列を返します。

    ```php
    /**
     * @Inject
     * @Qualifier(FooImpl::class)
     */
    private $foo;
    ```

- `ScopeInterface getScope(\ReflectionClass $param)`

    そのクラスがどのようなスコープを持っているかを返します。
    スコープとは値の有効範囲で、*Container* において唯一のインスタンスを生成する `Emonkak\Di\Scope\SingletonScope` と、その都度インスタンスを生成する `Emonkak\Di\Scope\PrototypeScope` が提供されます。

    `DefaultInjectionPolicy` では常に `PrototypeScope` を返します。

    `AnnotationInjectionPolicy` では `Emonkak\Di\Annotation\Scope` アノテーションに与えられた定数を元に決定されます。

    ```php
    /**
     * @Scope(Scope::SINGLETON)
     */
    class Foo {
    }
    ```

- `boolean isInjectableClass(\ReflectionClass $class)`

    そのクラスに対して依存を注入することができるかどうかを返します。

    `DefaultInjectionPolicy` では [`ReflectionClass::isInstantiable`](http://php.net/manual/reflectionclass.isinstantiable.php) の結果を返します。

    `AnnotationInjectionPolicy` では `Emonkak\Di\Annotation\Inject` アノテーションが付いれば `true` を、
    付いていなければデフォルトの `InjectionPolicyInterface` にフォールバックされます。

### インターフェイスに対応するクラスを登録する

あるインターフェイス(抽象)について、実際に使用するクラス(実装)を登録するには `AbstractContainer::bind()` を利用します。

```php
use Emonkak\Di\Container;
use Emonkak\Di\Scope\SingletonScope;

$container = Container::create();

// `FooInterface` の 実装として `Foo` を利用する：
$container->bind(FooInterface::class)->to(Foo::class);

$foo = $container->get(FooInterface::class);
assert($foo instanceof Foo);

// シングルトンにする場合：
$container->bind(FooInterface::class)->to(Foo::class)->in(SingletonScope::getInstance());

$foo1 = $container->get(FooInterface::class);
$foo2 = $container->get(FooInterface::class);
assert($foo1 === $foo2);
```

### ファクトリを登録する

インスタンスを生成するファクトリを登録するには `AbstractContainer::factory()` を利用します。
ファクトリとして無名関数を登録した場合には、シリアライズ時に [jeremeamia/super_closure](https://github.com/jeremeamia/super_closure) が利用されます。
これにはPHPコードのパースが必要になるのでパフォーマンスの面で不利です。
気になる場合は無名関数を使用しないことを推奨します。

```php
use Emonkak\Di\Container;
use Emonkak\Di\Scope\SingletonScope;

$container = Container::create();
$container->factory(Foo::class, function(Bar $bar, Baz $baz) {
    return new Foo($bar, $baz);
});

$foo = $container->get(Foo::class);
assert($foo instanceof Foo);

// シングルトンにする場合
$container->factory(Foo::class, function(Bar $bar, Baz $baz) {
    return new Foo($bar, $baz);
})->in(SingletonScope::getInstance());

$foo1 = $container->get(Foo::class);
$foo2 = $container->get(Foo::class);
assert($foo1 === $foo2);
```

### エイリアスを登録する

ある値が、指定した依存を指すようにするには `AbstractContainer::alias()` を利用します。
`alias()` は変数名(パラメータ名)による依存の解決の場合にのみ利用すべきです。
抽象とそれに対応する実装を指定する場合は `AbstractContainer::bind()` の利用を推奨します。

```php
use Emonkak\Di\Container;
use Emonkak\Di\Scope\SingletonScope;

$container = Container::create();
$container->bind(Foo::class)->to(FooImpl::class);
$container->alias('$foo', Foo::class);

$foo = $container->get('$foo');
assert($foo instanceof FooImpl::class);
```

### 値(インスタンス)を登録する

値(インスタンス)を直接登録するには `AbstractContainer::set()` を利用します。

```php
use Emonkak\Di\Container;

$foo = new Foo(new Bar(new Baz()), new Baz());

$container = Container::create();
$container->set(Foo::class, $foo);

assert($foo === $container->get(Foo::class));
```

### 依存の定義をまとめる

依存の定義をまとめて行うためのインターフェイスとして [`Emonkak\Di\ContainerConfiguratorInterface`](https://github.com/emonkak/php-di/blob/master/src/ContainerConfiguratorInterface.php) が提供されます。
これは `AbstractContainer` を受け取る `configure()` メソッドを提供するインターフェイスで、
このメソッドでコンテナへ依存の定義(*Definition*)を登録を行うことを想定しています。

```php
use Emonkak\Di\AbstractContainer;
use Emonkak\Di\Container;
use Emonkak\Di\ContainerConfiguratorInterface;

class MyApplicationBundle implements ContainerConfiguratorInterface
{
    public function configure(AbstractContainer $container)
    {
        $container->bind(FooInterface::class)->to(Foo::class);
        $container->bind(BarInterface::class)->to(Bar::class);
        $container->bind(BazInterface::class)->to(Baz::class);
        ...
    }
}

$container = Container::create();
$container->configure(new MyApplicationBundle());

$foo = $container->get(FooInterface::class);
assert($foo instanceof FooInterface);
```

### プロダクションで利用する

プロダクションで利用する場合には依存(*Dependency*)のキャッシュをすることを推奨します。
キャッシュを有効にすることでパフォーマンスが約5倍に向上します(処理系によって違いはあります)。

キャッシュの実装としては、APCを利用してキャッシュする `Emonkak\Di\Cache\ApcCache` と、ファイルシステム上にキャッシュする `Emonkak\Di\Cache\FileSystemCache` が提供されます。
パフォーマンス上APCの方が有利なのでこちらが推奨されます。

キャッシュを利用する際には、キャッシュのバージョニングが重要です。
コード変更があった時にキャッシュが更新されないと依存が誤って解決されてしまい、深刻なエラーが発生ことがあるからです。
これを回避するためには、キャッシュのキーのプレフィックスとしてコミットのハッシュ値や、デプロイ時の日時など、コードの内容ごとに一意なIDを付与する必要があります。

```php
use Emonkak\Di\Cache\ApcCache;
use Emonkak\Di\Container;
use Emonkak\Di\InjectionPolicy\AnnotationInjectionPolicy;

$container = new Container(
    AnnotationInjectionPolicy::create(),
    new ApcCache('code_version_id'),  // ここのキャッシュのキーのプレフィックスとしてコードごとに一意なIDを指定する
    new \ArrayObject()
);
```

## Benchmarks

Travis CIの[ビルド結果](https://travis-ci.org/emonkak/php-di/builds/96996888)からベンチマーク結果を参照できます。
このベンチマークで比較したライブラリの中では **Emonkak/Di** は [Pimple](http://pimple.sensiolabs.org/) に次いで高速でした。
APCのキャッシュを使った場合には **Pimple** を上回るパフォーマンスを発揮しています。